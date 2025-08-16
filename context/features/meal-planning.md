# Meal Planning Feature (Provider-Agnostic)

## Overview

The meal planning feature demonstrates **complete provider abstraction** where any LLM provider (Qwen, OpenAI, Claude, etc.) can handle meal planning logic. The business logic is fully separated from provider implementations, allowing runtime switching without code changes.

## Architecture (Modular Design)

### Core Components
1. **MealPlanningService**: Provider-agnostic business logic
2. **ILanguageModel Interface**: Abstract LLM operations for any provider
3. **IVisionModel Interface**: Abstract receipt/image processing
4. **ITool Interface**: Standardized tool contracts
5. **Provider Factory**: Runtime provider selection
6. **Contract Tests**: Ensure all providers work consistently

### Provider Pattern
```python
class MealPlanningService:
    def __init__(self, llm: ILanguageModel, vision: IVisionModel, db: IDatabase):
        # Any providers can be injected
        self.llm = llm      # Qwen, OpenAI, Claude, etc.
        self.vision = vision # DOT OCR, GPT-4V, Claude Vision, etc.
        self.db = db        # PostgreSQL, MySQL, MongoDB, etc.
```

## Implementation (Provider-Agnostic)

### Weekly Meal Plan Generation

```python
# meal_planning/meal_planner.py
from app.core.interfaces import ILanguageModel, IVisionModel, IDatabase
from app.core.container import DIContainer

class MealPlanGenerator:
    def __init__(self, llm: ILanguageModel, vision: IVisionModel, db: IDatabase):
        # Provider-agnostic dependencies
        self.llm = llm      # ANY LLM provider
        self.vision = vision # ANY vision provider
        self.db = db        # ANY database provider
    
    async def generate_weekly_plan(self, user_id: str, preferences: Dict):
        """Generate meal plan using ANY LLM provider"""
        
        # Fetch current inventory (database-agnostic)
        inventory = await self.db.fetch_all(
            "SELECT * FROM inventory WHERE user_id = $1", [user_id]
        )
        
        # Get grocery store discounts (could use any web scraping provider)
        discounts = await self.get_current_discounts()
        
        # Build context for ANY LLM
        context = {
            "current_inventory": inventory,
            "discounted_items": discounts,
            "dietary_preferences": preferences,
            "budget_limit": preferences.get("weekly_budget", 500)
        }
        
        # Generate using abstracted LLM interface
        prompt = self.build_meal_planning_prompt(context)
        response = await self.llm.generate(prompt, temperature=0.7)
        
        # Parse response (works with any provider)
        meal_plan = self.parse_meal_plan(response.content)
        
        # Save to database (database-agnostic)
        await self.save_meal_plan(meal_plan, user_id)
        
        return meal_plan

# Factory creates service with configured providers
def create_meal_planning_service(container: DIContainer):
    llm = container.get("llm")      # Runtime provider selection
    vision = container.get("vision") # Runtime provider selection
    db = container.get("database")  # Runtime provider selection
    return MealPlanGenerator(llm, vision, db)
```

### Receipt Processing (Vision Provider Agnostic)

```python
class ReceiptProcessor:
    def __init__(self, vision: IVisionModel, db: IDatabase):
        self.vision = vision  # ANY vision provider
        self.db = db         # ANY database provider
    
    async def process_receipt(self, image_path: str, user_id: str):
        """Process receipt using ANY vision provider"""
        
        # Use abstracted vision interface - works with any provider
        vision_response = await self.vision.process_image(
            image_path, 
            query="Extract all items, prices, and total from this receipt"
        )
        
        # Parse structured data (provider-agnostic)
        receipt_data = await self.vision.extract_receipt_data(image_path)
        
        # Update inventory using abstracted database
        for item in receipt_data.get("items", []):
            await self.db.execute(
                "INSERT INTO inventory (user_id, item_name, quantity) VALUES ($1, $2, $3)",
                [user_id, item["name"], item["quantity"]]
            )
        
        return {
            "items_processed": len(receipt_data.get("items", [])),
            "total_amount": receipt_data.get("total", 0),
            "processed_by": self.vision.model_info["name"]
        }
```

