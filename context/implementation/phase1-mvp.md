# Phase 1: Core Infrastructure Implementation

## Overview

Phase 1 establishes the foundational infrastructure for ULTRON, including database setup, LLM configuration, basic MCP framework, API skeleton, and testing infrastructure. This phase focuses on creating a solid base for future feature development.

## Timeline: Weeks 1-2

### Week 1: Database and LLM Setup
- Days 1-2: PostgreSQL installation and schema creation
- Days 3-4: Qwen3-4B and DOT OCR 3B setup
- Day 5: MCP integration configuration

### Week 2: API and Testing Framework  
- Days 6-7: FastAPI skeleton with authentication
- Days 8-9: Basic MCP implementations
- Day 10: Test framework and CI/CD setup

## Detailed Implementation Steps

### 1. PostgreSQL Database Setup

#### Installation and Configuration

```bash
# Install PostgreSQL 15
sudo apt update
sudo apt install postgresql-15 postgresql-contrib-15

# Configure PostgreSQL
sudo -u postgres psql << EOF
-- Password should be set via environment variable
-- Example: export DB_PASSWORD="your-secure-password"
CREATE USER ultron_user WITH PASSWORD :'DB_PASSWORD';
CREATE DATABASE ultron OWNER ultron_user;
GRANT ALL PRIVILEGES ON DATABASE ultron TO ultron_user;
EOF

# Update postgresql.conf for performance
sudo nano /etc/postgresql/15/main/postgresql.conf
```

**postgresql.conf optimizations:**
```conf
shared_buffers = 4GB
effective_cache_size = 12GB
maintenance_work_mem = 1GB
checkpoint_completion_target = 0.9
wal_buffers = 16MB
default_statistics_target = 100
random_page_cost = 1.1
effective_io_concurrency = 200
```

#### Database Schema Creation

```python
# database/migrations/001_initial_schema.py
import asyncpg
import asyncio
from pathlib import Path

class DatabaseMigration:
    def __init__(self):
        # Get password from environment variable
        import os
        db_password = os.getenv('DB_PASSWORD', '')
        self.conn_string = f"postgresql://ultron_user:{db_password}@localhost:5432/ultron"
        
    async def create_tables(self):
        conn = await asyncpg.connect(self.conn_string)
        
        # Read schema from SQL file
        schema_sql = Path('schema/ultron_schema.sql').read_text()
        
        # Execute schema creation
        await conn.execute(schema_sql)
        
        print("Database schema created successfully")
        await conn.close()

    async def create_indexes(self):
        """Create performance indexes"""
        
        indexes = [
            "CREATE INDEX idx_inventory_expiry ON inventory(expiry_date, user_id)",
            "CREATE INDEX idx_expenses_date ON expenses(date, user_id)",
            "CREATE INDEX idx_calendar_events_date ON calendar_events(date_start, user_id)",
            "CREATE INDEX idx_meal_plans_week ON meal_plans(week_start, user_id)",
            "CREATE INDEX idx_conversations_user ON conversations(user_id, created_at DESC)"
        ]
        
        conn = await asyncpg.connect(self.conn_string)
        
        for idx_sql in indexes:
            try:
                await conn.execute(idx_sql)
                print(f"Created index: {idx_sql.split()[2]}")
            except Exception as e:
                print(f"Index may already exist: {e}")
        
        await conn.close()

# Run migration
async def main():
    migrator = DatabaseMigration()
    await migrator.create_tables()
    await migrator.create_indexes()

if __name__ == "__main__":
    asyncio.run(main())
```

#### Schema Migration Framework

```python
# database/migrator.py
import asyncpg
import os
from datetime import datetime

class MigrationRunner:
    def __init__(self, db_url):
        self.db_url = db_url
        self.migrations_dir = "database/migrations"
        
    async def initialize(self):
        """Create migrations tracking table"""
        
        conn = await asyncpg.connect(self.db_url)
        
        await conn.execute("""
            CREATE TABLE IF NOT EXISTS schema_migrations (
                version VARCHAR(255) PRIMARY KEY,
                applied_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
            )
        """)
        
        await conn.close()
    
    async def run_migrations(self):
        """Execute pending migrations"""
        
        conn = await asyncpg.connect(self.db_url)
        
        # Get applied migrations
        applied = await conn.fetch("SELECT version FROM schema_migrations")
        applied_versions = {row['version'] for row in applied}
        
        # Get migration files
        migration_files = sorted([
            f for f in os.listdir(self.migrations_dir)
            if f.endswith('.sql')
        ])
        
        for migration_file in migration_files:
            version = migration_file.replace('.sql', '')
            
            if version not in applied_versions:
                print(f"Applying migration: {version}")
                
                # Read and execute migration
                with open(f"{self.migrations_dir}/{migration_file}") as f:
                    await conn.execute(f.read())
                
                # Record migration
                await conn.execute(
                    "INSERT INTO schema_migrations (version) VALUES ($1)",
                    version
                )
        
        await conn.close()

# Usage
if __name__ == "__main__":
    import os
    db_password = os.getenv('DB_PASSWORD', '')
    db_url = f"postgresql://ultron_user:{db_password}@localhost:5432/ultron"
    migrator = MigrationRunner(db_url)
    asyncio.run(migrator.initialize())
    asyncio.run(migrator.run_migrations())
```

