# ULTRON Developer Documentation

## Architecture Overview

ULTRON uses a **modular, provider-agnostic architecture** where every external dependency is abstracted behind interfaces. This allows swapping any component (LLM, Vision, Database) at runtime without changing business logic. All development follows **Test-Driven Development** with **pure containerization**.

## Core Design Principles

### 1. Complete Abstraction
- **Every dependency** is behind an interface (ILanguageModel, IVisionModel, ITool, etc.)
- **Business logic** never knows about specific providers
- **Runtime switching** via environment variables or API calls
- **Contract testing** ensures all providers work consistently

### 2. Test-Driven Development
- **Tests written first** for every feature
- **Contract tests** verify provider compliance
- **95%+ coverage** requirement for business logic
- **Mock providers** for isolated unit testing

### 3. Pure Containerization
- **Zero host dependencies** except Docker
- **Everything runs in containers** including development
- **Provider containers** can be enabled/disabled via profiles
- **Reproducible environments** across dev/test/prod

## Provider Architecture

### Interface Layer
```python
# app/core/interfaces.py
from abc import ABC, abstractmethod

class ILanguageModel(ABC):
    @abstractmethod
    async def generate(self, prompt: str, **kwargs) -> ModelResponse:
        """Generate text using ANY LLM provider"""
        pass
    
    @abstractmethod
    async def health_check(self) -> bool:
        """Check provider health"""
        pass

class IVisionModel(ABC):
    @abstractmethod
    async def process_image(self, image_path: str, **kwargs) -> VisionResponse:
        """Process image using ANY vision provider"""
        pass

class ITool(ABC):
    @abstractmethod
    async def execute(self, **parameters) -> ToolResult:
        """Execute tool with ANY implementation"""
        pass
```

### Provider Factory
```python
# app/core/factory.py
class ProviderFactory:
    def create_llm_provider(self, provider_name: str) -> ILanguageModel:
        """Create ANY LLM provider at runtime"""
        providers = {
            "qwen": QwenProvider,
            "openai": OpenAIProvider,
            "anthropic": AnthropicProvider,
            "local": LocalProvider,
            "ollama": OllamaProvider
        }
        return providers[provider_name](**config)
```

### Business Logic (Provider-Agnostic)
```python
# app/services/calendar_service.py
class CalendarService:
    def __init__(self, llm: ILanguageModel, db: IDatabase):
        self.llm = llm  # Could be ANY provider
        self.db = db    # Could be ANY database
    
    async def create_event(self, text: str):
        # This works with ANY LLM provider
        response = await self.llm.generate(f"Parse: {text}")
        # This works with ANY database provider
        await self.db.execute("INSERT INTO events ...")
```

## Available Providers

### Language Model Providers
| Provider | Use Case | Configuration |
|----------|----------|---------------|
| **QwenProvider** | Default local LLM | `QWEN_ENDPOINT=http://qwen:8000` |
| **OpenAIProvider** | Cloud fallback | `OPENAI_API_KEY=your-key` |
| **AnthropicProvider** | Advanced reasoning | `ANTHROPIC_API_KEY=your-key` |
| **LocalProvider** | GGUF models | `MODEL_PATH=/models/llama.gguf` |
| **OllamaProvider** | Simple local | `OLLAMA_ENDPOINT=http://ollama:11434` |

### Vision Model Providers
| Provider | Use Case | Configuration |
|----------|----------|---------------|
| **DOTOCRProvider** | Receipt processing | `OCR_ENDPOINT=http://ocr:8002` |
| **MultimodalLLMProvider** | GPT-4V, Claude Vision | `OPENAI_API_KEY=your-key` |
| **TesseractProvider** | Fallback OCR | `TESSERACT_LANG=eng+swe` |
| **AzureFormRecognizerProvider** | Cloud OCR | `AZURE_ENDPOINT=your-endpoint` |

### Database Providers
| Provider | Use Case | Configuration |
|----------|----------|---------------|
| **PostgreSQLProvider** | Default database | `DATABASE_URL=postgresql://...` |
| **MySQLProvider** | Alternative SQL | `MYSQL_URL=mysql://...` |
| **MongoDBProvider** | Document store | `MONGODB_URL=mongodb://...` |
| **SQLiteProvider** | Development/testing | `SQLITE_PATH=/data/test.db` |

## Development Workflow