## Testing (Provider-Agnostic)

### Contract Tests (Critical for Provider Compliance)
```python
# tests/contracts/test_meal_planning_providers.py
import pytest
from app.core.interfaces import ILanguageModel
from meal_planning.meal_planner import MealPlanGenerator

class MealPlanningProviderContract:
    """Contract that ANY LLM provider must satisfy for meal planning"""
    
    async def test_can_generate_meal_plan(self, provider: ILanguageModel):
        # Test provider can generate meal plans
        prompt = """
        Create a 3-day meal plan with:
        - Available: chicken, rice, tomatoes
        - Budget: 200 SEK
        - Dietary: vegetarian options
        """
        response = await provider.generate(prompt)
        
        # Must contain meal suggestions
        content = response.content.lower()
        assert any(day in content for day in ["monday", "tuesday", "wednesday"])
        assert any(food in content for food in ["chicken", "rice", "tomatoes"])
    
    async def test_can_optimize_shopping_list(self, provider: ILanguageModel):
        # Test provider can create shopping lists
        response = await provider.generate(
            "Create shopping list for: pasta dish, salad, soup"
        )
        assert len(response.content) > 50  # Should provide detailed list

# Test with ALL providers
class TestQwenMealPlanningContract(MealPlanningProviderContract):
    @pytest.fixture
    async def provider(self):
        from app.providers.qwen_provider import QwenProvider
        provider = QwenProvider(endpoint="http://test:8000")
        await provider.initialize()
        return provider

class TestOpenAIMealPlanningContract(MealPlanningProviderContract):
    @pytest.fixture
    async def provider(self):
        from app.providers.openai_provider import OpenAIProvider
        provider = OpenAIProvider(api_key="test")
        await provider.initialize()
        return provider

# Unit Tests with Mocks
class TestMealPlanningService:
    @pytest.fixture
    def mock_llm(self):
        from unittest.mock import Mock, AsyncMock
        llm = Mock(spec=ILanguageModel)
        llm.generate = AsyncMock()
        return llm
    
    @pytest.fixture
    def service(self, mock_llm, mock_vision, mock_db):
        return MealPlanGenerator(mock_llm, mock_vision, mock_db)
    
    async def test_provider_agnostic_planning(self, service, mock_llm):
        # Arrange - Mock ANY provider response
        from app.core.interfaces import ModelResponse
        mock_llm.generate.return_value = ModelResponse(
            content="Monday: Pasta\nTuesday: Salad\nWednesday: Soup",
            model_name="any-provider",
            usage={}
        )
        
        # Act - Service works with ANY provider
        plan = await service.generate_weekly_plan("user123", {})
        
        # Assert - Business logic is provider-independent
        assert "Monday" in plan
        assert "Pasta" in plan["Monday"]
        mock_llm.generate.assert_called_once()
```

## API Integration (Provider-Agnostic)

### Meal Plan Generation Endpoint
```http
POST /api/meal-plans/generate
Content-Type: application/json
Authorization: Bearer {token}
X-LLM-Provider: openai  # Optional: override default provider
X-Vision-Provider: gpt4v  # Optional: for receipt processing

{
    "preferences": {
        "dietary_restrictions": ["vegetarian"],
        "budget": 400,
        "people": 2,
        "cuisine_preferences": ["Indian", "Mediterranean"]
    },
    "week_start": "2024-01-15"
}
```

**Implementation:**
```python
# api/meal_planning.py
from fastapi import APIRouter, Header
from app.core.container import DIContainer

router = APIRouter()

@router.post("/generate")
async def generate_meal_plan(
    request: MealPlanRequest,
    x_llm_provider: str = Header(None),
    x_vision_provider: str = Header(None)
):
    # Get DI container
    container = DIContainer()
    
    # Override providers if specified
    if x_llm_provider:
        container.override("llm", x_llm_provider)
    if x_vision_provider:
        container.override("vision", x_vision_provider)
    
    # Create service with current providers
    meal_service = container.get(MealPlanGenerator)
    
    # Business logic is provider-agnostic
    plan = await meal_service.generate_weekly_plan(
        request.user_id, request.preferences
    )
    
    return {
        "meal_plan": plan,
        "processed_by": {
            "llm": container.get_provider_name("llm"),
            "vision": container.get_provider_name("vision")
        }
    }
```