### 2. Qwen3-4B and DOT OCR 3B Setup

#### Model Installation

```bash
# Install vLLM and dependencies
pip install vllm transformers accelerate bitsandbytes

# Verify GPU support
nvidia-smi
python -c "import torch; print(f'CUDA available: {torch.cuda.is_available()}')"

# Create model directories
sudo mkdir -p /data/models
sudo chown $USER:$USER /data/models

# Download Qwen3-4B
python -c "
from transformers import AutoModelForCausalLM, AutoTokenizer
model_id = 'Qwen/Qwen3-4B'
tokenizer = AutoTokenizer.from_pretrained(model_id)
model = AutoModelForCausalLM.from_pretrained(model_id, device_map='auto')
tokenizer.save_pretrained('/data/models/qwen3-4b')
model.save_pretrained('/data/models/qwen3-4b')
"

# Download DOT OCR 3B
python -c "
from transformers import AutoModelForVision2Seq, AutoProcessor
model_id = 'rednote-hilab/dots.ocr'
model = AutoModelForVision2Seq.from_pretrained(model_id)
processor = AutoProcessor.from_pretrained(model_id)
model.save_pretrained('/data/models/dot-ocr-3b')
processor.save_pretrained('/data/models/dot-ocr-3b')
"
```

#### Qwen3-4B Model Setup

```python
# llm/qwen_setup.py
import torch
from transformers import AutoModelForCausalLM, AutoTokenizer, BitsAndBytesConfig
from vllm import LLM, SamplingParams
import time

class QwenModelSetup:
    def __init__(self):
        self.qwen_model_path = "/data/models/qwen3-4b"
        self.ocr_model_path = "/data/models/dot-ocr-3b"
        
    def setup_qwen(self):
        """Configure Qwen3-4B with optimal settings for RTX 4070 Ti Super"""
        
        # 4-bit quantization config
        bnb_config = BitsAndBytesConfig(
            load_in_4bit=True,
            bnb_4bit_compute_dtype=torch.float16,
            bnb_4bit_use_double_quant=True,
            bnb_4bit_quant_type="nf4"
        )
        
        print("Loading Qwen3-4B with 4-bit quantization...")
        self.model = AutoModelForCausalLM.from_pretrained(
            self.qwen_model_path,
            quantization_config=bnb_config,
            device_map="auto",
            max_memory={0: "14GB"},
            torch_dtype=torch.float16
        )
        
        self.tokenizer = AutoTokenizer.from_pretrained(self.qwen_model_path)
        print("Qwen3-4B loaded successfully")
        
    def setup_ocr(self):
        """Setup DOT OCR 3B for document processing"""
        
        from transformers import AutoModelForVision2Seq, AutoProcessor
        
        print("Loading DOT OCR 3B...")
        self.ocr_model = AutoModelForVision2Seq.from_pretrained(
            self.ocr_model_path,
            device_map="auto",
            torch_dtype=torch.float16
        )
        self.ocr_processor = AutoProcessor.from_pretrained(self.ocr_model_path)
        print("DOT OCR 3B loaded successfully")
        
    def test_qwen_inference(self):
        """Test Qwen with normal and thinking modes"""
        
        # Test normal mode
        normal_prompt = "What are the ingredients for paneer butter masala?"
        
        inputs = self.tokenizer(normal_prompt, return_tensors="pt")
        outputs = self.model.generate(
            **inputs,
            max_new_tokens=256,
            temperature=0.7,
            top_p=0.8
        )
        
        response = self.tokenizer.decode(outputs[0], skip_special_tokens=True)
        print(f"Normal mode response: {response[:200]}...")
        
        # Test thinking mode
        thinking_prompt = "/think\nHow can I optimize weekly meal planning to save money?\n/no_think"
        
        inputs = self.tokenizer(thinking_prompt, return_tensors="pt")
        outputs = self.model.generate(
            **inputs,
            max_new_tokens=512,
            temperature=0.6,
            top_p=0.95
        )
        
        response = self.tokenizer.decode(outputs[0], skip_special_tokens=True)
        print(f"Thinking mode response: {response[:200]}...")
        
    def test_ocr(self):
        """Test DOT OCR on a sample image"""
        
        from PIL import Image
        import numpy as np
        
        # Create a test image (placeholder)
        test_image = Image.fromarray(np.ones((224, 224, 3), dtype=np.uint8) * 255)
        
        inputs = self.ocr_processor(images=test_image, return_tensors="pt")
        outputs = self.ocr_model.generate(**inputs, max_new_tokens=256)
        
        ocr_text = self.ocr_processor.decode(outputs[0], skip_special_tokens=True)
        print(f"OCR output: {ocr_text}")
        
    def benchmark_performance(self):
        """Benchmark model performance"""
        
        # Initialize vLLM for production inference
        llm = LLM(
            model=self.qwen_model_path,
            tensor_parallel_size=1,
            gpu_memory_utilization=0.9,
            max_model_len=32768
        )
        
        test_prompts = [
            "Create a calendar event for tomorrow at 3pm",
            "<think>Plan a healthy meal for dinner</think>",
            "What items are expiring soon in my inventory?"
        ]
        
        for prompt in test_prompts:
            sampling_params = SamplingParams(
                temperature=0.7 if "<think>" not in prompt else 0.6,
                top_p=0.8 if "<think>" not in prompt else 0.95,
                max_tokens=256
            )
            
            start = time.time()
            outputs = llm.generate([prompt], sampling_params)
            duration = time.time() - start
            
            tokens = len(outputs[0].outputs[0].token_ids)
            print(f"Prompt: {prompt[:50]}...")
            print(f"  Tokens: {tokens}, Time: {duration:.2f}s, Speed: {tokens/duration:.1f} t/s")

# Run setup
if __name__ == "__main__":
    setup = QwenModelSetup()
    setup.setup_qwen()
    setup.setup_ocr()
    setup.test_qwen_inference()
    setup.test_ocr()
    setup.benchmark_performance()
```

