# ULTRON MCP Tools Documentation

## MCP (Model Context Protocol) Overview

MCP is a standardized protocol for LLM tool integration, enabling ULTRON to interact with external systems through a secure, sandboxed interface. 

### Docker Container Isolation
**IMPORTANT**: Every MCP server runs in its own isolated Docker container with:
- **Network isolation**: Separate Docker networks for each MCP type
- **Resource limits**: CPU and memory constraints per container
- **Filesystem isolation**: Read-only root filesystem, limited volume mounts
- **Security policies**: No new privileges, dropped capabilities
- **User separation**: Non-root user execution

This ensures complete isolation between MCP tools and prevents any single tool from compromising the system.

## MCP Architecture

### Communication Protocol
```json
{
    "jsonrpc": "2.0",
    "method": "tool/execute",
    "params": {
        "name": "query_database",
        "arguments": {
            "query": "SELECT * FROM inventory WHERE expiry_date < CURRENT_DATE + INTERVAL '3 days'"
        }
    },
    "id": "unique-request-id"
}
```

### MCP Server Docker Configuration
```yaml
# docker-compose.yml (MCP services)
services:
  sql-mcp:
    image: ultron/sql-mcp:latest
    networks:
      - mcp_database  # Isolated network
    environment:
      DATABASE_URL: ${DATABASE_URL}  # Via environment variable
    security_opt:
      - no-new-privileges:true
    cap_drop:
      - ALL
    cap_add:
      - CHOWN  # Minimal required capabilities
    read_only: true
    volumes:
      - /tmp  # Writable temp directory only
      
  playwright-mcp:
    image: ultron/playwright-mcp:latest
    networks:
      - mcp_web  # Separate network for web access
    environment:
      ALLOWED_DOMAINS: "lidl.se,hebbarskitchen.com,laundry-booking.com"
    deploy:
      resources:
        limits:
          memory: 2GB
          cpus: '0.5'
    security_opt:
      - seccomp:unconfined  # Required for browser
    user: "1000:1000"  # Non-root user
    
  vision-mcp:
    image: ultron/vision-mcp:latest
    networks:
      - mcp_vision  # Isolated for DOT OCR processing
    volumes:
      - receipts:/data/receipts:ro  # Read-only access
      - documents:/data/documents:ro
    environment:
      OCR_URL: http://qwen:8002  # Internal network only
```

## MCP Server Implementations

### 1. SQL MCP Server

**Purpose**: Direct database access for the LLM with security constraints.

**Available Tools**:

#### query_database
Execute SELECT queries with result limiting.
```python
@mcp_tool()
async def query_database(query: str, limit: int = 100) -> Dict[str, Any]:
    """
    Execute a SELECT query on the ULTRON database.
    
    Args:
        query: SQL SELECT statement
        limit: Maximum rows to return (default: 100, max: 1000)
    
    Returns:
        Dictionary with columns and rows
    """
    # Validation
    if not query.strip().upper().startswith('SELECT'):
        raise ValueError("Only SELECT queries allowed")
    
    # Add limit if not present
    if 'LIMIT' not in query.upper():
        query += f' LIMIT {min(limit, 1000)}'
    
    # Execute with read-only transaction
    async with get_db_connection(readonly=True) as conn:
        result = await conn.fetch(query)
        return {
            "columns": list(result[0].keys()) if result else [],
            "rows": [dict(row) for row in result]
        }
```

#### execute_query
Execute INSERT, UPDATE, DELETE with transaction support.
```python
@mcp_tool()
async def execute_query(query: str, params: List[Any] = None) -> Dict[str, Any]:
    """
    Execute a data modification query with parameter binding.
    
    Args:
        query: SQL statement with $1, $2 placeholders
        params: Parameter values for binding
    
    Returns:
        Dictionary with affected rows count
    """
    # Validate query type
    allowed_operations = ['INSERT', 'UPDATE', 'DELETE']
    operation = query.strip().split()[0].upper()
    
    if operation not in allowed_operations:
        raise ValueError(f"Operation {operation} not allowed")
    
    # Execute in transaction
    async with get_db_connection() as conn:
        async with conn.transaction():
            result = await conn.execute(query, *params)
            affected = int(result.split()[-1])
            
            # Log for audit
            await conn.execute(
                "INSERT INTO audit_log (operation, query, params) VALUES ($1, $2, $3)",
                operation, query, json.dumps(params)
            )
            
            return {"affected_rows": affected}
```

