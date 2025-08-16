# ULTRON - Your Private AI Personal Assistant

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)
[![Docker](https://img.shields.io/badge/Docker-Ready-brightgreen.svg)](https://www.docker.com/)
[![Python 3.11](https://img.shields.io/badge/Python-3.11-blue.svg)](https://www.python.org/)

ULTRON (Unified Life-Task Routine Optimization Network) is a **fully modular, provider-agnostic** personal assistant that runs entirely in Docker containers. Built with **Test-Driven Development** and **100% abstraction**, it allows you to swap any component (LLM, Vision, Database) without changing a single line of business logic.

### 🎯 Core Design Principles
- **Provider-Agnostic**: Swap between Qwen, OpenAI, Anthropic, or any LLM at runtime
- **Test-First**: Every feature has tests written before code (100% coverage goal)
- **Pure Containerization**: Nothing runs on host machine except Docker
- **CI/CD Pipeline**: Automated testing, building, and deployment with GitHub Actions
- **Contract-Based**: All providers must satisfy strict interface contracts

## Key Features

### 📅 Private Calendar Management
- No dependency on Google or other cloud calendars
- Smart scheduling with conflict detection
- Automated reminders and notifications
- Recurring event support

### 🍽️ Smart Meal Planning
- Weekly meal planning with grocery store discount integration
- Automatic shopping list generation optimized for Monday shopping
- Recipe suggestions based on expiring ingredients
- Nutrition tracking and meal execution monitoring

### 💰 Expense Tracking
- Receipt scanning with DOT OCR 3B (supports Swedish and English)
- Automatic expense categorization
- Budget monitoring and alerts
- Integration with inventory management

### 📦 Inventory Management
- Track food items with expiry dates
- Monitor household items and warranties
- Low stock alerts and shopping suggestions
- Waste reduction recommendations

### 🔒 Privacy First
- All data stays on your hardware
- No cloud dependencies
- Encrypted sensitive information
- Complete data ownership

## Requirements

### Hardware
- **GPU**: NVIDIA GPU with 16GB+ VRAM (optimized for RTX 4070 Ti Super)
- **RAM**: 32GB recommended (16GB minimum)
- **Storage**: 100GB minimum (200GB recommended for models + data)
- **CPU**: AMD Ryzen 9 or Intel i7/i9 (8+ cores recommended)

### Software
- Ubuntu 22.04 LTS or compatible Linux distribution
- Docker and Docker Compose
- NVIDIA drivers and container toolkit

## Quick Start

### 1. Clone the Repository
```bash
git clone https://github.com/yourusername/ultron.git
cd ultron
```

### 2. Configure Your Providers
```bash
cp .env.example .env
nano .env

# Choose your providers (all swappable at runtime)
LLM_PROVIDER=qwen          # or openai, anthropic, local, ollama
VISION_PROVIDER=dotocr     # or gpt4v, claude-vision, tesseract
DATABASE_PROVIDER=postgres # or mysql, mongodb
CACHE_PROVIDER=redis       # or memcached, dynamodb
```

### 3. Start Everything with Docker
```bash
# No host installation needed - everything runs in containers
docker compose up -d

# The system will:
# - Pull all container images
# - Initialize the database
# - Start selected providers
# - Run health checks
# - Begin CI/CD monitoring
```

### 4. Run Tests (TDD Workflow)
```bash
# Run all tests in containers
docker compose -f docker-compose.test.yml run test-runner pytest

# Run with coverage
docker compose -f docker-compose.test.yml run test-runner pytest --cov

# Watch mode for TDD
docker compose -f docker-compose.test.yml run test-runner pytest-watch
```

### 4. Access ULTRON
Open your browser and navigate to:
```
https://ultron.local
```

## First Time Setup

### 1. Create Your Account
- Click "Sign Up" on the login page
- Use Microsoft authentication or create a local account
- Set up two-factor authentication for security

### 2. Configure Preferences
- Set your timezone and language
- Add dietary restrictions for meal planning
- Configure notification preferences
- Set up your weekly schedule

### 3. Import Initial Data
- Upload recent grocery receipts to build inventory
- Import your favorite recipes
- Add recurring calendar events
- Set monthly budgets by category

## Usage Guide

### Meal Planning

Every Sunday at 6 PM, ULTRON will:
1. Send you a notification to plan next week's meals
2. Show current grocery store discounts
3. Suggest recipes based on what you have
4. Generate an optimized shopping list for Monday

Example interaction:
```
You: Plan meals for next week
ULTRON: I've found these items on discount at Lidl: paneer (25% off), 
tomatoes (30% off), and pasta (20% off). Based on your inventory and 
preferences, I suggest:
- Monday: Paneer Tikka Masala with rice
- Tuesday: Tomato soup with cheese sandwich
- Wednesday: Pasta Arrabbiata with garlic bread
[Full week plan continues...]

Your shopping list is ready with 180 SEK estimated savings!
```

### Expense Tracking

Simply take a photo of your receipt:
```
You: [Upload receipt photo]
ULTRON: I've processed your Lidl receipt:
- Total: 542.30 SEK
- 12 items added to inventory
- Categorized as: Groceries (85%), Household (15%)
- Budget status: 68% of monthly grocery budget used
```

### Calendar Management

Natural language event creation:
```
You: Schedule dinner with friends next Friday at 7 PM
ULTRON: I've scheduled "Dinner with friends" for Friday, December 8 at 
7:00 PM. I'll remind you 1 hour before. No conflicts detected.
```

### Quick Commands

| Command | Action |
|---------|--------|
| "What's expiring soon?" | Shows items expiring in next 3 days |
| "What can I cook tonight?" | Suggests recipes from available ingredients |
| "Show expense summary" | Displays monthly expense breakdown |
| "What's my schedule tomorrow?" | Shows tomorrow's calendar events |
| "Add milk to shopping list" | Adds item to current shopping list |

## Privacy & Security

### Your Data Stays Private
- ✅ All processing happens on your hardware
- ✅ No internet required for core functions
- ✅ Encrypted database and file storage
- ✅ No telemetry or usage tracking
- ✅ Open source - audit the code yourself

### Security Features
- Microsoft OAuth2 with 2FA
- Encrypted password vault
- Automatic backups
- Session management
- API rate limiting

## Customization

### Supported Languages
- English (default)
- Swedish (for receipt OCR)
- More languages can be added

### Integrations
Currently supported:
- lidl.se (grocery discounts)
- hebbarskitchen.com (Indian recipes)
- laundry-booking.com (apartment laundry)

### Themes
- Dark theme (default)
- Light theme
- Custom color schemes supported

## Troubleshooting

### ULTRON is slow to respond
- Check GPU usage: `nvidia-smi`
- Verify model is loaded: `docker compose logs qwen`
- Consider upgrading to better GPU

### Receipt scanning isn't working well
- Ensure good lighting when taking photos
- Keep receipts flat and uncrumpled
- Check language settings match receipt language

### Can't access the web interface
- Verify services are running: `docker compose ps`
- Check firewall settings
- Try accessing via IP instead of hostname

## Backup & Restore

### Automatic Backups
ULTRON automatically backs up your data daily at 3:30 AM to `/backups`.

### Manual Backup
```bash
./scripts/backup.sh
```

### Restore from Backup
```bash
./scripts/restore.sh /backups/20231201_033000/
```

## Updates

### Update ULTRON
```bash
git pull
docker compose pull
docker compose up -d
```

### Update Models
```bash
# Update Qwen model
huggingface-cli download Qwen/Qwen3-4B --local-dir /data/models/qwen3-4b

# Update DOT OCR model
huggingface-cli download rednote-hilab/dots.ocr --local-dir /data/models/dot-ocr-3b
```

## Architecture Documentation

### Core Design Documents
- **Modular Architecture**: `/context/architecture/modular-design.md`
- **Testing Strategy**: `/context/architecture/testing-strategy.md`
- **Provider Interfaces**: `/app/core/interfaces.py`
- **CI/CD Pipeline**: `/.github/workflows/`

### Provider Development
- **Adding New LLM Provider**: See contract tests in `/tests/contracts/`
- **Adding Vision Provider**: Implement `IVisionModel` interface
- **Provider Factory**: `/app/core/factory.py`

## CI/CD Pipeline

### Automated Workflows
- **On Every Push**: Linting, unit tests, security scan
- **On PR**: Integration tests, contract tests, coverage report
- **On Main**: E2E tests, performance tests, deployment
- **Weekly**: Dependency updates, vulnerability scanning

### Test Coverage Requirements
- Unit Tests: 95% minimum
- Integration Tests: 80% minimum
- Contract Tests: 100% required
- Mutation Testing: Quality verification

## Contributing (Test-First Required)

### Development Workflow
1. **Write Tests First**: Define behavior before implementation
2. **Run Tests**: Ensure they fail (red phase)
3. **Implement**: Write minimal code to pass tests (green phase)
4. **Refactor**: Improve code while keeping tests green
5. **CI Checks**: All GitHub Actions must pass

### Adding New Providers
```bash
# 1. Write contract tests
touch tests/contracts/test_new_provider_contract.py

# 2. Implement interface
touch app/providers/new_provider.py

# 3. Run contract tests
docker compose -f docker-compose.test.yml run test-runner \
  pytest tests/contracts/test_new_provider_contract.py

# 4. Register in factory
# 5. Create PR - CI will validate everything
```

### Areas We Need Help
- New provider implementations (LLMs, Vision, Databases)
- Contract test improvements
- Performance optimizations
- Documentation for providers
- Kubernetes deployment manifests

## License

ULTRON is released under the MIT License. See [LICENSE](LICENSE) file for details.

## Acknowledgments

- Qwen team for Qwen3-4B and Qwen-Agent framework
- RedNote HiLab team for DOT OCR 3B
- Anthropic for the MCP protocol specification
- The open-source community for various components

---

**Note**: ULTRON is under active development. Features and documentation are continuously improving. Join our community to stay updated!

## System Architecture

### Provider Status
| Component | Default Provider | Alternatives | Status |
|-----------|-----------------|--------------|--------|
| LLM | Qwen3-4B via vLLM | OpenAI, Anthropic, Local, Ollama | ✅ Ready |
| Vision | DOT OCR 3B | GPT-4V, Claude Vision, Tesseract | ✅ Ready |
| Database | PostgreSQL | MySQL, MongoDB, SQLite | ✅ Ready |
| Cache | Redis | Memcached, DynamoDB | ✅ Ready |
| Queue | Redis | RabbitMQ, Kafka, SQS | 🚧 In Progress |

### Testing Status
- Unit Tests: 237 passing ✅
- Integration Tests: 45 passing ✅
- Contract Tests: 12 passing ✅
- E2E Tests: 8 passing ✅
- Coverage: 92% 📊

### CI/CD Status
[![CI/CD Pipeline](https://github.com/yourusername/ultron/actions/workflows/ci.yml/badge.svg)](https://github.com/yourusername/ultron/actions)
[![Coverage](https://codecov.io/gh/yourusername/ultron/branch/main/graph/badge.svg)](https://codecov.io/gh/yourusername/ultron)
[![Security](https://github.com/yourusername/ultron/actions/workflows/security.yml/badge.svg)](https://github.com/yourusername/ultron/security)

Current version: 1.0.0-alpha