### 3. MCP Framework Setup with Qwen-Agent

#### MCP Tool Implementation using Qwen-Agent

```python
# mcp/qwen_mcp_integration.py
from qwen_agent.tools import BaseTool
from qwen_agent import Agent
from qwen_agent.tools.mcp import MCPTool
import json
import asyncio
from typing import Dict, Any, List

class UltronMCPTool(BaseTool):
    """Base class for ULTRON MCP tools integrated with Qwen-Agent"""
    
    def __init__(self, name: str, capabilities: List[str]):
        self.name = name
        self.capabilities = capabilities
        self.tools = {}
        
    @abstractmethod
    async def initialize(self):
        """Initialize the MCP server"""
        pass
    
    def register_tool(self, name: str, handler: callable, description: str):
        """Register a tool with the server"""
        
        self.tools[name] = {
            "handler": handler,
            "description": description
        }
    
    async def handle_request(self, request: Dict[str, Any]) -> Dict[str, Any]:
        """Process incoming JSON-RPC request"""
        
        method = request.get("method")
        params = request.get("params", {})
        request_id = request.get("id")
        
        if method == "tools/list":
            # Return available tools
            return {
                "jsonrpc": "2.0",
                "result": {
                    "tools": [
                        {"name": name, "description": info["description"]}
                        for name, info in self.tools.items()
                    ]
                },
                "id": request_id
            }
        
        elif method == "tools/execute":
            # Execute a specific tool
            tool_name = params.get("name")
            tool_params = params.get("arguments", {})
            
            if tool_name not in self.tools:
                return {
                    "jsonrpc": "2.0",
                    "error": {
                        "code": -32601,
                        "message": f"Tool '{tool_name}' not found"
                    },
                    "id": request_id
                }
            
            try:
                result = await self.tools[tool_name]["handler"](**tool_params)
                return {
                    "jsonrpc": "2.0",
                    "result": result,
                    "id": request_id
                }
            except Exception as e:
                return {
                    "jsonrpc": "2.0",
                    "error": {
                        "code": -32000,
                        "message": str(e)
                    },
                    "id": request_id
                }
        
        return {
            "jsonrpc": "2.0",
            "error": {
                "code": -32601,
                "message": f"Method '{method}' not found"
            },
            "id": request_id
        }
```

