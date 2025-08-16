# ULTRON Development Plan

## Overview
ULTRON (Unified Life-Task Routine Optimization Network) is a privacy-focused, self-hosted personal assistant that manages daily tasks, meal planning, expense tracking, and calendar events using local LLM reasoning with MCP tools.

## System Architecture

### Core Components

#### 1. Local LLM Server
- **Models**: Dual-model architecture for optimal performance
  - **Text/Agent**: Qwen3-4B with 4-bit quantization
    - Advanced agent capabilities with thinking mode
    - Native tool calling and function execution
    - 32K context window (131K with YaRN scaling)
  - **Vision/OCR**: DOT OCR 3B (rednote-hilab/dots.ocr)
    - State-of-the-art OCR for receipts and documents
    - 3B parameters optimized for vision tasks
    - Handles images, PDFs, and scanned documents
- **Key Features**:
  - Thinking mode for complex reasoning (<think></think> tags)
  - Superior tool calling and agent capabilities
  - Multilingual support (100+ languages)
  - Document and receipt processing via DOT OCR
- **Deployment**: vLLM with reasoning support + Qwen-Agent framework
- **Performance**: ~80-120 tokens/second with vLLM on RTX 4070 Ti Super

#### 2. MCP Server Infrastructure
```
mcp-servers/
├── sql-mcp/            # Database operations
├── filesystem-mcp/     # File operations  
├── vision-mcp/        # Multimodal document processing
├── playwright-mcp/     # Restricted browser automation
│   └── config.json    # Whitelist: ["lidl.se", "laundry-booking.com"]
└── custom-mcp/        # Domain-specific tools
    ├── recipe-fetcher/ # Hebbar's Kitchen integration
    ├── calendar-local/ # Private calendar (no Google)
    └── secure-vault/  # Encrypted password storage
```
*Note: Will use Playwright MCP with strict domain whitelisting during implementation*

#### 3. Database Schema (PostgreSQL)
```sql
-- Core Tables
users (id, username, password_hash, role, preferences_json, created_at)
inventory (
  id, user_id, item_name, quantity, unit, expiry_date, 
  category, context_json, description, updated_at
)
-- context_json example: {"planned_recipes": ["paneer_burjee", "dosa"], "purchase_reason": "weekly_meal_plan"}
non_food_inventory (
  id, user_id, item_name, category, purchase_date,
  warranty_info, context_json, description, location
)
recipes (
  id, name, cuisine, ingredients_json, instructions_json, 
  nutrition_json, last_cooked, times_cooked, description,
  calories_per_serving, servings_per_recipe
)
meal_plans (
  id, user_id, week_start, 
  planned_meals_json,   -- What was planned
  executed_meals_json,  -- What was actually eaten
  status, notes
)
-- JSON format: {"monday": {"breakfast": "recipe_id", "lunch": "recipe_id", "dinner": "recipe_id"}}
expenses (
  id, user_id, amount, category, vendor, date, 
  receipt_path, items_json, description
)
calendar_events (
  id, user_id, title, date_start, time_start, date_end, 
  time_end, type, completed, skipped, skip_reason, 
  rescheduled_to, notes, reminder_minutes, description
)
documents (id, user_id, type, path, metadata_json, created_at)
conversations (
  id, user_id, session_id, messages_json, 
  embeddings, created_at, summary
)
-- Removed calorie_tracking table - calories tracked via recipes and meal_plans instead
secure_credentials (
  id, user_id, service_name, encrypted_data, 
  salt, created_at, last_used
)

-- Linking Tables
user_recipes (user_id, recipe_id, rating, last_made, notes)
recipe_ingredients (recipe_id, ingredient_id, quantity, unit)
```

#### 4. API Layer (Python/FastAPI)
- **Framework**: FastAPI for all backend services
- **Authentication**: Microsoft OAuth2 with 2FA + JWT tokens
- **Architecture**: LLM accesses database directly via SQL MCP (no API needed)
- **User Endpoints** (for UI/mobile app only):
  - `GET/POST /api/chat` - User chat interface with LLM
  - `GET /api/dashboard` - User dashboard data
  - `CRUD /api/inventory/*` - View/edit inventory
  - `CRUD /api/recipes/*` - Browse/manage recipes
  - `CRUD /api/expenses/*` - View/edit expenses
  - `CRUD /api/calendar/*` - Calendar operations
  - `POST /api/upload/receipt` - Receipt upload endpoint
  - `GET /api/meal-plans/*` - View/edit planned vs executed meals
  - `POST /api/meal-plans/update-executed` - Log what was actually eaten
  - `GET /api/notifications` - Scheduled reminders
- **WebSocket**: `/ws/notifications` - Real-time updates

