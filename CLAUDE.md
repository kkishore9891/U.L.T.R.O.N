# CLAUDE.md - ULTRON Agent & Developer Context

## Quick Reference

### System Overview
- **Name**: ULTRON (Unified Life-Task Routine Optimization Network)
- **Architecture**: Modular, provider-agnostic, test-driven, containerized
- **Key Principle**: ANY provider can be swapped at runtime without code changes
- **Default Providers**: Qwen3-4B (LLM), DOT OCR 3B (Vision), PostgreSQL (DB)
- **Alternative Providers**: OpenAI, Anthropic, Claude, Local models, MySQL, etc.
- **Development**: Test-Driven with 100% containerization

## Documentation Navigation for Claude (Developer)

### How to Navigate This Documentation
The documentation is organized hierarchically in the `context/` directory. As Claude developing ULTRON:

1. **Check CLAUDE.md first** - Quick reference for common development tasks
2. **Feature implementation** - Use `context/features/` for detailed feature specs
3. **System design** - Use `context/architecture/` for technical architecture
4. **Track progress** - Check `context/implementation/` for development phases

### Understanding the Architecture
- **Provider Layer**: Swappable implementations (Qwen, OpenAI, etc.)
- **Abstraction Layer**: Interfaces (ILanguageModel, IVisionModel, ITool)
- **Business Logic**: Provider-agnostic, fully tested
- **Container Layer**: Everything runs in Docker containers

### When Developing Features (TDD Workflow)
1. **Write tests first** - Always start with failing tests
2. **Check contracts** - Ensure provider compliance
3. **Use abstractions** - Never depend on specific providers

```bash
# 1. Write failing test
docker compose -f docker-compose.test.yml run test-runner \
  pytest tests/unit/test_new_feature.py --watch

# 2. Implement until tests pass
# 3. Check all providers work
docker compose -f docker-compose.test.yml run test-runner \
  pytest tests/contracts/

# 4. Check documentation
cat context/features/meal-planning.md  # Provider-agnostic examples
cat context/architecture/modular-design.md  # Architecture patterns
```

### Key Provider Interfaces
- `ILanguageModel`: ANY LLM (Qwen, OpenAI, Claude, Local)
- `IVisionModel`: ANY vision model (DOT OCR, GPT-4V, Claude Vision)
- `ITool`: Abstract tool interface for MCP tools
- `IDatabase`: ANY database (PostgreSQL, MySQL, MongoDB)
- `ICache`: ANY cache (Redis, Memcached)

### Provider Switching
```bash
# Switch LLM provider via environment
export LLM_PROVIDER=openai
docker compose restart api

# Switch via API call
curl -X POST /api/admin/providers -d '{"llm": "anthropic"}'

# Test with different provider
X-LLM-Provider: claude
```

### Testing Commands (TDD Approach)
```bash
# Run all tests in containers
docker compose -f docker-compose.test.yml run test-runner pytest

# Contract tests (critical for provider compliance)
docker compose -f docker-compose.test.yml run test-runner \
  pytest tests/contracts/

# Unit tests with coverage
docker compose -f docker-compose.test.yml run test-runner \
  pytest tests/unit --cov=app --cov-report=xml

# Integration tests
docker compose -f docker-compose.test.yml run test-runner \
  pytest tests/integration/

# Watch mode for TDD
docker compose -f docker-compose.test.yml run test-runner \
  pytest-watch
```

### Development Commands (Container-First)
```bash
# Start with specific providers
export LLM_PROVIDER=qwen
export VISION_PROVIDER=dotocr
docker compose --profile qwen --profile dotocr up -d

# Or use cloud providers (no GPU needed)
export LLM_PROVIDER=openai
export VISION_PROVIDER=gpt4v
docker compose --profile openai up -d

# View logs
docker compose logs -f

# Test environment
docker compose -f docker-compose.test.yml up -d

# Health checks
curl http://localhost:8000/health
curl http://localhost:8000/health/providers
```

## Architecture Overview

### Component Communication Flow
```
User → Web UI → API → LLM Server → MCP Tools → Database/External Services
                ↓
          Notifications ← Background Tasks
```

### Critical Paths
1. **Calendar Sync**: Event creation → Conflict check → Reminder scheduling
2. **Meal Planning**: Sunday consultation → Recipe matching → Shopping list → Monday shopping
3. **Expense Tracking**: Receipt upload → OCR → Categorization → Inventory update

## Common Implementation Tasks

### Calendar Event Creation (Using Qwen-Agent)
```python
from qwen_agent import Agent
from qwen_agent.tools import BaseTool

# Calendar tool implementation
class CalendarTool(BaseTool):
    def call(self, params):
        # Parse request and check conflicts
        # Create event in database
        return {"event_created": True}

# Use with Qwen-Agent
agent = Agent(llm="Qwen3-4B", tools=[CalendarTool()])
response = agent.run("Create meeting tomorrow at 3pm")
```

