# ULTRON Deployment Guide (Container-First)

## Overview

This guide covers deployment of the **modular, provider-agnostic** ULTRON system using **pure containerization**. Everything runs in Docker containers with **no host dependencies** except Docker itself.

## Prerequisites

### Host Requirements (Minimal)
- **Docker**: 24.0+ with Compose plugin
- **Hardware**: Any Linux system (cloud or local)
- **Network**: Internet for container pulls only
- **Storage**: 50GB minimum for containers and data

### For GPU Providers (Optional)
- **NVIDIA GPU**: 16GB+ VRAM for local LLM providers
- **NVIDIA Container Toolkit**: For GPU access in containers
- **CUDA**: Handled automatically by containers

## Development Environment Setup

### 1. System Preparation

```bash
# Update system
sudo apt update && sudo apt upgrade -y

# Install essential packages
sudo apt install -y \
    build-essential \
    curl \
    wget \
    git \
    vim \
    htop \
    net-tools \
    ca-certificates \
    gnupg \
    lsb-release

# Install Python 3.11
sudo add-apt-repository ppa:deadsnakes/ppa
sudo apt update
sudo apt install -y python3.11 python3.11-venv python3.11-dev
```

### 2. Docker Installation

```bash
# Remove old versions
sudo apt remove docker docker-engine docker.io containerd runc

# Add Docker GPG key
sudo mkdir -m 0755 -p /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg

# Add Docker repository
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu \
  $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

# Install Docker
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin

# Add user to docker group
sudo usermod -aG docker $USER
newgrp docker

# Verify installation
docker --version
docker compose version
```

### 3. NVIDIA Container Toolkit

```bash
# Add NVIDIA GPG key
distribution=$(. /etc/os-release;echo $ID$VERSION_ID)
curl -s -L https://nvidia.github.io/nvidia-docker/gpgkey | sudo apt-key add -
curl -s -L https://nvidia.github.io/nvidia-docker/$distribution/nvidia-docker.list | sudo tee /etc/apt/sources.list.d/nvidia-docker.list

# Install nvidia-container-toolkit
sudo apt update
sudo apt install -y nvidia-container-toolkit

# Configure Docker
sudo nvidia-ctk runtime configure --runtime=docker
sudo systemctl restart docker

# Test GPU access
docker run --rm --gpus all nvidia/cuda:11.8.0-base-ubuntu22.04 nvidia-smi
```

### 4. Project Setup

```bash
# Clone repository
git clone https://github.com/yourusername/ultron.git
cd ultron

# Create environment file
cp .env.example .env

# Edit environment variables
nano .env
```

**Required .env variables:**
```env
# Application
APP_NAME=ULTRON
DEBUG=false
SECRET_KEY=generate-strong-secret-key-here

# Database
# Database credentials should be set via environment variables
# export DB_PASSWORD="your-secure-password"
DATABASE_URL=postgresql://ultron_user:${DB_PASSWORD}@postgres:5432/ultron

# Model Configuration
QWEN_URL=http://qwen:8001
OCR_URL=http://qwen:8002
MODEL_PATH=/data/models

# Microsoft OAuth
MICROSOFT_CLIENT_ID=your-client-id
MICROSOFT_CLIENT_SECRET=your-client-secret
MICROSOFT_REDIRECT_URI=https://ultron.local/auth/callback

# Security
JWT_SECRET_KEY=another-strong-secret-key
ALLOWED_ORIGINS=https://ultron.local

# Paths
DATA_PATH=/data
BACKUP_PATH=/backups
```

## Docker Compose Configuration

### Production docker-compose.yml

