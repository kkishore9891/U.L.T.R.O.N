# ULTRON Test-Driven Development Strategy

## Testing Philosophy

### Core Principles
1. **Tests Before Code**: Write failing tests first, then implement
2. **100% Coverage Goal**: Every line of business logic tested
3. **Fast Feedback**: Tests run in seconds, not minutes
4. **Isolated Testing**: Each test independent and reproducible
5. **Contract Testing**: Ensure providers meet interface requirements

## Test Pyramid

```
         ┌─────┐
        /       \        E2E Tests (5%)
       /  E2E    \       - Full user journeys
      /           \      - Production-like environment
     ───────────────
    /               \    Integration Tests (20%)
   /  Integration    \   - Service interactions
  /                   \  - Database operations
 ───────────────────────
/                       \ Unit Tests (75%)
/      Unit Tests        \- Business logic
/                         \- Individual components
───────────────────────────
```

## Test Categories

### 1. Unit Tests
Location: `tests/unit/`

#### Provider Tests
```python
# tests/unit/providers/test_qwen_provider.py
import pytest
from unittest.mock import Mock, AsyncMock
from app.providers.qwen_provider import QwenProvider
from app.core.interfaces import ModelResponse, ModelCapability

class TestQwenProvider:
    """Test Qwen LLM provider implementation"""
    
    @pytest.fixture
    def mock_http_client(self):
        """Mock HTTP client for API calls"""
        client = Mock()
        client.post = AsyncMock()
        return client
    
    @pytest.fixture
    async def provider(self, mock_http_client):
        """Create provider with mocked dependencies"""
        provider = QwenProvider(
            endpoint="http://test:8000",
            client=mock_http_client
        )
        await provider.initialize()
        return provider
    
    async def test_generate_simple_response(self, provider, mock_http_client):
        """Test basic text generation"""
        # Arrange
        mock_http_client.post.return_value = {
            "choices": [{
                "message": {"content": "Hello!"},
                "finish_reason": "stop"
            }],
            "usage": {"total_tokens": 10}
        }
        
        # Act
        response = await provider.generate("Say hello")
        
        # Assert
        assert isinstance(response, ModelResponse)
        assert response.content == "Hello!"
        assert response.model_name == "qwen3-4b"
        assert response.usage["total_tokens"] == 10
    
    async def test_generate_with_tools(self, provider, mock_http_client):
        """Test generation with tool calling"""
        # Arrange
        tools = [{
            "name": "get_weather",
            "description": "Get weather info",
            "parameters": {"type": "object"}
        }]
        
        mock_http_client.post.return_value = {
            "choices": [{
                "message": {
                    "content": "I'll check the weather",
                    "tool_calls": [{
                        "function": {
                            "name": "get_weather",
                            "arguments": '{"location": "NYC"}'
                        }
                    }]
                }
            }]
        }
        
        # Act
        response = await provider.generate(
            "What's the weather?",
            tools=tools
        )
        
        # Assert
        assert response.tools_called
        assert response.tools_called[0]["name"] == "get_weather"
    
    async def test_thinking_mode_detection(self, provider):
        """Test thinking mode is properly detected"""
        # Act
        response = await provider.generate("<think>Complex problem</think>")
        
        # Assert
        assert response.thinking_content is not None
    
    def test_capability_support(self, provider):
        """Test capability checking"""
        assert provider.supports_capability(ModelCapability.TEXT_GENERATION)
        assert provider.supports_capability(ModelCapability.TOOL_CALLING)
        assert provider.supports_capability(ModelCapability.REASONING)
        assert not provider.supports_capability(ModelCapability.SPEECH)
    
    async def test_health_check_success(self, provider, mock_http_client):
        """Test health check when service is up"""
        mock_http_client.get = AsyncMock(return_value={"status": "ok"})
        
        assert await provider.health_check() is True
    
    async def test_stream_generation(self, provider, mock_http_client):
        """Test streaming response generation"""
        # Arrange
        mock_http_client.stream = AsyncMock()
        mock_http_client.stream.return_value = [
            b'data: {"choices": [{"delta": {"content": "Hello"}}]}\n',
            b'data: {"choices": [{"delta": {"content": " world"}}]}\n',
            b'data: [DONE]\n'
        ]
        
        # Act
        chunks = []
        async for chunk in provider.stream_generate("Say hello"):
            chunks.append(chunk)
        
        # Assert
        assert chunks == ["Hello", " world"]
```