#### analyze_data
Perform complex data analysis queries.
```python
@mcp_tool()
async def analyze_data(
    table: str,
    user_id: str,
    analysis_type: str,
    date_range: Dict[str, str] = None
) -> Dict[str, Any]:
    """
    Perform predefined analysis queries on user data.
    
    Args:
        table: Table name to analyze
        user_id: User UUID
        analysis_type: One of: summary, trends, anomalies
        date_range: Optional date range filter
    
    Returns:
        Analysis results based on type
    """
    analyses = {
        "summary": {
            "expenses": """
                SELECT 
                    category,
                    COUNT(*) as count,
                    SUM(amount) as total,
                    AVG(amount) as average
                FROM expenses
                WHERE user_id = $1 AND date BETWEEN $2 AND $3
                GROUP BY category
                ORDER BY total DESC
            """,
            "inventory": """
                SELECT 
                    category,
                    COUNT(*) as items,
                    COUNT(CASE WHEN expiry_date < CURRENT_DATE + 7 THEN 1 END) as expiring_soon
                FROM inventory
                WHERE user_id = $1
                GROUP BY category
            """
        }
    }
    
    query = analyses.get(analysis_type, {}).get(table)
    if not query:
        raise ValueError(f"Unknown analysis: {analysis_type} for {table}")
    
    # Execute analysis
    results = await query_database(query, [user_id, date_range.get('start'), date_range.get('end')])
    return {"analysis_type": analysis_type, "results": results}
```

### 2. Filesystem MCP Server

**Purpose**: Secure file operations for documents, receipts, and data export.

**Available Tools**:

#### read_file
Read file contents with size limits.
```python
@mcp_tool()
async def read_file(path: str, encoding: str = 'utf-8') -> Dict[str, Any]:
    """
    Read a file from the allowed directories.
    
    Args:
        path: Relative path within user's directory
        encoding: File encoding (default: utf-8)
    
    Returns:
        File contents and metadata
    """
    # Validate path
    safe_path = validate_user_path(path)
    
    # Check file size
    stat = await aiofiles.os.stat(safe_path)
    if stat.st_size > 10 * 1024 * 1024:  # 10MB limit
        raise ValueError("File too large")
    
    # Read file
    async with aiofiles.open(safe_path, mode='r', encoding=encoding) as f:
        content = await f.read()
    
    return {
        "path": path,
        "content": content,
        "size": stat.st_size,
        "modified": stat.st_mtime
    }
```

#### write_file
Write files with automatic versioning.
```python
@mcp_tool()
async def write_file(
    path: str,
    content: str,
    encoding: str = 'utf-8',
    create_backup: bool = True
) -> Dict[str, Any]:
    """
    Write content to a file with optional backup.
    
    Args:
        path: Relative path within user's directory
        content: File content to write
        encoding: File encoding
        create_backup: Create backup of existing file
    
    Returns:
        Write confirmation with backup path
    """
    safe_path = validate_user_path(path)
    
    # Create backup if file exists
    backup_path = None
    if create_backup and await aiofiles.os.path.exists(safe_path):
        backup_path = f"{safe_path}.{datetime.now().strftime('%Y%m%d_%H%M%S')}.bak"
        await aiofiles.os.rename(safe_path, backup_path)
    
    # Write new content
    async with aiofiles.open(safe_path, mode='w', encoding=encoding) as f:
        await f.write(content)
    
    return {
        "path": path,
        "size": len(content.encode(encoding)),
        "backup_path": backup_path
    }
```