```yaml
version: '3.8'

services:
  postgres:
    image: postgres:15-alpine
    restart: unless-stopped
    environment:
      POSTGRES_USER: ${DB_USER}
      POSTGRES_PASSWORD: ${DB_PASSWORD}
      POSTGRES_DB: ultron
      POSTGRES_INITDB_ARGS: "--encoding=UTF8 --locale=en_US.utf8"
    volumes:
      - postgres_data:/var/lib/postgresql/data
      - ./init-scripts:/docker-entrypoint-initdb.d
    networks:
      - backend
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ${DB_USER}"]
      interval: 10s
      timeout: 5s
      retries: 5

  qwen:
    build:
      context: ./models
      dockerfile: Dockerfile.qwen
    restart: unless-stopped
    volumes:
      - model_data:/data/models
      - ./cache:/root/.cache
    networks:
      - backend
    ports:
      - "8001:8001"  # Qwen inference
      - "8002:8002"  # DOT OCR inference
    deploy:
      resources:
        reservations:
          devices:
            - driver: nvidia
              count: 1
              capabilities: [gpu]
        limits:
          memory: 16G
    environment:
      - CUDA_VISIBLE_DEVICES=0
      - MAX_MEMORY=14GB
      - VLLM_HOST=0.0.0.0
      - VLLM_PORT=8001
      - OCR_HOST=0.0.0.0
      - OCR_PORT=8002

  api:
    build:
      context: .
      dockerfile: Dockerfile
      target: production
    restart: unless-stopped
    depends_on:
      postgres:
        condition: service_healthy
      qwen:
        condition: service_healthy
    environment:
      - DATABASE_URL=${DATABASE_URL}
      - QWEN_URL=http://qwen:8001
      - OCR_URL=http://qwen:8002
      - SECRET_KEY=${SECRET_KEY}
      - MICROSOFT_CLIENT_ID=${MICROSOFT_CLIENT_ID}
      - MICROSOFT_CLIENT_SECRET=${MICROSOFT_CLIENT_SECRET}
    volumes:
      - ./data:/data
      - ./logs:/logs
    networks:
      - backend
      - frontend
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8000/api/v1/health"]
      interval: 30s
      timeout: 10s
      retries: 3

  mcp-runtime:
    build:
      context: ./mcp
      dockerfile: Dockerfile
    restart: unless-stopped
    depends_on:
      - postgres
    environment:
      - DATABASE_URL=${DATABASE_URL}
    volumes:
      - ./mcp-servers:/mcp-servers
      - ./data:/data
    networks:
      - backend
      - mcp_isolated
    security_opt:
      - no-new-privileges:true
    cap_drop:
      - ALL
    cap_add:
      - NET_BIND_SERVICE

  web-ui:
    build:
      context: ./frontend
      dockerfile: Dockerfile
      args:
        - API_URL=https://ultron.local/api
    restart: unless-stopped
    networks:
      - frontend
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:3000"]
      interval: 30s
      timeout: 10s
      retries: 3

  caddy:
    image: caddy:2-alpine
    restart: unless-stopped
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./Caddyfile:/etc/caddy/Caddyfile
      - caddy_data:/data
      - caddy_config:/config
    networks:
      - frontend
    depends_on:
      - api
      - web-ui

networks:
  frontend:
    driver: bridge
  backend:
    driver: bridge
    internal: true
  mcp_isolated:
    driver: bridge
    internal: true

volumes:
  postgres_data:
  model_data:
  caddy_data:
  caddy_config:
```

### Caddyfile Configuration

```caddyfile
ultron.local {
    # Frontend
    handle /* {
        reverse_proxy web-ui:3000
    }
    
    # API
    handle /api/* {
        reverse_proxy api:8000
    }
    
    # WebSocket for notifications
    handle /ws/* {
        reverse_proxy api:8000
    }
    
    # Security headers
    header {
        X-Content-Type-Options "nosniff"
        X-Frame-Options "DENY"
        X-XSS-Protection "1; mode=block"
        Strict-Transport-Security "max-age=31536000; includeSubDomains"
        Content-Security-Policy "default-src 'self'; script-src 'self' 'unsafe-inline'; style-src 'self' 'unsafe-inline';"
        Referrer-Policy "strict-origin-when-cross-origin"
        Permissions-Policy "geolocation=(), microphone=(), camera=()"
    }
    
    # Compression
    encode gzip
    
    # Logging
    log {
        output file /var/log/caddy/access.log
        format json
    }
}
```

## Application Dockerfiles

### API Dockerfile

```dockerfile
# Dockerfile
FROM python:3.11-slim AS base

# Install system dependencies
RUN apt-get update && apt-get install -y \
    build-essential \
    curl \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /app

# Install Python dependencies
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Development stage
FROM base AS development
ENV PYTHONUNBUFFERED=1
COPY . .
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000", "--reload"]

# Production stage
FROM base AS production
COPY --from=base /usr/local/lib/python3.11/site-packages /usr/local/lib/python3.11/site-packages
COPY app ./app
COPY migrations ./migrations

# Create non-root user
RUN groupadd -r ultron && useradd -r -g ultron ultron
RUN chown -R ultron:ultron /app
USER ultron

# Health check
HEALTHCHECK --interval=30s --timeout=3s --start-period=40s --retries=3 \
    CMD python -c "import requests; requests.get('http://localhost:8000/api/v1/health')"

CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000", "--workers", "4"]
```

