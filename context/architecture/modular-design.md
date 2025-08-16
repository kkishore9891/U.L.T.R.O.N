# ULTRON Modular Architecture Design

## Core Design Principles

### 1. Complete Abstraction
Every external dependency is abstracted behind an interface, allowing seamless swapping of implementations without touching business logic.

### 2. Dependency Injection
All components receive their dependencies through constructor injection, enabling easy testing and runtime configuration.

### 3. Provider Pattern
Each external service (LLM, Vision, Database) has multiple provider implementations that conform to the same interface.

### 4. Test-Driven Development
Every component has tests written BEFORE implementation, ensuring 100% test coverage and behavior-driven design.

### 5. Pure Containerization
Nothing runs on host machine except Docker. All dependencies, tools, and services run in containers.

## Architecture Layers

```
┌─────────────────────────────────────────────────────────────┐
│                         API Layer                            │
│                    (REST/GraphQL/WebSocket)                  │
├─────────────────────────────────────────────────────────────┤
│                      Business Logic Layer                    │
│              (Use Cases / Domain Services)                   │
├─────────────────────────────────────────────────────────────┤
│                      Abstraction Layer                       │
│     (Interfaces: ILanguageModel, IVisionModel, ITool)       │
├─────────────────────────────────────────────────────────────┤
│                      Provider Layer                          │
│   (QwenProvider, OpenAIProvider, DOTOCRProvider, etc.)      │
├─────────────────────────────────────────────────────────────┤
│                    Infrastructure Layer                      │
│        (Database, Cache, Queue, Storage, Monitoring)         │
└─────────────────────────────────────────────────────────────┘
```

## Interface Definitions

### ILanguageModel Interface
```yaml
interface: ILanguageModel
purpose: Abstract all LLM operations
methods:
  - initialize(): Setup model
  - generate(): Text generation with optional tools
  - stream_generate(): Streaming responses
  - supports_capability(): Check model capabilities
  - health_check(): Model health status
implementations:
  - QwenProvider: Qwen3-4B via vLLM
  - OpenAIProvider: GPT-4, GPT-3.5
  - AnthropicProvider: Claude models
  - LocalProvider: Any local GGUF model
  - OllamaProvider: Any Ollama model
```

### IVisionModel Interface
```yaml
interface: IVisionModel
purpose: Abstract vision/OCR operations
methods:
  - process_image(): Process single image
  - process_document(): Process multi-page documents
  - extract_receipt_data(): Specialized receipt processing
  - health_check(): Model health status
implementations:
  - DOTOCRProvider: DOT OCR 3B model
  - MultimodalLLMProvider: GPT-4V, Claude Vision, Gemini Vision
  - TesseractProvider: Open-source OCR fallback
  - AzureFormRecognizerProvider: Cloud OCR service
```

### ITool Interface
```yaml
interface: ITool
purpose: Abstract tool/function calling
properties:
  - name: Tool identifier
  - description: For LLM understanding
  - parameters_schema: JSON schema
methods:
  - execute(): Run tool with parameters
  - validate_parameters(): Pre-execution validation
implementations:
  - SQLTool: Database queries
  - CalendarTool: Event management
  - InventoryTool: Stock tracking
  - WebScraperTool: Web data extraction
  - EmailTool: Email operations
```

## Provider Adapter Pattern

### Configuration-Driven Provider Selection
```yaml
# config/providers.yaml
llm:
  default: qwen
  providers:
    qwen:
      class: QwenProvider
      config:
        model: Qwen3-4B
        endpoint: http://qwen:8000/v1
        max_tokens: 32768
        gpu_memory_utilization: 0.9
    openai:
      class: OpenAIProvider
      config:
        model: gpt-4-turbo
        api_key: ${OPENAI_API_KEY}
        max_tokens: 128000
    local:
      class: LocalProvider
      config:
        model_path: /models/llama3.gguf
        context_size: 8192

vision:
  default: dotocr
  providers:
    dotocr:
      class: DOTOCRProvider
      config:
        model: rednote-hilab/dots.ocr
        endpoint: http://ocr:8002
    multimodal:
      class: MultimodalLLMProvider
      config:
        model: gpt-4-vision-preview
        api_key: ${OPENAI_API_KEY}
```