#### list_directory
List directory contents with filtering.
```python
@mcp_tool()
async def list_directory(
    path: str = ".",
    pattern: str = "*",
    recursive: bool = False
) -> Dict[str, Any]:
    """
    List directory contents with glob pattern matching.
    
    Args:
        path: Directory path
        pattern: Glob pattern for filtering
        recursive: Include subdirectories
    
    Returns:
        List of files and directories
    """
    safe_path = validate_user_path(path)
    
    items = []
    if recursive:
        for root, dirs, files in os.walk(safe_path):
            for item in files:
                if fnmatch.fnmatch(item, pattern):
                    full_path = os.path.join(root, item)
                    rel_path = os.path.relpath(full_path, safe_path)
                    items.append({
                        "path": rel_path,
                        "type": "file",
                        "size": os.path.getsize(full_path)
                    })
    else:
        for item in os.listdir(safe_path):
            if fnmatch.fnmatch(item, pattern):
                full_path = os.path.join(safe_path, item)
                items.append({
                    "path": item,
                    "type": "dir" if os.path.isdir(full_path) else "file",
                    "size": os.path.getsize(full_path) if os.path.isfile(full_path) else 0
                })
    
    return {"path": path, "items": items, "count": len(items)}
```

### 3. Vision MCP Server

**Purpose**: Process images and PDFs using DOT OCR 3B model for document understanding and text extraction.

**Available Tools**:

#### process_receipt
Extract structured data from receipt images using DOT OCR 3B.
```python
@mcp_tool()
async def process_receipt(image_path: str) -> Dict[str, Any]:
    """
    Process receipt image using DOT OCR 3B model.
    
    Args:
        image_path: Path to receipt image
    
    Returns:
        Extracted receipt data
    """
    # Initialize DOT OCR model
    from transformers import AutoModelForVision2Seq, AutoProcessor
    
    model = AutoModelForVision2Seq.from_pretrained(
        "rednote-hilab/dots.ocr",
        device_map="auto",
        torch_dtype=torch.float16
    )
    processor = AutoProcessor.from_pretrained("rednote-hilab/dots.ocr")
    
    # Load and process image
    from PIL import Image
    image = Image.open(validate_user_path(image_path))
    
    # Extract text using DOT OCR
    inputs = processor(images=image, return_tensors="pt")
    outputs = model.generate(**inputs, max_new_tokens=1024)
    ocr_text = processor.decode(outputs[0], skip_special_tokens=True)
    
    # Use Qwen's thinking mode to structure the OCR output
    prompt = f"""/think
    Parse this OCR text from a receipt and extract:
    1. Vendor/Store name
    2. Date and time
    3. Individual items with prices
    4. Total amount
    5. Payment method
    
    OCR Text:
    {ocr_text}
    /no_think
    
    Return as structured JSON.
    """
    
    response = await qwen_query(
        prompt=prompt,
        temperature=0.6
    )
    
    # Parse LLM response
    receipt_data = json.loads(response)
    
    return {
        "vendor": receipt_data.get('vendor'),
        "date": receipt_data.get('date'),
        "total": receipt_data.get('total'),
        "items": receipt_data.get('items', []),
        "payment_method": receipt_data.get('payment_method'),
        "raw_response": response
    }
```