### Weekly Meal Planning (Sunday 18:00)
1. Fetch current Lidl discounts using `playwright-mcp`
2. Query user preferences from database
3. Check inventory for expiring items
4. Generate recipe recommendations
5. Create shopping list optimized for discounts
6. Schedule Monday shopping reminder

### Receipt Processing
1. Receive image path from API
2. Use DOT OCR 3B to extract text
3. Parse Swedish receipt format
4. Categorize expenses
5. Update inventory if groceries
6. Store in expenses table

### Inventory Management
1. Track expiry dates
2. Send notifications 3 days before expiry
3. Suggest recipes using expiring items
4. Update quantities after shopping

## Development Workflow (For Claude as Developer)

### Adding New Features
1. Update relevant documentation in `context/`
2. Write tests first (TDD approach)
3. Implement feature
4. Update CLAUDE.md if new agent capabilities added
5. Run full test suite
6. Update migration files if database changes

### Hierarchical Documentation
- **Frequently accessed**: Keep in CLAUDE.md
- **Feature details**: `context/features/`
- **Architecture**: `context/architecture/`
- **Implementation**: `context/implementation/`

### Database Migrations
```python
# Create new migration
# migrations/XXX_feature_name.sql
BEGIN;
-- Your schema changes here
COMMIT;

# Run migrations
python -m app.database.migrations
```

### MCP Tool Development
```python
# Create new tool in mcp/servers/
class CustomMCPServer(MCPBaseServer):
    async def initialize(self):
        self.register_tool("tool_name", self.handler, "Description")
    
    async def handler(self, param1: str, param2: int) -> dict:
        # Implementation
        return {"result": "success"}
```

## Debug Information

### Log Locations
- API logs: `/logs/api.log`
- MCP logs: `/logs/mcp/`
- Qwen logs: `docker compose logs qwen`
- DOT OCR logs: Check within qwen container
- PostgreSQL logs: `/var/log/postgresql/`

### Common Errors and Fixes

#### GPU Memory Error
```bash
# Error: CUDA out of memory
# Fix: Adjust memory allocation
# For RTX 4070 Ti Super (16GB VRAM)
export CUDA_VISIBLE_DEVICES=0
export VLLM_GPU_MEMORY_UTILIZATION=0.9  # Use 90% of VRAM (~14.4GB)
```

#### Database Connection Failed
```bash
# Check PostgreSQL status
sudo systemctl status postgresql
# Check connection string in .env
# Verify user permissions
```

#### MCP Tool Timeout
```python
# Increase timeout in tool call
result = await mcp_execute("tool", "method", params, timeout=60)
```

#### OCR Poor Quality
```python
# Enhance image before OCR
image = enhance_contrast(image)
image = deskew(image)
```

## Performance Optimization

### LLM Performance
- Current: ~50-100 tokens/second on RTX 4070 Ti Super
- Context limit: 32,768 tokens (extendable to 131K with YaRN)
- GPU memory usage: ~14GB (with 4-bit quantization)

### Database Queries
- Use indexes on frequently queried columns
- Batch operations when possible
- Connection pooling configured

### Memory Management
- Docker memory limits set
- Automatic cleanup of old logs
- Image compression for receipts

## Security Reminders

### Never Store in Code
- Passwords
- API keys
- OAuth secrets
- Encryption keys

### Always Validate
- User inputs
- File paths
- SQL queries
- External URLs

### Encryption Required For
- User passwords (bcrypt)
- Stored credentials (AES-256-GCM)
- Backup files
- Sensitive documents

## Agent Behavior Guidelines

### Response Style
- Be concise and helpful
- Prioritize user privacy
- Explain actions being taken
- Ask for clarification when needed

### Tool Usage
- Always check current data before making changes
- Validate operations before execution
- Handle errors gracefully
- Log important actions
- Minimize output by focusing on final results (avoid excessive tags/metadata)

### Privacy First
- Never send data to external services (except whitelisted)
- Process everything locally
- Encrypt sensitive information
- Respect user preferences

## Feature Flags

```python
FEATURES = {
    "meal_planning": True,
    "expense_tracking": True,
    "calendar_sync": True,
    "inventory_management": True,
    "recipe_import": True,
    "voice_interface": False,  # Future
    "iot_integration": False,  # Future
    "family_sharing": False,   # Future
}
```

## Scheduled Tasks