### Response (Provider-Independent)
```json
{
    "meal_plan": {
        "week_start": "2024-01-15",
        "meals": {
            "monday": {
                "breakfast": "Oatmeal with berries",
                "lunch": "Vegetarian curry",
                "dinner": "Pasta primavera"
            },
            "tuesday": {
                "breakfast": "Smoothie bowl",
                "lunch": "Quinoa salad",
                "dinner": "Lentil soup"
            }
        },
        "shopping_list": [
            {"item": "oats", "quantity": "1 kg", "store": "lidl", "discount": "15%"},
            {"item": "pasta", "quantity": "500g", "store": "lidl", "discount": "20%"}
        ],
        "estimated_cost": 385,
        "nutritional_summary": {
            "calories_per_day": 2100,
            "protein": "85g",
            "carbs": "250g"
        }
    },
    "processed_by": {
        "llm": "openai-gpt4",
        "vision": "gpt4v",
        "database": "postgresql"
    },
    "execution_time_ms": 2341
}
```

## Weekly Workflow (Provider-Agnostic)

### Sunday Evening Consultation
```python
# scheduler/meal_planning_scheduler.py
class MealPlanningScheduler:
    def __init__(self, container: DIContainer):
        self.container = container
        self.scheduler = AsyncIOScheduler()
    
    async def sunday_consultation(self):
        """Run consultation using configured providers"""
        # Get current providers from container
        meal_service = self.container.get(MealPlanGenerator)
        
        active_users = await self.get_active_users()
        
        for user in active_users:
            # Generate plan using current LLM provider
            plan = await meal_service.generate_weekly_plan(
                user.id, user.preferences
            )
            
            # Send notification
            await self.send_meal_plan_notification(user, plan)
```

## Provider Switching Examples

### Runtime Provider Changes
```python
# Switch to OpenAI for better recipe creativity
container.override("llm", "openai")

# Switch to Claude for better dietary analysis
container.override("llm", "anthropic")

# Switch to GPT-4V for better receipt processing
container.override("vision", "gpt4v")

# Switch to local model for privacy
container.override("llm", "local")
```

### A/B Testing Different Providers
```python
# Test meal plan quality across providers
async def test_provider_meal_quality():
    providers = ["qwen", "openai", "anthropic"]
    
    for provider in providers:
        container.override("llm", provider)
        service = container.get(MealPlanGenerator)
        
        plan = await service.generate_weekly_plan("test_user", preferences)
        
        # Evaluate plan quality
        score = await evaluate_meal_plan_quality(plan)
        print(f"{provider}: {score}")
```

## Integration Points

### External Services (Provider-Agnostic)
- **Lidl Website**: Web scraping for discounts (any web scraping tool)
- **Recipe Databases**: API integration (any HTTP client)
- **Nutrition APIs**: Nutritional data (any API provider)
- **Shopping Apps**: Integration hooks (any notification system)

### Internal Features
- **Inventory Management**: Real-time stock tracking
- **Expense Tracking**: Budget monitoring
- **Calendar Sync**: Meal timing optimization
- **Notification System**: User engagement

## Performance Considerations

### Provider-Specific Optimizations
```python
class ProviderOptimizer:
    def optimize_for_provider(self, provider_name: str, prompt: str):
        if provider_name == "qwen":
            # Optimize for Qwen's capabilities
            return f"<think>{prompt}</think>"
        elif provider_name == "openai":
            # Optimize for OpenAI's format
            return {"role": "system", "content": prompt}
        elif provider_name == "anthropic":
            # Optimize for Claude's preferences
            return f"Human: {prompt}\n\nAssistant:"
```

### Caching Strategy
```python
# Cache results by provider type
cache_key = f"meal_plan:{user_id}:{provider_name}:{week_start}"
```

This meal planning feature is now completely **provider-agnostic** and demonstrates how business logic can be fully separated from provider implementations while maintaining full functionality.