#### Service Tests
```python
# tests/unit/services/test_meal_planning_service.py
import pytest
from datetime import date, timedelta
from unittest.mock import Mock, AsyncMock
from app.services.meal_planning import MealPlanningService
from app.core.interfaces import ILanguageModel, IDatabase

class TestMealPlanningService:
    """Test meal planning business logic"""
    
    @pytest.fixture
    def mock_llm(self):
        llm = Mock(spec=ILanguageModel)
        llm.generate = AsyncMock()
        return llm
    
    @pytest.fixture
    def mock_db(self):
        db = Mock(spec=IDatabase)
        db.fetch_all = AsyncMock()
        db.execute = AsyncMock()
        return db
    
    @pytest.fixture
    def service(self, mock_llm, mock_db):
        return MealPlanningService(llm=mock_llm, db=mock_db)
    
    async def test_generate_weekly_plan(self, service, mock_llm, mock_db):
        """Test generating a weekly meal plan"""
        # Arrange
        user_id = "user123"
        mock_db.fetch_all.return_value = [
            {"item_name": "chicken", "quantity": 2},
            {"item_name": "rice", "quantity": 1}
        ]
        
        mock_llm.generate.return_value = Mock(
            content="""
            Monday: Chicken stir-fry with rice
            Tuesday: Leftover chicken salad
            Wednesday: Rice bowl with vegetables
            """
        )
        
        # Act
        plan = await service.generate_weekly_plan(user_id)
        
        # Assert
        assert plan.user_id == user_id
        assert plan.week_start == date.today() - timedelta(days=date.today().weekday())
        assert len(plan.meals) == 7
        assert "Chicken stir-fry" in plan.meals["monday"]
    
    async def test_check_ingredient_availability(self, service, mock_db):
        """Test checking if ingredients are available"""
        # Arrange
        ingredients = ["tomatoes", "pasta", "cheese"]
        mock_db.fetch_all.return_value = [
            {"item_name": "tomatoes", "quantity": 5},
            {"item_name": "pasta", "quantity": 2}
        ]
        
        # Act
        available, missing = await service.check_ingredients(ingredients)
        
        # Assert
        assert "tomatoes" in available
        assert "pasta" in available
        assert "cheese" in missing
```

### 2. Integration Tests
Location: `tests/integration/`

```python
# tests/integration/test_llm_tool_integration.py
import pytest
from app.providers.qwen_provider import QwenProvider
from app.tools.sql_tool import SQLTool
from app.core.agent import Agent

@pytest.mark.integration
class TestLLMToolIntegration:
    """Test LLM and tool integration"""
    
    @pytest.fixture
    async def agent(self, test_database):
        """Create real agent with test database"""
        llm = QwenProvider(endpoint="http://qwen-test:8000")
        await llm.initialize()
        
        sql_tool = SQLTool(database=test_database)
        
        agent = Agent(llm=llm)
        agent.register_tool(sql_tool)
        
        return agent
    
    async def test_agent_uses_sql_tool(self, agent):
        """Test agent correctly uses SQL tool for database queries"""
        # Act
        response = await agent.process_message(
            "How many items are expiring this week?"
        )
        
        # Assert
        assert "sql_query" in response.tools_called[0]["name"]
        assert "SELECT" in response.tools_called[0]["parameters"]["query"]
        assert "expiring" in response.content.lower()
    
    async def test_multi_tool_execution(self, agent):
        """Test agent can use multiple tools in sequence"""
        # Act
        response = await agent.process_message(
            "Check inventory and create shopping list for missing items"
        )
        
        # Assert
        assert len(response.tools_called) >= 2
        tool_names = [t["name"] for t in response.tools_called]
        assert "check_inventory" in tool_names
        assert "create_shopping_list" in tool_names
```