#### process_document
Process PDFs and images using DOT OCR 3B.
```python
@mcp_tool()
async def process_document(file_path: str, query: str = None) -> Dict[str, Any]:
    """
    Process documents using DOT OCR 3B for text extraction.
    
    Args:
        file_path: Path to document (PDF or image)
        query: Optional specific question about the document
    
    Returns:
        Extracted information
    """
    from transformers import AutoModelForVision2Seq, AutoProcessor
    from PIL import Image
    import pdf2image
    
    safe_path = validate_user_path(file_path)
    
    # Initialize DOT OCR
    model = AutoModelForVision2Seq.from_pretrained(
        "rednote-hilab/dots.ocr",
        device_map="auto",
        torch_dtype=torch.float16
    )
    processor = AutoProcessor.from_pretrained("rednote-hilab/dots.ocr")
    
    # Handle PDFs by converting to images
    if file_path.lower().endswith('.pdf'):
        images = pdf2image.convert_from_path(safe_path)
        
        results = []
        for i, image in enumerate(images):
            # Process with DOT OCR
            inputs = processor(images=image, return_tensors="pt")
            outputs = model.generate(**inputs, max_new_tokens=2048)
            ocr_text = processor.decode(outputs[0], skip_special_tokens=True)
            
            # If query provided, use Qwen to answer it based on OCR text
            if query:
                qwen_response = await qwen_query(
                    prompt=f"Based on this text, {query}\n\nText: {ocr_text}",
                    temperature=0.7
                )
                results.append({
                    "page": i + 1,
                    "ocr_text": ocr_text,
                    "answer": qwen_response
                })
            else:
                results.append({
                    "page": i + 1,
                    "content": ocr_text
                })
        
        return {
            "file": file_path,
            "pages": len(images),
            "content": results
        }
    else:
        # Handle images directly
        image = Image.open(safe_path)
        
        # Process with DOT OCR
        inputs = processor(images=image, return_tensors="pt")
        outputs = model.generate(**inputs, max_new_tokens=2048)
        ocr_text = processor.decode(outputs[0], skip_special_tokens=True)
        
        # If query provided, use Qwen to answer
        if query:
            response = await qwen_query(
                prompt=f"Based on this text, {query}\n\nText: {ocr_text}",
                temperature=0.7
            )
            return {
                "file": file_path,
                "ocr_text": ocr_text,
                "answer": response
            }
        else:
            return {
                "file": file_path,
                "content": ocr_text
            }
        
@mcp_tool()
async def extract_text(
    file_path: str,
    language: str = 'eng',
    output_format: str = 'text'
) -> Dict[str, Any]:
    """
    Extract text from image or PDF files.
    
    Args:
        file_path: Path to document
        language: OCR language (default: English)
        output_format: 'text' or 'json' with coordinates
    
    Returns:
        Extracted text content
    """
    safe_path = validate_user_path(file_path)
    
    # Handle PDFs
    if file_path.lower().endswith('.pdf'):
        # Convert PDF pages to images
        images = pdf2image.convert_from_path(safe_path)
        texts = []
        
        for i, image in enumerate(images):
            if output_format == 'json':
                data = pytesseract.image_to_data(image, output_type=Output.DICT, lang=language)
                texts.append({"page": i + 1, "data": data})
            else:
                text = pytesseract.image_to_string(image, lang=language)
                texts.append(text)
        
        return {
            "file": file_path,
            "pages": len(images),
            "content": texts
        }
    else:
        # Handle images
        image = Image.open(safe_path)
        
        if output_format == 'json':
            data = pytesseract.image_to_data(image, output_type=Output.DICT, lang=language)
            return {"file": file_path, "data": data}
        else:
            text = pytesseract.image_to_string(image, lang=language)
            return {"file": file_path, "content": text}
```

### 4. Playwright MCP Server

**Purpose**: Web automation for whitelisted domains only.

**Available Tools**:

#### browse_page
Navigate and extract data from allowed websites.
```python
@mcp_tool()
async def browse_page(url: str, wait_for: str = None) -> Dict[str, Any]:
    """
    Browse a whitelisted webpage and extract content.
    
    Args:
        url: Full URL to browse
        wait_for: CSS selector to wait for before extraction
    
    Returns:
        Page content and metadata
    """
    # Validate domain
    domain = urlparse(url).netloc
    if domain not in ALLOWED_DOMAINS:
        raise ValueError(f"Domain {domain} not whitelisted")
    
    async with async_playwright() as p:
        browser = await p.chromium.launch(headless=True)
        page = await browser.new_page()
        
        # Set reasonable timeout
        page.set_default_timeout(30000)
        
        # Navigate
        await page.goto(url)
        
        # Wait for specific element if requested
        if wait_for:
            await page.wait_for_selector(wait_for)
        
        # Extract data
        content = await page.content()
        title = await page.title()
        
        # Take screenshot for debugging
        screenshot = await page.screenshot()
        
        await browser.close()
    
    return {
        "url": url,
        "title": title,
        "content": content,
        "screenshot_base64": base64.b64encode(screenshot).decode()
    }
```