#### 5. Security Architecture
- **Network**: Caddy reverse proxy with automatic HTTPS
- **Authentication**: 
  - Microsoft OAuth2 integration with 2FA
  - Device fingerprinting for authorized devices
  - Session management with secure cookies
- **Password Vault**: 
  - AES-256-GCM encryption for credentials
  - User-specific encryption keys derived from master password
  - Zero-knowledge architecture (admin cannot decrypt)
- **Access Control**: 
  - Role-based permissions (user, admin)
  - Row-level security in PostgreSQL
  - API rate limiting per user
- **Data Protection**:
  - Encrypted at rest using PostgreSQL TDE
  - Isolated schemas per user
  - Automated encrypted backups at 3:30 AM daily
- **MCP Security**: 
  - Sandboxed Docker containers per MCP
  - Network isolation between MCPs
  - Whitelist-only site access for browser MCP

#### 6. Deployment Structure
```yaml
docker-compose.yml:
  services:
    qwen-server:     # Qwen with GPU support
      deploy:
        resources:
          reservations:
            devices:
              - driver: nvidia
                count: 1
                capabilities: [gpu]
    api-server:      # FastAPI application
      volumes:
        - ./app:/app
        - receipts:/data/receipts
        - documents:/data/documents
    database:        # PostgreSQL with persistent volume
      volumes:
        - pgdata:/var/lib/postgresql/data
    mcp-runtime:     # MCP orchestrator
      volumes:
        - ./mcp-servers:/mcp
    web-ui:          # Progressive Web App
    reverse-proxy:   # Caddy with auto-HTTPS
      ports:
        - "443:443"
        - "80:80"
```

## Color Scheme
- **Primary**: #000000 (Black)
- **Secondary**: #FFFFFF (White) 
- **Accent**: #00B4D8 (Electric Blue)
- **UI Elements**: Dark theme with blue highlights

## Documentation Structure

### CLAUDE.md
```
# CLAUDE.md - Agent Context

## Quick Reference
- Database connection: postgresql://localhost:5432/ultron
- Key MCP servers: sql-mcp, playwright-mcp, custom-mcp
- Model: Qwen3-4B with agent capabilities and thinking mode
- Testing commands: `npm test`, `pytest`

## Architecture Overview
[Link to context/architecture.md]

## Common Tasks
*This section is for the ULTRON agent's reference - workflows it executes frequently*
- Weekly meal planning (Sunday consultation → Monday shopping)
- Receipt processing and expense categorization
- Calendar event creation with reminders
- Inventory management and expiry tracking
- Scheduled user check-ins and notifications

## Development Workflow
*This section is for you (Claude) as the developer*
- Use hierarchical context/ directory for documentation
- Frequently accessed info at root, detailed specs in subdirectories
- Update context/ after each implementation milestone
- Follow test-driven development practices

## Debug Information
- Log locations
- Common errors and fixes
```

### README.md
```
# ULTRON - Personal Assistant

## Installation
1. Prerequisites
   - Hardware: NVIDIA GPU (RTX 4070 Ti Super), 32GB+ RAM
   - Software: Docker, NVIDIA drivers, Python 3.11+
   - Current dev machine: RTX 4070 Ti Super, AMD Ryzen 9, 32GB RAM
2. Docker setup with GPU support
3. Configuration (env vars, domain setup)
4. First run and user creation

## Features
- Meal planning with grocery optimization
- Expense tracking
- Calendar management
- Privacy-focused design

## Usage Guide
[Link to detailed guides]
```

### Context Directory Structure
```
context/
├── index.md                    # Root navigation
├── architecture/
│   ├── overview.md            # High-level design
│   ├── database-schema.md     # Detailed schema
│   ├── mcp-tools.md          # Tool documentation
│   └── security.md           # Security model
├── features/
│   ├── meal-planning.md      # Meal planning logic
│   ├── expense-tracking.md   # Expense management
│   └── calendar-sync.md      # Calendar integration
├── implementation/
│   ├── phase1-mvp.md         # Initial implementation
│   ├── phase2-enhanced.md    # Enhanced features
│   └── completed/            # Archived milestones
└── operations/
    ├── deployment.md         # Deployment guide
    ├── backup-restore.md     # Data management
    └── troubleshooting.md    # Common issues
```

## Implementation Phases (Workflow-Ordered)

### Phase 1: Core Infrastructure (Week 1-2)
- [ ] PostgreSQL setup with full schema
- [ ] Qwen3-4B setup with vLLM + Qwen-Agent framework
- [ ] Configure Qwen-Agent with MCP tool integration
- [ ] Basic MCP framework (SQL, filesystem)
- [ ] FastAPI skeleton with auth
- [ ] Test framework setup (pytest, coverage)