### Provider Factory Pattern
```yaml
factory:
  ProviderFactory:
    methods:
      - create_llm(provider_name: str) -> ILanguageModel
      - create_vision(provider_name: str) -> IVisionModel
      - create_tool(tool_name: str) -> ITool
    registry:
      - Auto-discovery of providers
      - Runtime registration
      - Hot-swapping support
```

## Dependency Injection Container

### Service Registration
```yaml
container:
  services:
    # Core Services
    - name: llm
      interface: ILanguageModel
      provider: ${LLM_PROVIDER:qwen}
      singleton: true
      
    - name: vision
      interface: IVisionModel
      provider: ${VISION_PROVIDER:dotocr}
      singleton: true
      
    - name: database
      interface: IDatabase
      provider: PostgreSQLProvider
      config:
        connection_string: ${DATABASE_URL}
        
    - name: cache
      interface: ICache
      provider: RedisProvider
      config:
        host: redis
        port: 6379
        
    - name: agent
      interface: IAgent
      dependencies:
        - llm
        - vision
        - tool_registry
```

## Test-Driven Development Strategy

### Test Structure
```
tests/
├── unit/                    # Unit tests for each component
│   ├── providers/
│   │   ├── test_qwen_provider.py
│   │   ├── test_openai_provider.py
│   │   └── test_dotocr_provider.py
│   ├── tools/
│   │   ├── test_sql_tool.py
│   │   └── test_calendar_tool.py
│   └── services/
│       ├── test_meal_planning.py
│       └── test_expense_tracking.py
├── integration/            # Integration tests
│   ├── test_llm_tool_integration.py
│   ├── test_vision_pipeline.py
│   └── test_end_to_end_flows.py
├── contracts/              # Contract tests for interfaces
│   ├── test_ilanguage_model_contract.py
│   ├── test_ivision_model_contract.py
│   └── test_itool_contract.py
├── fixtures/              # Test fixtures and mocks
│   ├── mock_providers.py
│   ├── sample_data.py
│   └── docker_fixtures.py
└── performance/           # Performance tests
    ├── test_llm_throughput.py
    └── test_concurrent_requests.py
```

### Testing Principles
1. **Write Tests First**: Define expected behavior before implementation
2. **Contract Tests**: Ensure all providers conform to interfaces
3. **Mock External Dependencies**: Use mock providers for unit tests
4. **Real Integration Tests**: Use Docker containers for integration tests
5. **Property-Based Testing**: Use hypothesis for edge cases
6. **Mutation Testing**: Ensure test quality with mutmut

### Test Examples

#### Contract Test for ILanguageModel
```python
# tests/contracts/test_ilanguage_model_contract.py
class ILanguageModelContract:
    """Contract that all LLM providers must satisfy"""
    
    async def test_must_implement_generate(provider):
        """Provider must implement generate method"""
        response = await provider.generate("Hello")
        assert isinstance(response, ModelResponse)
        assert response.content
        assert response.model_name
        
    async def test_must_handle_tools(provider):
        """Provider must handle tool calling"""
        tools = [{"name": "get_weather", "parameters": {...}}]
        response = await provider.generate("What's the weather?", tools=tools)
        assert response.tools_called is not None
        
    async def test_must_support_streaming(provider):
        """Provider must support streaming"""
        stream = provider.stream_generate("Tell me a story")
        chunks = [chunk async for chunk in stream]
        assert len(chunks) > 0
```

#### Unit Test with Mocks
```python
# tests/unit/services/test_meal_planning.py
class TestMealPlanningService:
    
    @pytest.fixture
    def mock_llm(self):
        """Mock LLM provider"""
        llm = Mock(spec=ILanguageModel)
        llm.generate.return_value = ModelResponse(
            content="Monday: Pasta, Tuesday: Salad...",
            model_name="mock"
        )
        return llm
    
    async def test_generate_weekly_plan(self, mock_llm, mock_db):
        """Test weekly meal plan generation"""
        service = MealPlanningService(llm=mock_llm, db=mock_db)
        plan = await service.generate_weekly_plan(user_id="123")
        
        assert plan.week_start
        assert len(plan.meals) == 7
        mock_llm.generate.assert_called_once()
```