### 1. Test-Driven Development
```bash
# 1. Write failing test first
docker compose -f docker-compose.test.yml run test-runner \
  pytest tests/unit/test_new_feature.py --watch

# 2. See test fail (red phase)
# 3. Write minimal code to pass (green phase)  
# 4. Refactor with confidence
# 5. Push - CI validates everything
```

### 2. Adding New Provider
```bash
# 1. Write contract test
# tests/contracts/test_new_provider_contract.py
class TestNewProviderContract(LanguageModelContract):
    @pytest.fixture
    async def provider(self):
        return NewProvider(config)

# 2. Implement interface
# app/providers/new_provider.py
class NewProvider(ILanguageModel):
    async def generate(self, prompt: str) -> ModelResponse:
        # Implementation here
        pass

# 3. Register in factory
# app/core/factory.py
self._llm_providers["new"] = NewProvider

# 4. Test compliance
docker compose -f docker-compose.test.yml run test-runner \
  pytest tests/contracts/test_new_provider_contract.py
```

### 3. Provider Switching
```bash
# Via environment variables
export LLM_PROVIDER=openai
export VISION_PROVIDER=gpt4v
docker compose restart api

# Via API call
curl -X POST http://localhost:8000/api/admin/providers \
  -H "Content-Type: application/json" \
  -d '{"llm": "anthropic", "vision": "claude-vision"}'

# Via request headers
curl -H "X-LLM-Provider: claude" http://localhost:8000/api/chat
```

## Container Architecture

### Service Containers
```yaml
# docker-compose.yml
services:
  # Core application (always running)
  api:
    image: ultron/api
    environment:
      - LLM_PROVIDER=${LLM_PROVIDER:-qwen}
      - VISION_PROVIDER=${VISION_PROVIDER:-dotocr}
  
  # Provider containers (profile-based)
  qwen:
    image: ultron/qwen-provider
    profiles: ["qwen"]
    
  openai-proxy:
    image: ultron/openai-proxy
    profiles: ["openai"]
```

### Starting Different Configurations
```bash
# Local GPU setup
docker compose --profile qwen --profile dotocr up -d

# Cloud-only setup  
docker compose --profile openai up -d

# Hybrid setup
docker compose --profile openai --profile dotocr up -d

# Test environment
docker compose -f docker-compose.test.yml up -d
```

## Testing Strategy

### Test Hierarchy
```
tests/
├── contracts/          # Provider compliance tests (CRITICAL)
│   ├── test_llm_contract.py
│   ├── test_vision_contract.py
│   └── test_database_contract.py
├── unit/               # Business logic tests (95% coverage)
│   ├── services/
│   ├── providers/
│   └── core/
├── integration/        # Service interaction tests
│   ├── test_api_endpoints.py
│   └── test_provider_switching.py
└── e2e/               # Full user journey tests
    └── test_meal_planning_flow.py
```

### Contract Testing (Critical)
```python
# tests/contracts/test_llm_contract.py
class LanguageModelContract:
    """ALL LLM providers must pass these tests"""
    
    async def test_generate_returns_model_response(self, provider):
        response = await provider.generate("Hello")
        assert isinstance(response, ModelResponse)
        assert response.content
        assert response.model_name
    
    async def test_health_check_returns_bool(self, provider):
        health = await provider.health_check()
        assert isinstance(health, bool)

# Every provider must implement this contract
class TestQwenContract(LanguageModelContract): ...
class TestOpenAIContract(LanguageModelContract): ...
class TestAnthropicContract(LanguageModelContract): ...
```

### Running Tests
```bash
# All tests
docker compose -f docker-compose.test.yml run test-runner pytest

# Contract tests only (verify provider compliance)
docker compose -f docker-compose.test.yml run test-runner \
  pytest tests/contracts/

# Unit tests with coverage
docker compose -f docker-compose.test.yml run test-runner \
  pytest tests/unit --cov=app --cov-report=html

# Test with specific provider
export LLM_PROVIDER=openai
docker compose -f docker-compose.test.yml run test-runner \
  pytest tests/integration/

# Watch mode for TDD
docker compose -f docker-compose.test.yml run test-runner \
  pytest-watch tests/unit/
```

## Configuration Management