#### SQL MCP Tool for Qwen-Agent

```python
# mcp/tools/sql_tool.py
import asyncpg
from qwen_agent.tools import BaseTool
from typing import Dict, Any, List, Union

class SQLTool(BaseTool):
    """SQL database tool for Qwen-Agent"""
    
    def __init__(self, db_url: str):
        super().__init__("sql-mcp", ["database_read", "database_write"])
        self.db_url = db_url
        self.conn_pool = None
        
    async def initialize(self):
        """Initialize database connection pool"""
        
        self.conn_pool = await asyncpg.create_pool(
            self.db_url,
            min_size=2,
            max_size=10
        )
        
        # Register tools
        self.register_tool(
            "query_database",
            self.query_database,
            "Execute SELECT queries on the database"
        )
        
        self.register_tool(
            "execute_query",
            self.execute_query,
            "Execute INSERT, UPDATE, or DELETE queries"
        )
        
        self.register_tool(
            "analyze_data",
            self.analyze_data,
            "Perform data analysis queries"
        )
    
    async def query_database(self, query: str, limit: int = 100) -> Dict[str, Any]:
        """Execute SELECT query"""
        
        # Validate query
        if not query.strip().upper().startswith("SELECT"):
            raise ValueError("Only SELECT queries allowed")
        
        # Add limit if not present
        if "LIMIT" not in query.upper():
            query += f" LIMIT {min(limit, 1000)}"
        
        async with self.conn_pool.acquire() as conn:
            rows = await conn.fetch(query)
            
            return {
                "columns": list(rows[0].keys()) if rows else [],
                "rows": [dict(row) for row in rows],
                "count": len(rows)
            }
    
    async def execute_query(self, query: str, params: List[Any] = None) -> Dict[str, Any]:
        """Execute data modification query"""
        
        # Validate operation
        operation = query.strip().split()[0].upper()
        if operation not in ["INSERT", "UPDATE", "DELETE"]:
            raise ValueError(f"Operation {operation} not allowed")
        
        async with self.conn_pool.acquire() as conn:
            async with conn.transaction():
                if params:
                    result = await conn.execute(query, *params)
                else:
                    result = await conn.execute(query)
                
                # Parse affected rows
                affected = int(result.split()[-1]) if result else 0
                
                return {
                    "operation": operation,
                    "affected_rows": affected,
                    "success": True
                }
    
    async def analyze_data(self, table: str, analysis_type: str) -> Dict[str, Any]:
        """Perform predefined data analysis"""
        
        analyses = {
            "summary": f"""
                SELECT 
                    COUNT(*) as total_rows,
                    COUNT(DISTINCT user_id) as unique_users
                FROM {table}
            """,
            "recent": f"""
                SELECT * FROM {table}
                ORDER BY created_at DESC
                LIMIT 10
            """
        }
        
        query = analyses.get(analysis_type)
        if not query:
            raise ValueError(f"Unknown analysis type: {analysis_type}")
        
        return await self.query_database(query)
```

### 4. FastAPI Application Skeleton