## CI/CD Pipeline

### GitHub Actions Workflow
```yaml
# .github/workflows/ci.yml
name: CI/CD Pipeline

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        python-version: [3.11, 3.12]
    
    steps:
      - uses: actions/checkout@v3
      
      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v2
      
      - name: Start test containers
        run: docker compose -f docker-compose.test.yml up -d
      
      - name: Run unit tests
        run: docker compose exec -T test pytest tests/unit --cov=app --cov-report=xml
      
      - name: Run integration tests
        run: docker compose exec -T test pytest tests/integration
      
      - name: Run contract tests
        run: docker compose exec -T test pytest tests/contracts
      
      - name: Upload coverage
        uses: codecov/codecov-action@v3
        with:
          file: ./coverage.xml
      
      - name: Run security scan
        run: docker run --rm -v "$PWD":/src aquasec/trivy fs /src
      
      - name: Run linting
        run: docker compose exec -T test ruff check app/
      
      - name: Run type checking
        run: docker compose exec -T test mypy app/

  build:
    needs: test
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main'
    
    steps:
      - uses: actions/checkout@v3
      
      - name: Build Docker images
        run: |
          docker buildx build --platform linux/amd64,linux/arm64 \
            -t ghcr.io/${{ github.repository }}/ultron:${{ github.sha }} \
            -t ghcr.io/${{ github.repository }}/ultron:latest \
            --push .

  deploy:
    needs: build
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main'
    
    steps:
      - name: Deploy to staging
        run: |
          # Deploy to staging environment
          # Could use ArgoCD, Flux, or kubectl
```

### Testing Containers
```yaml
# docker-compose.test.yml
version: '3.8'

services:
  test:
    build:
      context: .
      dockerfile: Dockerfile.test
      target: test
    volumes:
      - .:/app
      - /app/.venv  # Don't override venv
    environment:
      - TESTING=true
      - DATABASE_URL=postgresql://test:test@postgres-test:5432/test
    depends_on:
      - postgres-test
      - redis-test
    command: pytest --watch

  postgres-test:
    image: postgres:15-alpine
    environment:
      POSTGRES_USER: test
      POSTGRES_PASSWORD: test
      POSTGRES_DB: test
    tmpfs:
      - /var/lib/postgresql/data

  redis-test:
    image: redis:7-alpine
    command: redis-server --save ""

  mock-llm:
    image: ghcr.io/ultron/mock-llm:latest
    ports:
      - "8001:8000"
    environment:
      - MOCK_RESPONSES_FILE=/mocks/responses.json
```

## Containerization Strategy

### Multi-Stage Dockerfile
```dockerfile
# Dockerfile
# Stage 1: Base dependencies
FROM python:3.11-slim AS base
WORKDIR /app
COPY requirements/base.txt .
RUN pip install --no-cache-dir -r base.txt

# Stage 2: Development
FROM base AS development
COPY requirements/dev.txt .
RUN pip install --no-cache-dir -r dev.txt
COPY . .
CMD ["uvicorn", "app.main:app", "--reload", "--host", "0.0.0.0"]

# Stage 3: Testing
FROM development AS test
COPY requirements/test.txt .
RUN pip install --no-cache-dir -r test.txt
CMD ["pytest"]

# Stage 4: Production build
FROM base AS builder
COPY . .
RUN python -m compileall app/

# Stage 5: Production runtime
FROM python:3.11-slim AS production
WORKDIR /app
COPY --from=builder /app .
RUN useradd -m -u 1000 ultron && chown -R ultron:ultron /app
USER ultron
CMD ["gunicorn", "app.main:app", "-w", "4", "-k", "uvicorn.workers.UvicornWorker"]
```

