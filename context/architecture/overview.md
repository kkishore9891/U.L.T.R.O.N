# ULTRON System Architecture Overview

## System Definition

ULTRON (Unified Life-Task Routine Optimization Network) is a **fully modular, provider-agnostic** personal assistant built with **Test-Driven Development** and **100% containerization**. The system uses **abstract interfaces** for every external dependency, allowing runtime swapping of any component without code changes.

## Core Design Principles

### 1. Complete Abstraction
- **Interface-Driven**: Every dependency behind an interface (ILanguageModel, IVisionModel, ITool, etc.)
- **Provider Pattern**: Swap implementations without touching business logic
- **Runtime Configuration**: Change providers via environment variables or API
- **Contract Testing**: Every provider must satisfy interface contracts

### 2. Test-Driven Development
- **Tests First**: Write failing tests before any implementation
- **100% Coverage Goal**: Every line of business logic tested
- **Contract Tests**: Ensure provider compliance
- **CI/CD Enforcement**: Tests must pass before merge

### 3. Pure Containerization
- **Zero Host Dependencies**: Only Docker required on host
- **Container Isolation**: Each service in its own container
- **Development in Containers**: Even development happens in containers
- **Reproducible Environments**: Same containers in dev, test, and prod

### 4. Provider Agnosticism
- **LLM Providers**: Qwen, OpenAI, Anthropic, Local, Ollama - all swappable
- **Vision Providers**: DOT OCR, GPT-4V, Claude Vision, Tesseract - all swappable
- **Database Providers**: PostgreSQL, MySQL, MongoDB - all swappable
- **No Vendor Lock-in**: Switch providers without code changes

## High-Level Component Architecture

```mermaid
graph TB
    UI[Web UI] -->|HTTPS| RP[Reverse Proxy]
    RP --> API[API Layer]
    
    API --> BL[Business Logic Layer]
    
    BL --> AL[Abstraction Layer]
    
    subgraph AL_SUB["Abstraction Layer"]
        ILM[ILanguageModel]
        IVM[IVisionModel]
        ITL[ITool]
        IDB[IDatabase]
        IC[ICache]
    end
    
    AL --> AL_SUB
    
    subgraph PROV["Provider Layer"]
        LMP["LLM Providers<br/>Qwen/OpenAI/Anthropic"]
        VMP["Vision Providers<br/>DOT OCR/GPT-4V/Claude"]
        TP["Tool Providers<br/>SQL/Calendar/Inventory"]
        DBP["DB Providers<br/>PostgreSQL/MySQL"]
        CP["Cache Providers<br/>Redis/Memcached"]
    end
    
    ILM --> LMP
    IVM --> VMP
    ITL --> TP
    IDB --> DBP
    IC --> CP
    
    subgraph INFRA["Docker Containers"]
        DC1[LLM Container]
        DC2[Vision Container]
        DC3[Database Container]
        DC4[Cache Container]
    end
    
    LMP --> DC1
    VMP --> DC2
    DBP --> DC3
    CP --> DC4
    
    style AL_SUB fill:#FFD700,color:#000
    style PROV fill:#00B4D8,color:#000
```

## Component Details