### 3. Contract Tests
Location: `tests/contracts/`

```python
# tests/contracts/test_language_model_contract.py
import pytest
from typing import Type
from app.core.interfaces import ILanguageModel, ModelResponse

class LanguageModelContract:
    """Contract that all language model providers must satisfy"""
    
    @pytest.fixture
    def provider_class(self) -> Type[ILanguageModel]:
        """Override in subclass to provide the provider class"""
        raise NotImplementedError
    
    async def test_implements_interface(self, provider_class):
        """Provider must implement ILanguageModel interface"""
        assert issubclass(provider_class, ILanguageModel)
    
    async def test_generate_returns_model_response(self, provider):
        """generate() must return ModelResponse"""
        response = await provider.generate("test")
        
        assert isinstance(response, ModelResponse)
        assert response.content
        assert response.model_name
        assert response.usage
    
    async def test_handles_empty_input(self, provider):
        """Provider must handle empty input gracefully"""
        response = await provider.generate("")
        assert isinstance(response, ModelResponse)
    
    async def test_handles_max_tokens(self, provider):
        """Provider must respect max_tokens parameter"""
        response = await provider.generate(
            "Write a long story",
            max_tokens=10
        )
        
        # Token count should be roughly limited
        assert len(response.content.split()) <= 15
    
    async def test_stream_generate_yields_strings(self, provider):
        """stream_generate must yield strings"""
        chunks = []
        async for chunk in provider.stream_generate("test"):
            assert isinstance(chunk, str)
            chunks.append(chunk)
        
        assert len(chunks) > 0
    
    async def test_health_check_returns_bool(self, provider):
        """health_check must return boolean"""
        result = await provider.health_check()
        assert isinstance(result, bool)


# Concrete test classes for each provider
class TestQwenProviderContract(LanguageModelContract):
    @pytest.fixture
    def provider_class(self):
        from app.providers.qwen_provider import QwenProvider
        return QwenProvider
    
    @pytest.fixture
    async def provider(self):
        from app.providers.qwen_provider import QwenProvider
        p = QwenProvider(endpoint="http://test:8000")
        await p.initialize()
        return p


class TestOpenAIProviderContract(LanguageModelContract):
    @pytest.fixture
    def provider_class(self):
        from app.providers.openai_provider import OpenAIProvider
        return OpenAIProvider
    
    @pytest.fixture
    async def provider(self):
        from app.providers.openai_provider import OpenAIProvider
        p = OpenAIProvider(api_key="test-key")
        await p.initialize()
        return p
```

### 4. End-to-End Tests
Location: `tests/e2e/`