### Container Orchestration
```yaml
# docker-compose.yml
version: '3.8'

services:
  # Application containers
  api:
    image: ultron/api:${VERSION:-latest}
    environment:
      - LLM_PROVIDER=${LLM_PROVIDER:-qwen}
      - VISION_PROVIDER=${VISION_PROVIDER:-dotocr}
    depends_on:
      - postgres
      - redis
    networks:
      - backend
      - frontend

  # Provider containers (all optional/swappable)
  qwen:
    image: ultron/qwen-provider:${VERSION:-latest}
    profiles: ["qwen"]
    deploy:
      resources:
        reservations:
          devices:
            - driver: nvidia
              capabilities: [gpu]

  openai-proxy:
    image: ultron/openai-proxy:${VERSION:-latest}
    profiles: ["openai"]
    environment:
      - OPENAI_API_KEY=${OPENAI_API_KEY}

  dotocr:
    image: ultron/dotocr-provider:${VERSION:-latest}
    profiles: ["dotocr"]
    deploy:
      resources:
        reservations:
          devices:
            - driver: nvidia
              capabilities: [gpu]

  # Infrastructure containers
  postgres:
    image: postgres:15-alpine
    volumes:
      - postgres_data:/var/lib/postgresql/data
    networks:
      - backend

  redis:
    image: redis:7-alpine
    networks:
      - backend

  # Development tools (optional)
  pgadmin:
    image: dpage/pgadmin4
    profiles: ["dev"]
    networks:
      - backend

networks:
  frontend:
  backend:
    internal: true

volumes:
  postgres_data:
```

## Development Workflow

### 1. Feature Development
```bash
# 1. Create feature branch
git checkout -b feature/new-provider

# 2. Write tests first
docker compose run --rm test pytest tests/unit/providers/test_new_provider.py --watch

# 3. Implement until tests pass
# Code implementation...

# 4. Run all tests
docker compose run --rm test pytest

# 5. Push and create PR
git push origin feature/new-provider
```

### 2. Adding New Provider
```bash
# 1. Define provider interface compliance tests
# tests/contracts/test_new_provider_contract.py

# 2. Create provider implementation
# app/providers/new_provider.py

# 3. Register in provider factory
# app/core/factory.py

# 4. Add Docker container if needed
# docker/providers/new-provider/Dockerfile

# 5. Update configuration
# config/providers.yaml
```

### 3. Switching Providers at Runtime
```yaml
# Environment variables control providers
LLM_PROVIDER=openai          # Switch to OpenAI
VISION_PROVIDER=multimodal    # Switch to GPT-4V
CACHE_PROVIDER=memcached      # Switch cache backend

# Or via API
POST /api/admin/providers
{
  "llm": "anthropic",
  "vision": "azure"
}
```

## Monitoring and Observability

### OpenTelemetry Integration
```yaml
observability:
  tracing:
    - Every provider call is traced
    - Distributed tracing across services
    - Performance metrics per provider
  
  metrics:
    - Request latency by provider
    - Token usage by model
    - Error rates per provider
    - Cache hit rates
  
  logging:
    - Structured JSON logging
    - Correlation IDs across requests
    - Provider-specific log levels
```

### Health Checks
```yaml
health_checks:
  /health/live:
    - Basic liveness check
  
  /health/ready:
    - All providers initialized
    - Database connected
    - Cache available
  
  /health/providers:
    - Individual provider status
    - Model loading state
    - API connectivity
```

## Security Considerations

### Secret Management
```yaml
secrets:
  storage:
    - Never in code or configs
    - Environment variables in dev
    - Kubernetes secrets in prod
    - HashiCorp Vault for rotation
  
  providers:
    - Each provider has isolated secrets
    - API keys scoped to provider containers
    - No shared credentials
```

### Network Isolation
```yaml
networks:
  frontend:
    - Public facing services only
  
  backend:
    - Internal services
    - No internet access
  
  provider_network:
    - Provider containers only
    - Egress for API calls only
```

## Migration Strategy

### From Monolithic to Modular
```yaml
phase1:
  - Extract interfaces from existing code
  - Create adapter for current Qwen implementation
  - Add contract tests

phase2:
  - Implement provider factory
  - Add dependency injection
  - Create mock providers for testing

phase3:
  - Add alternative providers (OpenAI, etc.)
  - Implement provider switching
  - Add performance monitoring

phase4:
  - Full containerization
  - CI/CD pipeline
  - Production deployment
```