### MCP Runtime Dockerfile

```dockerfile
# mcp/Dockerfile
FROM python:3.11-slim

WORKDIR /mcp

# Install dependencies
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Copy MCP servers
COPY servers ./servers

# Create non-root user
RUN groupadd -r mcp && useradd -r -g mcp mcp
RUN chown -R mcp:mcp /mcp

USER mcp

# MCP orchestrator
COPY orchestrator.py .
CMD ["python", "orchestrator.py"]
```

## Deployment Process

### 1. Initial Deployment

```bash
# Build images
docker compose build

# Initialize database
docker compose run --rm api python -m app.database.migrations

# Download Qwen and DOT OCR models
python scripts/download_models.py

# Verify models are downloaded
ls -la /data/models/

# Test Qwen inference
docker compose run --rm qwen python -c "
from transformers import AutoModelForCausalLM, AutoTokenizer
model = AutoModelForCausalLM.from_pretrained('/data/models/qwen3-4b')
tokenizer = AutoTokenizer.from_pretrained('/data/models/qwen3-4b')
print('Qwen3-4B loaded successfully')
"

# Test DOT OCR
docker compose run --rm qwen python -c "
from transformers import AutoModelForVision2Seq, AutoProcessor
model = AutoModelForVision2Seq.from_pretrained('/data/models/dot-ocr-3b')
processor = AutoProcessor.from_pretrained('/data/models/dot-ocr-3b')
print('DOT OCR 3B loaded successfully')
"

# Start services
docker compose up -d

# Check logs
docker compose logs -f
```

### 2. Health Checks

```bash
# Check all services
docker compose ps

# Check API health
curl https://ultron.local/api/v1/health

# Check database
docker compose exec postgres psql -U ultron_user -d ultron -c "SELECT 1"

# Check Qwen service
docker compose exec qwen curl http://localhost:8001/health

# Check GPU usage
docker compose exec qwen nvidia-smi
```

### 3. Backup Procedures

#### Automated Backup Script

```bash
#!/bin/bash
# backup.sh

set -e

BACKUP_DIR="/backups/$(date +%Y%m%d_%H%M%S)"
mkdir -p "$BACKUP_DIR"

echo "Starting ULTRON backup..."

# Backup database
echo "Backing up database..."
docker compose exec -T postgres pg_dump -U ultron_user ultron | gzip > "$BACKUP_DIR/database.sql.gz"

# Backup uploaded files
echo "Backing up files..."
tar -czf "$BACKUP_DIR/data.tar.gz" -C /data .

# Backup configuration
echo "Backing up configuration..."
tar -czf "$BACKUP_DIR/config.tar.gz" .env docker-compose.yml Caddyfile

# Backup model files
echo "Backing up models..."
tar -czf "$BACKUP_DIR/models.tar.gz" -C /data models/

# Create checksum
cd "$BACKUP_DIR"
sha256sum * > checksums.txt

echo "Backup completed: $BACKUP_DIR"

# Cleanup old backups (keep last 30 days)
find /backups -type d -mtime +30 -exec rm -rf {} +
```

#### Restore Procedure

```bash
#!/bin/bash
# restore.sh

set -e

if [ -z "$1" ]; then
    echo "Usage: ./restore.sh BACKUP_DIR"
    exit 1
fi

BACKUP_DIR="$1"

echo "Restoring from $BACKUP_DIR..."

# Verify checksums
cd "$BACKUP_DIR"
sha256sum -c checksums.txt

# Stop services
docker compose down

# Restore database
echo "Restoring database..."
docker compose up -d postgres
sleep 10
gunzip -c database.sql.gz | docker compose exec -T postgres psql -U ultron_user -d ultron

# Restore files
echo "Restoring files..."
tar -xzf data.tar.gz -C /data

# Restore configuration
echo "Restoring configuration..."
tar -xzf config.tar.gz

# Restore models
echo "Restoring models..."
tar -xzf "$RESTORE_DIR/models.tar.gz" -C /data/
docker compose up -d qwen

# Start all services
docker compose up -d

echo "Restore completed"
```

## Monitoring and Maintenance

### 1. Log Management