### 1. User Interface Layer
- **Progressive Web App**: React/Vue.js with offline capability
- **Mobile Responsive**: Touch-optimized interface
- **Dark Theme**: Black (#000000) and blue (#00B4D8) accent
- **Real-time Updates**: WebSocket for notifications

### 2. API Gateway (FastAPI)
- **Authentication**: JWT tokens with Microsoft OAuth2
- **Rate Limiting**: Per-user request throttling
- **Request Validation**: Pydantic models
- **Async Processing**: Non-blocking I/O operations

### 3. LLM Processing Core
- **Model Servers**: Dual-model architecture
  - **Qwen3-4B**: Agent reasoning, tool calling, thinking mode
  - **DOT OCR 3B**: Document/receipt processing, vision tasks
- **Context Window**: 32K tokens (Qwen), optimized for images (DOT OCR)
- **Tool Integration**: Native tool calling and MCP support
- **GPU Allocation**: Dynamic switching between models

### 4. MCP Tool Framework
- **Execution Model**: Sandboxed Docker containers
- **Communication**: JSON-RPC over stdio
- **Security**: Network isolation per tool
- **Extensibility**: Custom tool development SDK

### 5. Data Persistence
- **Primary Database**: PostgreSQL 15+
- **File Storage**: Local filesystem with encryption
- **Backup Strategy**: Automated 3:30 AM daily
- **Schema Design**: Normalized with JSONB flexibility

### 6. Security Infrastructure
- **TLS Termination**: Caddy with auto-HTTPS
- **Authentication**: 2FA with device fingerprinting
- **Authorization**: Role-based access control
- **Audit Logging**: All actions tracked

## Data Flow Patterns

### User Query Processing
1. User sends request via UI
2. API validates and authenticates
3. LLM processes with context
4. MCP tools execute as needed
5. Results formatted and returned
6. UI updates in real-time

### Background Task Execution
1. Scheduler triggers task
2. LLM loads task context
3. Tools perform operations
4. Results stored in database
5. Notifications sent if needed

## API Endpoints

### Core Endpoints
```
POST   /api/chat                 - Process user messages
GET    /api/dashboard            - Dashboard data
GET    /api/notifications        - Pending notifications
WS     /ws/notifications         - Real-time updates
```

### Resource Management
```
CRUD   /api/inventory/*          - Inventory operations
CRUD   /api/recipes/*            - Recipe management
CRUD   /api/expenses/*           - Expense tracking
CRUD   /api/calendar/*           - Calendar events
POST   /api/upload/receipt       - Receipt processing
```

### Meal Planning
```
GET    /api/meal-plans/{week}    - Weekly meal plan
POST   /api/meal-plans/generate  - Create new plan
PUT    /api/meal-plans/executed  - Update actual meals
GET    /api/meal-plans/shopping  - Shopping list
```

### System Management
```
GET    /api/health               - System health check
GET    /api/metrics              - Performance metrics
POST   /api/backup               - Trigger backup
GET    /api/logs                 - System logs
```

## Integration Points

### External Services
- **lidl.se**: Grocery discounts via Playwright MCP
- **hebbarskitchen.com**: Recipe fetching
- **Microsoft Identity**: OAuth2 authentication
- **Laundry Booking**: Automated scheduling

### Internal Services
- **PostgreSQL**: Primary data store
- **vLLM/Transformers**: Model inference servers
- **Docker**: Container orchestration
- **Caddy**: Reverse proxy and TLS

## Performance Considerations

### Resource Allocation
- **GPU Memory**: 14GB for model, 2GB overhead
- **System RAM**: 16GB for LLM, 16GB for services
- **CPU Cores**: 4 dedicated for inference
- **Storage**: 50GB minimum, 200GB recommended

### Optimization Strategies
- **Model Quantization**: 4-bit precision
- **Batch Processing**: Group similar requests
- **Caching**: Redis for frequent queries
- **Connection Pooling**: Database efficiency

## Scalability Path

### Vertical Scaling
1. **Model Upgrade**: Qwen3-7B or larger variants
2. **RAM Expansion**: 64GB for multi-agent setups
3. **NVMe Storage**: Faster data access
4. **Fine-tuning**: Custom Qwen models for specific tasks

### Horizontal Scaling
1. **Read Replicas**: PostgreSQL replication
2. **Load Balancing**: Multiple API instances
3. **Distributed MCP**: Tool parallelization
4. **CDN Integration**: Static asset delivery

## Monitoring and Observability

### Key Metrics
- **LLM Performance**: Tokens/second, latency
- **API Response**: Request time, error rate
- **Database**: Query performance, connections
- **System**: CPU, memory, GPU utilization

### Logging Strategy
- **Application Logs**: Structured JSON format
- **Access Logs**: User activity tracking
- **Error Logs**: Exception details and stack traces
- **Audit Logs**: Security-relevant events

## Disaster Recovery

### Backup Strategy
- **Database**: Daily automated backups
- **Files**: Incremental file backups
- **Configuration**: Version controlled
- **Encryption Keys**: Secure offline storage

### Recovery Procedures
1. **System Failure**: Docker restart sequence
2. **Data Corruption**: Point-in-time recovery
3. **Security Breach**: Isolation and audit
4. **Hardware Failure**: Migration procedures