### Phase 2: Calendar & Automation (Week 3-4)
- [ ] Private calendar implementation
- [ ] Event creation and management API
- [ ] Event scheduling with conflict detection
- [ ] Recurring events support
- [ ] Reminder system with notifications
- [ ] Calendar view UI components
- [ ] Natural language event parsing
- [ ] Integration with task scheduling

### Phase 3: Grocery Planning Core (Week 5-6)
- [ ] Custom Lidl MCP for discount scraping
- [ ] Recipe database with initial meals
- [ ] Inventory management system
- [ ] Weekly planning workflow:
  - Sunday: Consultation notifications
  - Ingredient preference filtering
  - Recipe matching algorithm
  - Monday shopping list generation

### Phase 4: Recipe & Meal Management (Week 7-8)
- [ ] Hebbar's Kitchen scraper MCP
- [ ] Recipe suggestion engine
- [ ] User recipe link submission
- [ ] Planned vs executed meal tracking:
  - Planned meals from weekly consultation
  - Update executed_meals_json when user reports changes
  - Calculate calories from recipe data × servings
- [ ] Nutrition analysis from recipe ingredients

### Phase 5: Expense & Document Processing (Week 9-10)
- [ ] DOT OCR 3B integration for receipts
- [ ] PDF-to-image processing
- [ ] Expense categorization logic  
- [ ] Mobile receipt upload flow
- [ ] Non-food inventory tracking
- [ ] Automated expense reports

### Phase 6: Intelligence & UI (Week 11-12)
- [ ] Conversation history with RAG
- [ ] Dynamic feature system (garden example)
- [ ] Progressive Web App UI
- [ ] Android app planning
- [ ] Microsoft OAuth2 + 2FA

## Technical Decisions

### LLM Selection
**Confirmed**: Qwen3-4B
- Qwen-Agent framework with MCP tool support
- 4-bit quantization for efficient GPU usage (~14GB)
- 32K native context (131K with YaRN if needed)
- Future path: Scale to Qwen3-7B or fine-tuned variants

### Database Choice
**Confirmed**: PostgreSQL
- JSON/JSONB for flexible data
- Row-level security for multi-tenant
- Full-text search for conversations
- Robust backup and replication

### MCP Framework
**Recommended**: Official MCP SDK
- Custom servers for domain-specific tasks
- Sandboxed execution for security

### Frontend Approach
**Recommended**: Progressive Web App
- Works on mobile and desktop
- Offline capabilities
- Push notifications

## Security Considerations

1. **Data Isolation**: Each user's data in separate schemas
2. **Encryption**: AES-256 for sensitive data
3. **Access Control**: JWT with short expiry
4. **Tool Restrictions**: Whitelist-based MCP access
5. **Audit Logging**: All actions logged
6. **Backup**: Automated encrypted backups

## Test-Driven Development Strategy
- **Unit Tests**: 90% coverage target
- **Integration Tests**: API endpoint testing
- **E2E Tests**: Critical user workflows
- **Framework**: pytest + FastAPI TestClient
- **CI/CD**: GitHub Actions with test gates

## Future Enhancements (Post-MVP)

### v2.0 - IoT & Sensors
- Smart home integration
- 3D printer monitoring  
- Electricity consumption tracking
- Environmental sensors

### v2.1 - Voice Interface
- Voice input/output support
- Wake word detection
- Natural conversation flow

### v2.2 - Family Features  
- Multi-user households
- Shared expenses/calendars
- Privacy levels per data type

### v2.3 - Advanced Integrations
- Fitbit/wearable sync
- Bash/Python execution sandbox
- Custom user-defined MCPs

## Hardware Upgrade Path
- **Current**: RTX 4070 Ti Super (16GB VRAM)
- **Optimal Usage**: 14GB for model, 2GB headroom
- **Future Models**: 
  - Qwen3-7B or larger variants
  - Fine-tuned Qwen models
  - Multi-agent configurations

## Extensibility Principles
1. **Plugin Architecture**: All features as plugins
2. **Event-Driven**: Pub/sub for loose coupling  
3. **API-First**: Everything accessible via API
4. **Schema Evolution**: Migrations for changes
5. **Feature Flags**: Gradual rollout support

## Domain & Hosting
- **Options**: 
  - ultron.local (mDNS for LAN)
  - DuckDNS for free subdomain
  - Cloudflare Tunnel for secure access
- **Budget**: <100 SEK/year

## Next Steps

1. Review and approve this plan
2. Create documentation structure
3. Set up development environment
4. Begin Phase 1 implementation

## Open Questions

All questions have been addressed in the plan above.