| Task | Schedule | MCP Tool | Priority |
|------|----------|----------|----------|
| Calendar reminders | As scheduled | sql-mcp | High |
| Backup | Daily 03:30 | filesystem-mcp | High |
| Expiry check | Daily 09:00 | sql-mcp | Medium |
| Meal consultation | Sunday 18:00 | sql-mcp, playwright-mcp | High |
| Shopping reminder | Monday 07:00 | sql-mcp | High |
| Laundry check | Tuesday 20:00 | playwright-mcp | Low |

## API Endpoints Reference

### Most Used by Agent
- `POST /api/chat` - Process user messages
- `POST /api/calendar/events` - Create calendar event
- `GET /api/calendar/conflicts` - Check for conflicts
- `GET /api/inventory/expiring` - Check expiring items
- `POST /api/recipes/import` - Import from URL
- `GET /api/meal-plans/current` - Get active meal plan
- `POST /api/expenses/receipt` - Process receipt

### Internal Operations
- `GET /api/mcp/status` - Check MCP health
- `POST /api/notifications/send` - Send user notification
- `GET /api/tasks/pending` - Get scheduled tasks

## Environment Variables

### Required for Development
```bash
DATABASE_URL=postgresql://ultron_user:password@localhost:5432/ultron
QWEN_MODEL_PATH=Qwen/Qwen3-4B
SECRET_KEY=development-secret-key
MICROSOFT_CLIENT_ID=your-dev-client-id
MICROSOFT_CLIENT_SECRET=your-dev-secret
```

### MCP Configuration
```bash
MCP_SQL_ENABLED=true
MCP_FILESYSTEM_ENABLED=true
MCP_OCR_ENABLED=true
MCP_PLAYWRIGHT_ENABLED=true
MCP_PLAYWRIGHT_WHITELIST=lidl.se,hebbarskitchen.com,laundry-booking.com
```

## Testing Scenarios

### Calendar Event Test
```python
# Create and verify event
event_id = await create_calendar_event(
    "Meeting tomorrow at 3pm",
    user_id
)
assert event_created
assert time_parsed_correctly
assert no_conflicts
assert reminder_scheduled
```

### Meal Planning Test
```python
# Sunday consultation flow
await trigger_meal_consultation(user_id)
assert notification_sent
assert discounts_fetched
assert recipes_suggested
assert shopping_list_created
```

### Receipt Processing Test
```python
# Upload and process receipt with DOT OCR
receipt_id = await upload_receipt("test_receipt.jpg")
await process_receipt_with_ocr(receipt_id)
assert expenses_created
assert inventory_updated
assert totals_match
```

## Monitoring Metrics

### Key Performance Indicators
- LLM response time: < 5 seconds
- Receipt OCR accuracy: > 95%
- Meal plan adherence: Track weekly
- System uptime: > 99.9%

### Health Checks
- Database connection
- LLM availability
- MCP tool status
- Disk space
- Memory usage

## Useful SQL Queries

### Check User Activity
```sql
SELECT u.username, COUNT(c.id) as conversations,
       MAX(c.created_at) as last_active
FROM users u
LEFT JOIN conversations c ON u.id = c.user_id
GROUP BY u.id
ORDER BY last_active DESC;
```

### Weekly Meal Plan Status
```sql
SELECT week_start, status,
       planned_meals_json->>'monday' as monday_plan,
       executed_meals_json->>'monday' as monday_actual
FROM meal_plans
WHERE user_id = $1 AND week_start = date_trunc('week', CURRENT_DATE);
```

### Expiring Items Alert
```sql
SELECT item_name, quantity, unit, expiry_date,
       EXTRACT(day FROM expiry_date - CURRENT_DATE) as days_left
FROM inventory
WHERE user_id = $1 
  AND expiry_date <= CURRENT_DATE + INTERVAL '3 days'
  AND quantity > 0
ORDER BY expiry_date;
```

## Development Tips

### For Fast Iteration
1. Use `docker compose up api` for API-only development
2. Mount code volumes for hot reload
3. Use `python -m qwen.test` for quick LLM tests
4. Keep separate test database

### For Debugging
1. Enable SQL query logging
2. Use structured logging with context
3. Add timing metrics to slow operations
4. Use memory profiler for leaks

### For Testing
1. Use fixtures for common test data
2. Mock external services (OCR, web scraping)
3. Test edge cases (empty inventory, no recipes)
4. Verify error handling paths

## Future Considerations

### When Adding Voice Interface
- Update MCP tools for audio processing
- Add wake word detection
- Handle concurrent requests
- Consider privacy implications

### When Adding IoT
- New MCP server for device control
- Security isolation critical
- Event-driven architecture
- Local-only communication

### When Scaling to Family
- Row-level security in database
- Separate schemas per family
- Shared recipe collections
- Permission management

---

**Last Updated**: Document is dynamically updated with each implementation phase.
**Primary Maintainer**: Claude (AI Developer) & ULTRON (AI Agent)