```python
# tests/e2e/test_meal_planning_flow.py
import pytest
from datetime import date
import httpx

@pytest.mark.e2e
class TestMealPlanningE2E:
    """End-to-end test for meal planning feature"""
    
    @pytest.fixture
    async def client(self):
        """HTTP client for API calls"""
        async with httpx.AsyncClient(base_url="http://api:8000") as client:
            yield client
    
    @pytest.fixture
    async def authenticated_client(self, client):
        """Client with authentication"""
        # Login
        response = await client.post("/auth/login", json={
            "username": "testuser",
            "password": "testpass"
        })
        token = response.json()["access_token"]
        
        # Add auth header
        client.headers["Authorization"] = f"Bearer {token}"
        return client
    
    async def test_complete_meal_planning_flow(self, authenticated_client):
        """Test complete meal planning workflow"""
        
        # 1. Check current inventory
        inventory_response = await authenticated_client.get("/api/inventory")
        assert inventory_response.status_code == 200
        current_items = inventory_response.json()["items"]
        
        # 2. Get Lidl discounts
        discounts_response = await authenticated_client.get("/api/discounts/lidl")
        assert discounts_response.status_code == 200
        discounts = discounts_response.json()["offers"]
        
        # 3. Generate meal plan
        plan_response = await authenticated_client.post("/api/meal-plans/generate", json={
            "preferences": ["vegetarian", "low-carb"],
            "budget": 500,
            "people": 2
        })
        assert plan_response.status_code == 201
        plan = plan_response.json()
        
        # 4. Verify plan structure
        assert plan["week_start"] == str(date.today())
        assert len(plan["meals"]) == 7
        assert plan["shopping_list"]
        assert plan["estimated_cost"] <= 500
        
        # 5. Execute plan (mark Monday as completed)
        execute_response = await authenticated_client.post(
            f"/api/meal-plans/{plan['id']}/execute",
            json={
                "day": "monday",
                "meal": plan["meals"]["monday"],
                "completed": True
            }
        )
        assert execute_response.status_code == 200
        
        # 6. Verify execution recorded
        status_response = await authenticated_client.get(
            f"/api/meal-plans/{plan['id']}"
        )
        updated_plan = status_response.json()
        assert updated_plan["executed_meals"]["monday"]["completed"] is True
```

## Testing Infrastructure

### Docker Test Environment
```yaml
# docker-compose.test.yml
version: '3.8'

services:
  test-runner:
    build:
      context: .
      dockerfile: Dockerfile
      target: test
    volumes:
      - .:/app
      - test-cache:/app/.pytest_cache
    environment:
      - TESTING=true
      - DATABASE_URL=postgresql://test:test@postgres-test:5432/test
      - REDIS_URL=redis://redis-test:6379
      - LLM_PROVIDER=mock
      - VISION_PROVIDER=mock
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
      - /var/lib/postgresql/data  # In-memory for speed

  redis-test:
    image: redis:7-alpine
    command: redis-server --save ""  # No persistence

  mock-llm:
    build:
      context: ./tests/mocks
      dockerfile: Dockerfile.mock-llm
    ports:
      - "8001:8000"

volumes:
  test-cache:
```

### Mock Providers
```python
# tests/mocks/mock_providers.py
from app.core.interfaces import ILanguageModel, ModelResponse
from typing import Dict, Any, List

class MockLLMProvider(ILanguageModel):
    """Mock LLM for testing"""
    
    def __init__(self, responses: Dict[str, str] = None):
        self.responses = responses or {}
        self.calls = []
    
    async def initialize(self):
        pass
    
    async def generate(
        self,
        prompt: str,
        **kwargs
    ) -> ModelResponse:
        # Record call
        self.calls.append({
            "prompt": prompt,
            "kwargs": kwargs
        })
        
        # Return predefined response or default
        content = self.responses.get(prompt, f"Mock response to: {prompt}")
        
        return ModelResponse(
            content=content,
            model_name="mock-llm",
            usage={"total_tokens": len(content.split())}
        )
    
    async def stream_generate(self, prompt: str, **kwargs):
        response = await self.generate(prompt, **kwargs)
        for word in response.content.split():
            yield word + " "
    
    def supports_capability(self, capability):
        return True  # Support everything for testing
    
    async def health_check(self):
        return True
    
    @property
    def model_info(self):
        return {
            "name": "mock-llm",
            "version": "test",
            "context_size": 100000
        }
```

## Test Execution Strategy

### Local Development
```bash
# Run all tests
docker compose -f docker-compose.test.yml run --rm test-runner pytest

# Run with coverage
docker compose -f docker-compose.test.yml run --rm test-runner \
  pytest --cov=app --cov-report=html

# Run specific test file
docker compose -f docker-compose.test.yml run --rm test-runner \
  pytest tests/unit/providers/test_qwen_provider.py

# Run with watch mode (auto-rerun on changes)
docker compose -f docker-compose.test.yml run --rm test-runner \
  pytest-watch

# Run only fast tests
docker compose -f docker-compose.test.yml run --rm test-runner \
  pytest -m "not slow"
```