### Environment-Based Configuration
```bash
# .env - Controls all providers
LLM_PROVIDER=qwen          # or openai, anthropic, local
VISION_PROVIDER=dotocr     # or gpt4v, claude-vision, tesseract
DATABASE_PROVIDER=postgres # or mysql, mongodb
CACHE_PROVIDER=redis       # or memcached

# Provider-specific configs
QWEN_ENDPOINT=http://qwen:8000
OPENAI_API_KEY=${OPENAI_API_KEY}
DB_PASSWORD=${DB_PASSWORD}  # Never hardcoded
```

### Provider Configuration File
```yaml
# config/providers.yaml
providers:
  llm:
    default: ${LLM_PROVIDER}
    qwen:
      endpoint: http://qwen:8000
      model_path: /data/models/qwen3-4b
    openai:
      api_key: ${OPENAI_API_KEY}
      model: gpt-4-turbo
      rate_limit: 60
```

## API Endpoints

### Core Endpoints
```http
# Chat with provider switching
POST /api/chat
X-LLM-Provider: openai
X-Vision-Provider: gpt4v

# Provider management
GET /api/admin/providers
POST /api/admin/providers
{"llm": "anthropic", "vision": "claude-vision"}

# Health checks
GET /health                    # Overall system
GET /health/providers         # Individual providers
GET /health/infrastructure    # Database, cache, etc.
```

### Provider-Agnostic Responses
```json
{
  "response": "Calendar event created successfully",
  "processed_by": {
    "llm": "openai-gpt4",
    "vision": "gpt4v", 
    "database": "postgresql"
  },
  "execution_time_ms": 1234,
  "tools_used": ["calendar_tool", "sql_tool"]
}
```

## Performance Monitoring

### Provider Metrics
```python
# Automatic metrics collection
@monitor_provider_performance
async def generate(self, prompt: str) -> ModelResponse:
    # Metrics tracked automatically:
    # - Response time per provider
    # - Token usage per model
    # - Error rates per provider
    # - Cache hit rates
```

### Health Monitoring
```bash
# Check all providers
curl http://localhost:8000/health/providers

# Provider-specific metrics
curl http://localhost:8000/metrics | grep provider_

# Performance benchmarks
docker compose -f docker-compose.test.yml run test-runner \
  pytest tests/performance --benchmark-only
```

## Debugging

### Container Debugging
```bash
# Check running containers
docker compose ps

# View logs by service
docker compose logs qwen
docker compose logs api

# Debug inside container
docker compose exec api bash
docker compose exec qwen python -c "import torch; print(torch.cuda.is_available())"

# Resource usage
docker stats
```

### Provider Debugging
```bash
# Test provider directly
curl http://localhost:8000/health/providers

# Switch provider for debugging
export LLM_PROVIDER=mock
docker compose restart api

# Check provider configuration
docker compose exec api python -c "
from app.core.factory import ProviderFactory
factory = ProviderFactory()
print(factory.list_providers())
"
```

## Deployment

### Local Development
```bash
# Clone repository
git clone https://github.com/ultron/ultron.git
cd ultron

# Choose providers
export LLM_PROVIDER=qwen
export DB_PASSWORD=$(openssl rand -base64 32)

# Start services
docker compose --profile qwen up -d
```

### Production Deployment
```bash
# Use cloud providers (no GPU needed)
export LLM_PROVIDER=openai
export VISION_PROVIDER=gpt4v
export OPENAI_API_KEY=your-key

# Deploy
docker compose --profile openai up -d

# Health check
curl http://localhost:8000/health
```

### CI/CD Pipeline
```yaml
# .github/workflows/ci.yml
- name: Test all providers
  run: |
    for provider in qwen openai anthropic; do
      export LLM_PROVIDER=$provider
      docker compose -f docker-compose.test.yml run test-runner \
        pytest tests/contracts/
    done
```

## Key Resources

### Documentation
- **Architecture**: `context/architecture/modular-design.md`
- **Testing**: `context/architecture/testing-strategy.md`
- **Features**: `context/features/` (all provider-agnostic)
- **Deployment**: `context/operations/deployment.md`

### External Links
- [Qwen3-4B Model](https://huggingface.co/Qwen/Qwen3-4B)
- [DOT OCR 3B](https://huggingface.co/rednote-hilab/dots.ocr)
- [vLLM Documentation](https://docs.vllm.ai/)
- [Docker Compose](https://docs.docker.com/compose/)

This architecture ensures **complete provider independence** while maintaining **full functionality** and **high code quality** through comprehensive testing.