#### extract_lidl_offers
Specialized tool for Lidl discount extraction.
```python
@mcp_tool()
async def extract_lidl_offers(category: str = None) -> Dict[str, Any]:
    """
    Extract current offers from Lidl Sweden.
    
    Args:
        category: Optional category filter
    
    Returns:
        List of current offers with prices
    """
    url = "https://www.lidl.se/veckans-erbjudanden"
    
    async with async_playwright() as p:
        browser = await p.chromium.launch(headless=True)
        page = await browser.new_page()
        
        await page.goto(url)
        await page.wait_for_selector('.product-item')
        
        # Extract offers
        offers = await page.evaluate('''
            () => {
                const items = [];
                document.querySelectorAll('.product-item').forEach(item => {
                    const name = item.querySelector('.product-name')?.textContent?.trim();
                    const price = item.querySelector('.price-now')?.textContent?.trim();
                    const oldPrice = item.querySelector('.price-was')?.textContent?.trim();
                    const unit = item.querySelector('.price-unit')?.textContent?.trim();
                    const validUntil = item.querySelector('.validity')?.textContent?.trim();
                    
                    if (name && price) {
                        items.push({
                            name,
                            price: parseFloat(price.replace(':-', '').replace(',', '.')),
                            oldPrice: oldPrice ? parseFloat(oldPrice.replace(':-', '').replace(',', '.')) : null,
                            unit,
                            validUntil,
                            discount: oldPrice ? Math.round((1 - parseFloat(price) / parseFloat(oldPrice)) * 100) : 0
                        });
                    }
                });
                return items;
            }
        ''')
        
        await browser.close()
    
    # Filter by category if specified
    if category:
        offers = [o for o in offers if category.lower() in o['name'].lower()]
    
    return {
        "source": "lidl.se",
        "extracted_at": datetime.now().isoformat(),
        "offers": offers,
        "total_offers": len(offers)
    }
```

### 5. Custom MCP Servers

#### Recipe Fetcher MCP
```python
@mcp_tool()
async def fetch_recipe(url: str) -> Dict[str, Any]:
    """
    Fetch and parse recipe from Hebbar's Kitchen.
    
    Args:
        url: Recipe URL from hebbarskitchen.com
    
    Returns:
        Structured recipe data
    """
    if 'hebbarskitchen.com' not in url:
        raise ValueError("Only hebbarskitchen.com recipes supported")
    
    # Fetch recipe page
    page_data = await browse_page(url)
    soup = BeautifulSoup(page_data['content'], 'html.parser')
    
    # Extract recipe data
    recipe = {
        "name": soup.find('h1', class_='entry-title').text.strip(),
        "description": soup.find('div', class_='recipe-summary').text.strip(),
        "ingredients": [],
        "instructions": [],
        "nutrition": {}
    }
    
    # Parse ingredients
    for item in soup.find_all('li', class_='ingredient'):
        recipe['ingredients'].append({
            "text": item.text.strip(),
            "parsed": parse_ingredient(item.text)
        })
    
    # Parse instructions
    for i, step in enumerate(soup.find_all('li', class_='instruction')):
        recipe['instructions'].append({
            "step": i + 1,
            "text": step.text.strip()
        })
    
    return recipe
```