### CI Pipeline
```yaml
# Test stages in CI
stages:
  - unit:         # < 10 seconds
      parallel: true
      fail_fast: true
  
  - integration:  # < 1 minute
      parallel: true
      retry: 2
  
  - contracts:    # < 30 seconds
      parallel: false
      required: true
  
  - e2e:         # < 5 minutes
      parallel: false
      environments: [staging]
```

## Test Data Management

### Fixtures
```python
# tests/fixtures/data.py
import pytest
from datetime import date, timedelta

@pytest.fixture
def sample_inventory():
    """Sample inventory items"""
    return [
        {"item_name": "milk", "quantity": 1, "unit": "liter", "expiry_date": date.today() + timedelta(days=3)},
        {"item_name": "bread", "quantity": 2, "unit": "loaves", "expiry_date": date.today() + timedelta(days=2)},
        {"item_name": "eggs", "quantity": 12, "unit": "pieces", "expiry_date": date.today() + timedelta(days=7)}
    ]

@pytest.fixture
def sample_recipes():
    """Sample recipes"""
    return [
        {
            "name": "Scrambled Eggs",
            "ingredients": [{"name": "eggs", "quantity": 3}, {"name": "milk", "quantity": 0.1}],
            "instructions": ["Beat eggs", "Add milk", "Cook in pan"]
        }
    ]
```

### Database Fixtures
```python
# tests/fixtures/database.py
import pytest
import asyncpg
from app.core.database import Database

@pytest.fixture
async def test_database():
    """Create test database with schema"""
    # Create test database
    conn = await asyncpg.connect("postgresql://test:test@postgres-test:5432/postgres")
    await conn.execute("DROP DATABASE IF EXISTS test")
    await conn.execute("CREATE DATABASE test")
    await conn.close()
    
    # Apply schema
    db = Database("postgresql://test:test@postgres-test:5432/test")
    await db.connect()
    await db.apply_migrations()
    
    yield db
    
    # Cleanup
    await db.disconnect()
```

## Performance Testing

```python
# tests/performance/test_llm_performance.py
import pytest
import time
import asyncio
from statistics import mean, stdev

@pytest.mark.performance
class TestLLMPerformance:
    """Performance benchmarks for LLM providers"""
    
    async def test_response_time(self, provider):
        """Test average response time"""
        times = []
        
        for _ in range(10):
            start = time.perf_counter()
            await provider.generate("Hello")
            times.append(time.perf_counter() - start)
        
        avg_time = mean(times)
        assert avg_time < 1.0, f"Average response time {avg_time}s exceeds 1s"
    
    async def test_concurrent_requests(self, provider):
        """Test handling concurrent requests"""
        async def make_request():
            return await provider.generate("Test")
        
        start = time.perf_counter()
        responses = await asyncio.gather(*[make_request() for _ in range(10)])
        total_time = time.perf_counter() - start
        
        assert all(r.content for r in responses)
        assert total_time < 5.0, "Concurrent requests took too long"
    
    async def test_throughput(self, provider):
        """Test tokens per second throughput"""
        prompt = "Write a 500 word essay about technology"
        
        start = time.perf_counter()
        response = await provider.generate(prompt, max_tokens=500)
        duration = time.perf_counter() - start
        
        tokens = response.usage["total_tokens"]
        throughput = tokens / duration
        
        assert throughput > 50, f"Throughput {throughput} tokens/s below minimum"
```

## Test Quality Metrics

### Coverage Requirements
- Unit tests: 95% coverage
- Integration tests: 80% coverage
- Critical paths: 100% coverage

### Mutation Testing
```bash
# Run mutation testing to verify test quality
docker compose run --rm test-runner mutmut run --paths-to-mutate=app/

# View results
docker compose run --rm test-runner mutmut results
```

### Test Speed Requirements
- Unit tests: < 100ms per test
- Integration tests: < 1s per test
- E2E tests: < 10s per test
- Full test suite: < 5 minutes