```python
# api/main.py
from fastapi import FastAPI, HTTPException, Depends
from fastapi.security import OAuth2PasswordBearer
from pydantic import BaseModel
from typing import Optional, List, Dict, Any
import jwt
from datetime import datetime, timedelta

app = FastAPI(
    title="ULTRON API",
    description="Personal assistant API with MCP tool integration",
    version="1.0.0"
)

oauth2_scheme = OAuth2PasswordBearer(tokenUrl="token")

# Configuration
SECRET_KEY = "your-secret-key-here"
ALGORITHM = "HS256"

class User(BaseModel):
    username: str
    email: str
    full_name: Optional[str] = None

class ChatRequest(BaseModel):
    message: str
    context: Optional[Dict[str, Any]] = {}

class ChatResponse(BaseModel):
    response: str
    tools_used: List[str] = []
    thinking_mode: bool = False

# Authentication
async def get_current_user(token: str = Depends(oauth2_scheme)):
    """Validate JWT token and return user"""
    
    try:
        payload = jwt.decode(token, SECRET_KEY, algorithms=[ALGORITHM])
        username = payload.get("sub")
        if username is None:
            raise HTTPException(status_code=401, detail="Invalid token")
        return User(username=username, email=payload.get("email"))
    except jwt.PyJWTError:
        raise HTTPException(status_code=401, detail="Invalid token")

# Endpoints
@app.get("/")
async def root():
    return {"message": "ULTRON API is running"}

@app.get("/health")
async def health_check():
    """Health check endpoint"""
    
    return {
        "status": "healthy",
        "timestamp": datetime.utcnow().isoformat(),
        "services": {
            "database": "connected",
            "qwen_model": "loaded",
            "ocr_model": "loaded",
            "mcp_servers": "running"
        }
    }

@app.post("/api/chat", response_model=ChatResponse)
async def chat(
    request: ChatRequest,
    current_user: User = Depends(get_current_user)
):
    """Process user chat messages"""
    
    # Initialize Qwen-Agent
    from qwen_agent import Agent
    from qwen_agent.llm import get_chat_model
    
    # Configure agent with MCP tools
    agent = Agent(
        llm=get_chat_model({
            "model": "http://qwen:8000/v1",  # vLLM endpoint
            "model_type": "openai",
            "generate_cfg": {
                "temperature": 0.7,
                "top_p": 0.8
            }
        }),
        tools=["sql_tool", "calendar_tool", "inventory_tool"]
    )
    
    # Process message
    response = await agent.arun(request.message, context=request.context)
    
    # Check if thinking mode was used
    thinking_mode = "<think>" in request.message
    
    return ChatResponse(
        response=response.output,
        tools_used=response.tools_used,
        thinking_mode=thinking_mode
    )

@app.get("/api/calendar/events")
async def get_calendar_events(
    current_user: User = Depends(get_current_user)
):
    """Get user's calendar events"""
    
    # TODO: Query database for events
    
    return {
        "events": [],
        "count": 0
    }

@app.post("/api/calendar/events")
async def create_calendar_event(
    title: str,
    date: str,
    time: Optional[str] = None,
    current_user: User = Depends(get_current_user)
):
    """Create a new calendar event"""
    
    # TODO: Parse natural language
    # TODO: Check for conflicts
    # TODO: Create event in database
    
    return {
        "event_id": "generated-uuid",
        "status": "created"
    }

# WebSocket for real-time updates
from fastapi import WebSocket

@app.websocket("/ws/notifications")
async def websocket_endpoint(websocket: WebSocket):
    await websocket.accept()
    
    try:
        while True:
            # Send notifications to client
            await websocket.send_json({
                "type": "notification",
                "message": "Event reminder",
                "timestamp": datetime.utcnow().isoformat()
            })
            
            # Wait for client messages
            data = await websocket.receive_text()
            
    except Exception as e:
        print(f"WebSocket error: {e}")
    finally:
        await websocket.close()

if __name__ == "__main__":
    import uvicorn
    uvicorn.run(app, host="0.0.0.0", port=8000)
```

### 5. Docker Compose Configuration

```yaml
# docker-compose.yml
version: '3.8'

services:
  database:
    image: postgres:15-alpine
    environment:
      POSTGRES_USER: ultron_user
      POSTGRES_PASSWORD: ${DB_PASSWORD}
      POSTGRES_DB: ultron
    volumes:
      - postgres_data:/var/lib/postgresql/data
      - ./database/schema:/docker-entrypoint-initdb.d
    ports:
      - "5432:5432"
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ultron_user"]
      interval: 10s
      timeout: 5s
      retries: 5

  qwen:
    build: 
      context: ./models
      dockerfile: Dockerfile.vllm
    image: ultron/qwen-vllm:latest
    volumes:
      - model_data:/data/models
      - ./cache:/root/.cache
    environment:
      - CUDA_VISIBLE_DEVICES=0
      - VLLM_GPU_MEMORY_UTILIZATION=0.9  # Use 90% of VRAM
      - TOKENIZERS_PARALLELISM=false
    ports:
      - "8001:8000"  # vLLM OpenAI-compatible API
      - "8002:8002"  # DOT OCR inference
    deploy:
      resources:
        reservations:
          devices:
            - driver: nvidia
              count: 1
              capabilities: [gpu]
    command: >
      vllm serve Qwen/Qwen3-4B 
      --host 0.0.0.0 
      --port 8000
      --enable-reasoning 
      --reasoning-parser deepseek_r1
      --max-model-len 32768
      --gpu-memory-utilization 0.9
        limits:
          memory: 16G

  api:
    build: ./api
    image: ultron/api:latest
    environment:
      - DATABASE_URL=postgresql://ultron_user:${DB_PASSWORD}@database:5432/ultron
      - QWEN_URL=http://qwen:8001
      - OCR_URL=http://qwen:8002
      - SECRET_KEY=${SECRET_KEY}
    ports:
      - "8000:8000"
    depends_on:
      - database
      - qwen
    volumes:
      - ./api:/app
      - ./mcp:/mcp

  mcp-runtime:
    build: ./mcp-runtime
    image: ultron/mcp-runtime:latest
    environment:
      - DATABASE_URL=postgresql://ultron_user:${DB_PASSWORD}@database:5432/ultron
    volumes:
      - ./mcp/servers:/mcp/servers
    depends_on:
      - database

  web:
    build: ./web
    image: ultron/web:latest
    ports:
      - "3000:3000"
    depends_on:
      - api

volumes:
  postgres_data:
  model_data:

networks:
  default:
    name: ultron_network
```