#### Calendar Local MCP
```python
@mcp_tool()
async def create_event(
    title: str,
    date: str,
    time: str = None,
    duration_minutes: int = 60,
    reminder_minutes: List[int] = None
) -> Dict[str, Any]:
    """
    Create a calendar event without external dependencies.
    
    Args:
        title: Event title
        date: Event date (YYYY-MM-DD)
        time: Event time (HH:MM)
        duration_minutes: Event duration
        reminder_minutes: List of reminder times
    
    Returns:
        Created event details
    """
    event_id = str(uuid.uuid4())
    
    # Store in database
    await execute_query(
        """
        INSERT INTO calendar_events 
        (id, user_id, title, date_start, time_start, reminder_minutes)
        VALUES ($1, $2, $3, $4, $5, $6)
        """,
        [event_id, get_current_user_id(), title, date, time, reminder_minutes]
    )
    
    # Schedule reminders if specified
    if reminder_minutes:
        for minutes in reminder_minutes:
            reminder_time = datetime.strptime(f"{date} {time}", "%Y-%m-%d %H:%M") - timedelta(minutes=minutes)
            await schedule_notification(event_id, reminder_time, f"Reminder: {title}")
    
    return {
        "event_id": event_id,
        "title": title,
        "scheduled": f"{date} {time}",
        "reminders": reminder_minutes
    }
```

#### Secure Vault MCP
```python
@mcp_tool()
async def store_credential(
    service: str,
    username: str,
    password: str,
    metadata: Dict[str, Any] = None
) -> Dict[str, Any]:
    """
    Store encrypted credentials in the vault.
    
    Args:
        service: Service name
        username: Username
        password: Password to encrypt
        metadata: Additional metadata
    
    Returns:
        Confirmation of storage
    """
    # Generate encryption key from user's master password
    user_key = await get_user_encryption_key()
    
    # Encrypt credentials
    salt = os.urandom(16)
    iv = os.urandom(12)
    
    cipher = Cipher(
        algorithms.AES(user_key),
        modes.GCM(iv),
        backend=default_backend()
    )
    
    encryptor = cipher.encryptor()
    
    credential_data = json.dumps({
        "username": username,
        "password": password,
        "metadata": metadata or {}
    }).encode()
    
    ciphertext = encryptor.update(credential_data) + encryptor.finalize()
    
    # Store encrypted data
    await execute_query(
        """
        INSERT INTO secure_credentials 
        (user_id, service_name, encrypted_data, salt, iv, auth_tag)
        VALUES ($1, $2, $3, $4, $5, $6)
        ON CONFLICT (user_id, service_name) 
        DO UPDATE SET encrypted_data = $3, salt = $4, iv = $5, auth_tag = $6
        """,
        [
            get_current_user_id(),
            service,
            base64.b64encode(ciphertext).decode(),
            base64.b64encode(salt).decode(),
            base64.b64encode(iv).decode(),
            base64.b64encode(encryptor.tag).decode()
        ]
    )
    
    return {
        "service": service,
        "stored": True,
        "encrypted": True
    }
```

## MCP Security Model

### Container Isolation with Controlled Access
```yaml
# docker-compose.yml snippet
services:
  mcp-sql:
    image: ultron/mcp-sql:latest
    networks:
      - backend      # Can access database
      - mcp-runtime  # Can communicate with MCP orchestrator
    environment:
      - DATABASE_URL=${DATABASE_URL}  # Injected securely
    security_opt:
      - no-new-privileges:true
    cap_drop:
      - ALL
    cap_add:
      - NET_BIND_SERVICE
    read_only: true
    tmpfs:
      - /tmp

  # MCP orchestrator manages all MCP servers
  mcp-runtime:
    image: ultron/mcp-runtime:latest
    networks:
      - backend      # Bridge between isolated MCPs and services
      - mcp-runtime  # Internal MCP communication
```

### Network Architecture Explanation
```yaml
# Network isolation with controlled access
networks:
  backend:
    # Internal network for database, API, and MCP runtime
    driver: bridge
    internal: true
    
  mcp-runtime:
    # MCP servers communicate through the runtime orchestrator
    # The orchestrator has access to backend network
    # Individual MCP tools don't directly access database
    driver: bridge
    internal: true
    
  frontend:
    # Public-facing network for web UI and API
    driver: bridge
```

**How MCP Tools Access Resources:**
1. MCP tools run in isolated containers
2. They communicate with MCP runtime orchestrator via JSON-RPC
3. The orchestrator has controlled access to backend services
4. Database credentials are injected as environment variables
5. No direct internet access except whitelisted domains