```yaml
# docker-compose.logging.yml
version: '3.8'

services:
  loki:
    image: grafana/loki:2.9.0
    ports:
      - "3100:3100"
    volumes:
      - ./loki-config.yml:/etc/loki/loki-config.yml
      - loki_data:/loki
    command: -config.file=/etc/loki/loki-config.yml

  promtail:
    image: grafana/promtail:2.9.0
    volumes:
      - /var/log:/var/log:ro
      - /var/lib/docker/containers:/var/lib/docker/containers:ro
      - ./promtail-config.yml:/etc/promtail/promtail-config.yml
    command: -config.file=/etc/promtail/promtail-config.yml

  grafana:
    image: grafana/grafana:10.0.0
    ports:
      - "3000:3000"
    volumes:
      - grafana_data:/var/lib/grafana
      - ./grafana/dashboards:/etc/grafana/provisioning/dashboards
      - ./grafana/datasources:/etc/grafana/provisioning/datasources

volumes:
  loki_data:
  grafana_data:
```

### 2. Performance Monitoring

```bash
# Monitor system resources
htop

# Monitor Docker containers
docker stats

# Monitor GPU
watch -n 1 nvidia-smi

# Monitor database
docker compose exec postgres pg_top

# Check disk usage
df -h
du -sh /data/* | sort -hr
```

### 3. Maintenance Tasks

#### Daily
- Check backup completion
- Review error logs
- Monitor disk space
- Check GPU utilization

#### Weekly
- Update Docker images
- Clean unused Docker resources
- Review security logs
- Test backup restoration

#### Monthly
- Update system packages
- Review and rotate logs
- Performance optimization
- Security audit

### Maintenance Commands

```bash
# Clean Docker resources
docker system prune -a -f --volumes

# Update containers
docker compose pull
docker compose up -d

# Rotate logs
find /logs -name "*.log" -mtime +30 -delete

# Database maintenance
docker compose exec postgres vacuumdb -U ultron_user -d ultron -z

# Reindex database
docker compose exec postgres reindexdb -U ultron_user -d ultron
```

## Troubleshooting

### Common Issues

#### GPU Not Detected
```bash
# Check NVIDIA drivers
nvidia-smi

# Check Docker GPU support
docker run --rm --gpus all nvidia/cuda:11.8.0-base-ubuntu22.04 nvidia-smi

# Restart Docker
sudo systemctl restart docker
```

#### Database Connection Failed
```bash
# Check PostgreSQL logs
docker compose logs postgres

# Test connection
docker compose exec postgres pg_isready -U ultron_user

# Check network
docker network ls
docker network inspect ultron_backend
```

#### High Memory Usage
```bash
# Check memory usage by container
docker stats --no-stream

# Limit container memory
# Add to docker-compose.yml:
deploy:
  resources:
    limits:
      memory: 4G
```

#### Model Loading Issues
```bash
# Check model files
ls -la /data/models/qwen3-4b/
ls -la /data/models/dot-ocr-3b/

# Test model loading
docker compose exec qwen python -m qwen.test

# Check vLLM server logs
docker compose logs qwen

# Restart model service
docker compose restart qwen
```

## Security Hardening

### 1. Firewall Configuration

```bash
# Install UFW
sudo apt install ufw

# Configure firewall
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow 22/tcp  # SSH
sudo ufw allow 80/tcp  # HTTP
sudo ufw allow 443/tcp # HTTPS
sudo ufw enable
```

### 2. SSL Certificate (Production)

```bash
# Using Let's Encrypt with Caddy
# Caddy automatically handles SSL certificates

# For custom domain, update Caddyfile:
your-domain.com {
    # ... same configuration ...
}
```

### 3. Security Scanning

```bash
# Scan Docker images
docker scan ultron_api:latest

# Check for vulnerabilities
trivy image ultron_api:latest

# Audit Docker configuration
docker-bench-security
```

## Production Checklist

- [ ] Set database password via environment variable (not in files)
- [ ] Set strong SECRET_KEY and JWT_SECRET_KEY
- [ ] Configure Microsoft OAuth credentials
- [ ] Set up domain name and SSL
- [ ] Configure firewall rules
- [ ] Set up automated backups
- [ ] Configure monitoring and alerts
- [ ] Test restore procedure
- [ ] Document any customizations
- [ ] Set up log rotation
- [ ] Configure resource limits
- [ ] Enable security scanning
- [ ] Test failover procedures