## Testing Strategy

### Unit Tests

```python
# tests/test_mcp_servers.py
import pytest
import asyncio
from mcp.servers.sql_mcp import SQLMCPServer

@pytest.mark.asyncio
async def test_sql_mcp_query():
    """Test SQL MCP query functionality"""
    
    server = SQLMCPServer("postgresql://test_user:password@localhost:5432/test_db")
    await server.initialize()
    
    result = await server.query_database("SELECT 1 as test")
    
    assert result["columns"] == ["test"]
    assert result["rows"][0]["test"] == 1

@pytest.mark.asyncio
async def test_sql_mcp_invalid_query():
    """Test SQL MCP rejects non-SELECT queries"""
    
    server = SQLMCPServer("postgresql://test_user:password@localhost:5432/test_db")
    await server.initialize()
    
    with pytest.raises(ValueError):
        await server.query_database("DROP TABLE users")
```

### Integration Tests

```python
# tests/test_integration.py
from fastapi.testclient import TestClient
from api.main import app

client = TestClient(app)

def test_health_check():
    """Test health check endpoint"""
    
    response = client.get("/health")
    assert response.status_code == 200
    assert response.json()["status"] == "healthy"

def test_chat_endpoint_requires_auth():
    """Test chat endpoint requires authentication"""
    
    response = client.post("/api/chat", json={"message": "Hello"})
    assert response.status_code == 401
```

## Success Criteria

### Technical Requirements
- [ ] PostgreSQL database running with schema
- [ ] Qwen3-4B running at 50+ tokens/second
- [ ] DOT OCR 3B processing receipts accurately
- [ ] Basic MCP tools functional
- [ ] API authentication working
- [ ] 90%+ test coverage

### Functional Requirements
- [ ] User registration and login
- [ ] Basic chat interface
- [ ] SQL queries via MCP
- [ ] File operations via MCP
- [ ] Health check endpoints

## Common Issues and Solutions

### GPU Memory Issues
```bash
# Monitor GPU usage
watch -n 1 nvidia-smi

# Adjust memory allocation if OOM
export MAX_MEMORY="12GB"  # Reduce from 14GB if needed

# Clear GPU memory
sudo nvidia-smi --gpu-reset
```

### Database Connection Issues
```bash
# Check PostgreSQL status
sudo systemctl status postgresql

# Check connections
sudo -u postgres psql -c "SELECT * FROM pg_stat_activity;"

# Restart PostgreSQL
sudo systemctl restart postgresql
```

### Model Issues

# Check GPU utilization
nvidia-smi

# Monitor memory usage
watch -n 1 nvidia-smi

# Test CUDA availability
python -c "import torch; print(torch.cuda.is_available())"

### Model Performance
```bash
# Monitor inference speed with vLLM
python -c "from vllm import LLM; llm = LLM('/data/models/qwen3-4b'); print(llm.generate(['test']))"

# Test DOT OCR
python -c "from transformers import pipeline; ocr = pipeline('image-to-text', model='/data/models/dot-ocr-3b'); print(ocr('test.jpg'))"
```

## Next Steps

After completing Phase 1:
1. Move to Phase 2: Calendar & Automation implementation
2. Set up monitoring and logging
3. Create user documentation
4. Plan Phase 3: Grocery Planning Core features

## Resources

- [Qwen3-4B Documentation](https://huggingface.co/Qwen/Qwen3-4B)
- [DOT OCR 3B Documentation](https://huggingface.co/rednote-hilab/dots.ocr)
- [vLLM Documentation](https://docs.vllm.ai/)
- [MCP Protocol Specification](https://github.com/anthropics/mcp)
- [FastAPI Documentation](https://fastapi.tiangolo.com/)
- [PostgreSQL Documentation](https://www.postgresql.org/docs/15/)