### Resource Limits
```yaml
# Per-container resource limits
deploy:
  resources:
    limits:
      cpus: '0.5'
      memory: 512M
    reservations:
      cpus: '0.25'
      memory: 256M
```

## MCP Development Guide

### Creating a New MCP Server

1. **Define Protocol**
```python
# mcp_base.py
from abc import ABC, abstractmethod

class MCPServer(ABC):
    def __init__(self, config: dict):
        self.config = config
        self.tools = {}
    
    @abstractmethod
    async def initialize(self):
        """Initialize server resources"""
        pass
    
    def register_tool(self, name: str, handler: callable):
        """Register a tool handler"""
        self.tools[name] = handler
    
    async def handle_request(self, request: dict) -> dict:
        """Process incoming tool request"""
        method = request.get('method')
        params = request.get('params', {})
        
        if method == 'tool/execute':
            tool_name = params.get('name')
            tool_args = params.get('arguments', {})
            
            if tool_name in self.tools:
                result = await self.tools[tool_name](**tool_args)
                return {
                    "jsonrpc": "2.0",
                    "result": result,
                    "id": request.get('id')
                }
        
        return {
            "jsonrpc": "2.0",
            "error": {"code": -32601, "message": "Method not found"},
            "id": request.get('id')
        }
```

2. **Implement Server**
```python
# custom_mcp_server.py
class CustomMCPServer(MCPServer):
    async def initialize(self):
        # Register tools
        self.register_tool('custom_operation', self.custom_operation)
    
    async def custom_operation(self, param1: str, param2: int) -> dict:
        # Implement tool logic
        result = await perform_operation(param1, param2)
        return {"status": "success", "result": result}
```

3. **Package as Docker Image**
```dockerfile
FROM python:3.11-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install -r requirements.txt

COPY . .

CMD ["python", "-m", "mcp_server"]
```

## Testing MCP Tools

### Unit Tests
```python
# test_mcp_tools.py
import pytest
from mcp_servers.sql_mcp import query_database

@pytest.mark.asyncio
async def test_query_database():
    result = await query_database("SELECT 1 as test")
    assert result['columns'] == ['test']
    assert result['rows'] == [{'test': 1}]

@pytest.mark.asyncio
async def test_query_validation():
    with pytest.raises(ValueError):
        await query_database("DROP TABLE users")
```

### Integration Tests
```python
# test_mcp_integration.py
import asyncio
from mcp_client import MCPClient

@pytest.mark.asyncio
async def test_full_workflow():
    client = MCPClient('sql-mcp')
    
    # Create test data
    await client.execute('execute_query', {
        'query': 'INSERT INTO test_table (data) VALUES ($1)',
        'params': ['test_value']
    })
    
    # Query data
    result = await client.execute('query_database', {
        'query': 'SELECT * FROM test_table'
    })
    
    assert len(result['rows']) == 1
    assert result['rows'][0]['data'] == 'test_value'
```

## MCP Monitoring

### Metrics Collection
```python
# mcp_metrics.py
from prometheus_client import Counter, Histogram, Gauge

mcp_requests = Counter('mcp_requests_total', 'Total MCP requests', ['server', 'tool'])
mcp_errors = Counter('mcp_errors_total', 'Total MCP errors', ['server', 'tool', 'error_type'])
mcp_duration = Histogram('mcp_request_duration_seconds', 'MCP request duration', ['server', 'tool'])
mcp_active = Gauge('mcp_active_connections', 'Active MCP connections', ['server'])
```

### Health Checks
```python
@app.get("/health")
async def health_check():
    checks = {
        "sql_mcp": await check_sql_mcp(),
        "filesystem_mcp": await check_filesystem_mcp(),
        "ocr_mcp": await check_ocr_mcp(),
        "playwright_mcp": await check_playwright_mcp()
    }
    
    overall_health = all(checks.values())
    
    return {
        "status": "healthy" if overall_health else "unhealthy",
        "checks": checks,
        "timestamp": datetime.now().isoformat()
    }
```