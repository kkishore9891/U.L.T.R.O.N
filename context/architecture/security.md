# ULTRON Security Architecture

## Security Design Principles

### 1. Zero Trust Architecture
- No implicit trust between components
- All communications authenticated and encrypted
- Continuous verification of requests
- Least privilege access model

### 2. Defense in Depth
- Multiple security layers
- Redundant security controls
- Fail-secure defaults
- Security monitoring at each layer

### 3. Privacy by Design
- Data minimization
- Purpose limitation
- User consent and control
- Transparent data handling

## Authentication System

### Microsoft OAuth2 Integration

#### Configuration
```python
# config/auth.py
MICROSOFT_CONFIG = {
    "client_id": os.getenv("MICROSOFT_CLIENT_ID"),
    "client_secret": os.getenv("MICROSOFT_CLIENT_SECRET"),
    "authority": "https://login.microsoftonline.com/common",
    "redirect_uri": "https://ultron.local/auth/callback",
    "scope": ["openid", "profile", "email"],
    "tenant": "common"  # Multi-tenant support
}
```

#### Authentication Flow
```python
# auth/microsoft_auth.py
from authlib.integrations.starlette_client import OAuth
from fastapi import HTTPException

class MicrosoftAuth:
    def __init__(self, app):
        self.oauth = OAuth(app)
        self.oauth.register(
            name='microsoft',
            client_id=MICROSOFT_CONFIG['client_id'],
            client_secret=MICROSOFT_CONFIG['client_secret'],
            server_metadata_url='https://login.microsoftonline.com/common/v2.0/.well-known/openid-configuration',
            client_kwargs={
                'scope': 'openid profile email'
            }
        )
    
    async def login(self, request: Request):
        """Initiate OAuth2 login flow"""
        redirect_uri = request.url_for('auth_callback')
        return await self.oauth.microsoft.authorize_redirect(request, redirect_uri)
    
    async def callback(self, request: Request):
        """Handle OAuth2 callback"""
        token = await self.oauth.microsoft.authorize_access_token(request)
        user_info = token.get('userinfo')
        
        # Verify user and create/update local account
        user = await self.verify_or_create_user(user_info)
        
        # Generate JWT token
        access_token = create_access_token(
            data={"sub": str(user.id), "email": user.email}
        )
        
        return {"access_token": access_token, "token_type": "bearer"}
```

### Two-Factor Authentication (2FA)

#### TOTP Implementation
```python
# auth/two_factor.py
import pyotp
import qrcode
from io import BytesIO

class TwoFactorAuth:
    @staticmethod
    def generate_secret(user_id: str) -> str:
        """Generate unique TOTP secret for user"""
        return pyotp.random_base32()
    
    @staticmethod
    def generate_qr_code(user_email: str, secret: str) -> bytes:
        """Generate QR code for authenticator app"""
        provisioning_uri = pyotp.totp.TOTP(secret).provisioning_uri(
            name=user_email,
            issuer_name='ULTRON'
        )
        
        qr = qrcode.QRCode(version=1, box_size=10, border=5)
        qr.add_data(provisioning_uri)
        qr.make(fit=True)
        
        img = qr.make_image(fill_color="black", back_color="white")
        buf = BytesIO()
        img.save(buf, format='PNG')
        
        return buf.getvalue()
    
    @staticmethod
    def verify_token(secret: str, token: str) -> bool:
        """Verify TOTP token"""
        totp = pyotp.TOTP(secret)
        return totp.verify(token, valid_window=1)
```

#### 2FA Enforcement
```python
# middleware/require_2fa.py
async def require_2fa(request: Request, call_next):
    """Middleware to enforce 2FA for sensitive operations"""
    # Skip for public endpoints
    if request.url.path in PUBLIC_ENDPOINTS:
        return await call_next(request)
    
    # Check if user has valid 2FA session
    user = request.state.user
    if user and not user.has_valid_2fa_session:
        # Require 2FA verification
        return JSONResponse(
            status_code=401,
            content={"detail": "2FA verification required"}
        )
    
    return await call_next(request)
```

### Device Fingerprinting

```python
# auth/device_fingerprint.py
import hashlib
from typing import Dict, List

class DeviceFingerprint:
    @staticmethod
    def generate_fingerprint(request: Request) -> str:
        """Generate device fingerprint from request"""
        components = [
            request.headers.get('user-agent', ''),
            request.headers.get('accept-language', ''),
            request.headers.get('accept-encoding', ''),
            request.client.host if request.client else '',
            # Add more entropy sources
        ]
        
        fingerprint_string = '|'.join(components)
        return hashlib.sha256(fingerprint_string.encode()).hexdigest()
    
    @staticmethod
    async def verify_device(user_id: str, fingerprint: str) -> bool:
        """Check if device is authorized for user"""
        result = await execute_query(
            "SELECT 1 FROM user_devices WHERE user_id = $1 AND fingerprint = $2 AND active = true",
            [user_id, fingerprint]
        )
        return bool(result)
    
    @staticmethod
    async def register_device(user_id: str, fingerprint: str, device_name: str = None):
        """Register new device for user"""
        await execute_query(
            """
            INSERT INTO user_devices (user_id, fingerprint, device_name, last_seen)
            VALUES ($1, $2, $3, CURRENT_TIMESTAMP)
            ON CONFLICT (user_id, fingerprint) 
            DO UPDATE SET last_seen = CURRENT_TIMESTAMP
            """,
            [user_id, fingerprint, device_name]
        )
```

### JWT Token Management

```python
# auth/jwt_handler.py
from datetime import datetime, timedelta
from jose import JWTError, jwt

SECRET_KEY = os.getenv("JWT_SECRET_KEY")
ALGORITHM = "HS256"
ACCESS_TOKEN_EXPIRE_MINUTES = 30
REFRESH_TOKEN_EXPIRE_DAYS = 7

def create_access_token(data: dict, expires_delta: timedelta = None):
    """Create JWT access token"""
    to_encode = data.copy()
    
    if expires_delta:
        expire = datetime.utcnow() + expires_delta
    else:
        expire = datetime.utcnow() + timedelta(minutes=ACCESS_TOKEN_EXPIRE_MINUTES)
    
    to_encode.update({
        "exp": expire,
        "iat": datetime.utcnow(),
        "type": "access"
    })
    
    encoded_jwt = jwt.encode(to_encode, SECRET_KEY, algorithm=ALGORITHM)
    return encoded_jwt

def create_refresh_token(data: dict):
    """Create JWT refresh token"""
    to_encode = data.copy()
    expire = datetime.utcnow() + timedelta(days=REFRESH_TOKEN_EXPIRE_DAYS)
    
    to_encode.update({
        "exp": expire,
        "iat": datetime.utcnow(),
        "type": "refresh"
    })
    
    encoded_jwt = jwt.encode(to_encode, SECRET_KEY, algorithm=ALGORITHM)
    return encoded_jwt

async def verify_token(token: str, token_type: str = "access"):
    """Verify and decode JWT token"""
    try:
        payload = jwt.decode(token, SECRET_KEY, algorithms=[ALGORITHM])
        
        if payload.get("type") != token_type:
            raise HTTPException(status_code=401, detail="Invalid token type")
        
        user_id = payload.get("sub")
        if user_id is None:
            raise HTTPException(status_code=401, detail="Invalid token")
        
        return user_id
    except JWTError:
        raise HTTPException(status_code=401, detail="Invalid token")
```

## Encryption Architecture

### Data Encryption at Rest

#### Database Encryption
```sql
-- Enable PostgreSQL Transparent Data Encryption
ALTER SYSTEM SET data_encryption_key_unwrap_command = '/usr/local/bin/unwrap_key.sh';

-- Column-level encryption for sensitive data
CREATE EXTENSION IF NOT EXISTS pgcrypto;

-- Encrypt sensitive columns
ALTER TABLE secure_credentials 
ALTER COLUMN encrypted_data TYPE bytea 
USING pgp_sym_encrypt(encrypted_data::text, current_setting('app.encryption_key'));
```

#### File System Encryption
```python
# encryption/file_encryption.py
from cryptography.fernet import Fernet
from cryptography.hazmat.primitives import hashes
from cryptography.hazmat.primitives.kdf.pbkdf2 import PBKDF2HMAC

class FileEncryption:
    def __init__(self, master_key: bytes):
        self.fernet = Fernet(self.derive_key(master_key))
    
    @staticmethod
    def derive_key(master_key: bytes, salt: bytes = None) -> bytes:
        """Derive encryption key from master key"""
        if salt is None:
            salt = os.urandom(16)
        
        kdf = PBKDF2HMAC(
            algorithm=hashes.SHA256(),
            length=32,
            salt=salt,
            iterations=100000,
        )
        key = base64.urlsafe_b64encode(kdf.derive(master_key))
        return key
    
    def encrypt_file(self, file_path: str, output_path: str):
        """Encrypt file contents"""
        with open(file_path, 'rb') as f:
            data = f.read()
        
        encrypted = self.fernet.encrypt(data)
        
        with open(output_path, 'wb') as f:
            f.write(encrypted)
    
    def decrypt_file(self, encrypted_path: str, output_path: str):
        """Decrypt file contents"""
        with open(encrypted_path, 'rb') as f:
            encrypted = f.read()
        
        decrypted = self.fernet.decrypt(encrypted)
        
        with open(output_path, 'wb') as f:
            f.write(decrypted)
```

### Password Vault Implementation

```python
# security/password_vault.py
from cryptography.hazmat.primitives.ciphers import Cipher, algorithms, modes
from cryptography.hazmat.backends import default_backend
import secrets

class PasswordVault:
    def __init__(self, user_key: bytes):
        self.user_key = user_key
    
    async def store_password(self, service: str, username: str, password: str) -> dict:
        """Store encrypted password with zero-knowledge architecture"""
        # Generate encryption parameters
        salt = secrets.token_bytes(16)
        iv = secrets.token_bytes(12)
        
        # Derive service-specific key
        service_key = self.derive_service_key(service, salt)
        
        # Encrypt password using AES-256-GCM
        cipher = Cipher(
            algorithms.AES(service_key),
            modes.GCM(iv),
            backend=default_backend()
        )
        encryptor = cipher.encryptor()
        
        # Prepare data
        data = json.dumps({
            'username': username,
            'password': password,
            'timestamp': datetime.utcnow().isoformat()
        }).encode()
        
        # Encrypt
        ciphertext = encryptor.update(data) + encryptor.finalize()
        
        # Store in database
        await execute_query(
            """
            INSERT INTO secure_credentials 
            (user_id, service_name, encrypted_data, salt, iv, auth_tag)
            VALUES ($1, $2, $3, $4, $5, $6)
            ON CONFLICT (user_id, service_name) DO UPDATE SET
                encrypted_data = $3,
                salt = $4,
                iv = $5,
                auth_tag = $6,
                updated_at = CURRENT_TIMESTAMP
            """,
            [
                get_current_user_id(),
                service,
                base64.b64encode(ciphertext).decode(),
                base64.b64encode(salt).decode(),
                base64.b64encode(iv).decode(),
                base64.b64encode(encryptor.tag).decode()
            ]
        )
        
        return {"service": service, "stored": True}
    
    async def retrieve_password(self, service: str) -> dict:
        """Retrieve and decrypt password"""
        # Fetch encrypted data
        result = await query_database(
            """
            SELECT encrypted_data, salt, iv, auth_tag
            FROM secure_credentials
            WHERE user_id = $1 AND service_name = $2
            """,
            [get_current_user_id(), service]
        )
        
        if not result:
            raise ValueError("Credentials not found")
        
        row = result[0]
        
        # Decode parameters
        ciphertext = base64.b64decode(row['encrypted_data'])
        salt = base64.b64decode(row['salt'])
        iv = base64.b64decode(row['iv'])
        auth_tag = base64.b64decode(row['auth_tag'])
        
        # Derive service key
        service_key = self.derive_service_key(service, salt)
        
        # Decrypt
        cipher = Cipher(
            algorithms.AES(service_key),
            modes.GCM(iv, auth_tag),
            backend=default_backend()
        )
        decryptor = cipher.decryptor()
        
        plaintext = decryptor.update(ciphertext) + decryptor.finalize()
        
        # Parse data
        data = json.loads(plaintext.decode())
        
        return {
            "service": service,
            "username": data['username'],
            "password": data['password']
        }
    
    def derive_service_key(self, service: str, salt: bytes) -> bytes:
        """Derive service-specific encryption key"""
        kdf = PBKDF2HMAC(
            algorithm=hashes.SHA256(),
            length=32,
            salt=salt + service.encode(),
            iterations=100000,
        )
        return kdf.derive(self.user_key)
```

## Access Control

### Role-Based Access Control (RBAC)

```python
# security/rbac.py
from enum import Enum
from typing import List, Set

class Role(Enum):
    USER = "user"
    ADMIN = "admin"
    SERVICE = "service"

class Permission(Enum):
    # User permissions
    READ_OWN_DATA = "read_own_data"
    WRITE_OWN_DATA = "write_own_data"
    DELETE_OWN_DATA = "delete_own_data"
    
    # Admin permissions
    READ_ALL_DATA = "read_all_data"
    MANAGE_USERS = "manage_users"
    SYSTEM_CONFIG = "system_config"
    
    # Service permissions
    BACKGROUND_JOBS = "background_jobs"
    SYSTEM_INTEGRATION = "system_integration"

# Role-Permission mapping
ROLE_PERMISSIONS: Dict[Role, Set[Permission]] = {
    Role.USER: {
        Permission.READ_OWN_DATA,
        Permission.WRITE_OWN_DATA,
        Permission.DELETE_OWN_DATA,
    },
    Role.ADMIN: {
        Permission.READ_OWN_DATA,
        Permission.WRITE_OWN_DATA,
        Permission.DELETE_OWN_DATA,
        Permission.READ_ALL_DATA,
        Permission.MANAGE_USERS,
        Permission.SYSTEM_CONFIG,
    },
    Role.SERVICE: {
        Permission.BACKGROUND_JOBS,
        Permission.SYSTEM_INTEGRATION,
    }
}

def check_permission(user_role: Role, required_permission: Permission) -> bool:
    """Check if role has required permission"""
    return required_permission in ROLE_PERMISSIONS.get(user_role, set())

# FastAPI dependency
async def require_permission(permission: Permission):
    """Dependency to check permissions"""
    async def permission_checker(current_user: User = Depends(get_current_user)):
        if not check_permission(Role(current_user.role), permission):
            raise HTTPException(
                status_code=403,
                detail="Insufficient permissions"
            )
        return current_user
    return permission_checker
```

### Row-Level Security

```sql
-- Enable RLS on all user tables
ALTER TABLE inventory ENABLE ROW LEVEL SECURITY;
ALTER TABLE expenses ENABLE ROW LEVEL SECURITY;
ALTER TABLE calendar_events ENABLE ROW LEVEL SECURITY;
ALTER TABLE meal_plans ENABLE ROW LEVEL SECURITY;

-- Create policies
CREATE POLICY user_inventory_policy ON inventory
    FOR ALL
    TO ultron_app
    USING (user_id = current_setting('app.current_user_id')::UUID)
    WITH CHECK (user_id = current_setting('app.current_user_id')::UUID);

-- Admin can see all data
CREATE POLICY admin_inventory_policy ON inventory
    FOR SELECT
    TO ultron_app
    USING (
        EXISTS (
            SELECT 1 FROM users 
            WHERE id = current_setting('app.current_user_id')::UUID 
            AND role = 'admin'
        )
    );
```

### API Rate Limiting

```python
# middleware/rate_limiter.py
from slowapi import Limiter, _rate_limit_exceeded_handler
from slowapi.util import get_remote_address
from slowapi.errors import RateLimitExceeded

# Create limiter
limiter = Limiter(
    key_func=get_remote_address,
    default_limits=["100 per minute", "1000 per hour"]
)

# Custom key function for user-based limiting
def get_user_id(request: Request):
    """Get user ID from JWT token"""
    try:
        token = request.headers.get("Authorization", "").replace("Bearer ", "")
        payload = jwt.decode(token, SECRET_KEY, algorithms=[ALGORITHM])
        return payload.get("sub", get_remote_address(request))
    except:
        return get_remote_address(request)

# Apply rate limits
@app.post("/api/chat")
@limiter.limit("30 per minute", key_func=get_user_id)
async def chat_endpoint(request: Request):
    pass

@app.post("/api/upload/receipt")
@limiter.limit("10 per hour", key_func=get_user_id)
async def upload_receipt(request: Request):
    pass
```

## Container Security

### Docker Security Configuration

```dockerfile
# Dockerfile security best practices
FROM python:3.11-slim AS base

# Create non-root user
RUN groupadd -r ultron && useradd -r -g ultron ultron

# Security updates
RUN apt-get update && apt-get upgrade -y && \
    apt-get install -y --no-install-recommends \
    ca-certificates \
    && rm -rf /var/lib/apt/lists/*

# Set working directory
WORKDIR /app

# Copy requirements first for layer caching
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Copy application code
COPY --chown=ultron:ultron . .

# Switch to non-root user
USER ultron

# Security headers
ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    PYTHONUTF8=1

# Health check
HEALTHCHECK --interval=30s --timeout=3s --start-period=40s --retries=3 \
    CMD python -c "import requests; requests.get('http://localhost:8000/health')"

# Run application
CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
```

### Docker Compose Security

```yaml
# docker-compose.yml security configurations
version: '3.8'

services:
  api:
    build:
      context: .
      dockerfile: Dockerfile
    security_opt:
      - no-new-privileges:true
    cap_drop:
      - ALL
    cap_add:
      - NET_BIND_SERVICE
    read_only: true
    tmpfs:
      - /tmp
    environment:
      - PYTHONDONTWRITEBYTECODE=1
    networks:
      - internal
    deploy:
      resources:
        limits:
          cpus: '2'
          memory: 2G
        reservations:
          cpus: '1'
          memory: 1G

  database:
    image: postgres:15-alpine
    environment:
      POSTGRES_PASSWORD_FILE: /run/secrets/db_password
    secrets:
      - db_password
    volumes:
      - postgres_data:/var/lib/postgresql/data:Z
    networks:
      - internal
    security_opt:
      - no-new-privileges:true
    cap_drop:
      - ALL
    cap_add:
      - CHOWN
      - DAC_OVERRIDE
      - FOWNER
      - SETGID
      - SETUID

networks:
  internal:
    driver: bridge
    internal: true

secrets:
  db_password:
    file: ./secrets/db_password.txt
```

### Network Isolation

```yaml
# Network security policies
networks:
  frontend:
    driver: bridge
    ipam:
      config:
        - subnet: 172.20.0.0/24
  
  backend:
    driver: bridge
    internal: true
    ipam:
      config:
        - subnet: 172.21.0.0/24
  
  mcp_isolated:
    driver: bridge
    internal: true
    ipam:
      config:
        - subnet: 172.22.0.0/24

# Service network assignment
services:
  reverse_proxy:
    networks:
      - frontend
      - backend
  
  api:
    networks:
      - backend
  
  database:
    networks:
      - backend
  
  mcp_servers:
    networks:
      - mcp_isolated
      - backend
```

## Security Monitoring

### Audit Logging

```python
# security/audit_logger.py
import structlog
from datetime import datetime

# Configure structured logging
structlog.configure(
    processors=[
        structlog.stdlib.filter_by_level,
        structlog.stdlib.add_logger_name,
        structlog.stdlib.add_log_level,
        structlog.stdlib.PositionalArgumentsFormatter(),
        structlog.processors.TimeStamper(fmt="iso"),
        structlog.processors.StackInfoRenderer(),
        structlog.processors.format_exc_info,
        structlog.processors.UnicodeDecoder(),
        structlog.processors.JSONRenderer()
    ],
    context_class=dict,
    logger_factory=structlog.stdlib.LoggerFactory(),
    cache_logger_on_first_use=True,
)

logger = structlog.get_logger()

class SecurityAuditLogger:
    @staticmethod
    async def log_authentication(user_id: str, success: bool, method: str, ip: str):
        """Log authentication attempts"""
        await logger.ainfo(
            "authentication_attempt",
            user_id=user_id,
            success=success,
            method=method,
            ip_address=ip,
            timestamp=datetime.utcnow().isoformat()
        )
        
        # Store in database for analysis
        await execute_query(
            """
            INSERT INTO security_audit_log 
            (event_type, user_id, success, details, ip_address)
            VALUES ($1, $2, $3, $4, $5)
            """,
            ["authentication", user_id, success, {"method": method}, ip]
        )
    
    @staticmethod
    async def log_access(user_id: str, resource: str, action: str, allowed: bool):
        """Log resource access attempts"""
        await logger.ainfo(
            "access_attempt",
            user_id=user_id,
            resource=resource,
            action=action,
            allowed=allowed,
            timestamp=datetime.utcnow().isoformat()
        )
    
    @staticmethod
    async def log_data_modification(user_id: str, table: str, operation: str, record_id: str):
        """Log data modifications"""
        await logger.ainfo(
            "data_modification",
            user_id=user_id,
            table=table,
            operation=operation,
            record_id=record_id,
            timestamp=datetime.utcnow().isoformat()
        )
```

### Intrusion Detection

```python
# security/intrusion_detection.py
from collections import defaultdict
from datetime import datetime, timedelta

class IntrusionDetector:
    def __init__(self):
        self.failed_attempts = defaultdict(list)
        self.suspicious_patterns = []
    
    async def check_authentication_anomaly(self, user_id: str, ip: str) -> bool:
        """Detect authentication anomalies"""
        # Check failed login attempts
        key = f"{user_id}:{ip}"
        now = datetime.utcnow()
        
        # Clean old attempts
        self.failed_attempts[key] = [
            attempt for attempt in self.failed_attempts[key]
            if now - attempt < timedelta(minutes=15)
        ]
        
        # Check threshold
        if len(self.failed_attempts[key]) >= 5:
            await self.trigger_alert(
                "Multiple failed login attempts",
                {"user_id": user_id, "ip": ip, "attempts": len(self.failed_attempts[key])}
            )
            return True
        
        return False
    
    async def check_data_exfiltration(self, user_id: str, query_count: int, data_volume: int):
        """Detect potential data exfiltration"""
        thresholds = {
            "query_count": 100,  # queries per minute
            "data_volume": 100 * 1024 * 1024  # 100MB
        }
        
        if query_count > thresholds["query_count"]:
            await self.trigger_alert(
                "Excessive query rate detected",
                {"user_id": user_id, "query_count": query_count}
            )
        
        if data_volume > thresholds["data_volume"]:
            await self.trigger_alert(
                "Large data transfer detected",
                {"user_id": user_id, "data_volume": data_volume}
            )
    
    async def trigger_alert(self, alert_type: str, details: dict):
        """Trigger security alert"""
        await logger.awarning(
            "security_alert",
            alert_type=alert_type,
            details=details,
            timestamp=datetime.utcnow().isoformat()
        )
        
        # Notify administrators
        await send_admin_notification(
            subject=f"Security Alert: {alert_type}",
            body=json.dumps(details, indent=2)
        )
```

## Backup Security

### Encrypted Backups

```bash
#!/bin/bash
# secure_backup.sh

# Configuration
BACKUP_DIR="/secure/backups"
ENCRYPTION_KEY_FILE="/secure/keys/backup.key"
DATE=$(date +%Y%m%d_%H%M%S)

# Create backup
echo "Creating database backup..."
pg_dump -Fc ultron > "${BACKUP_DIR}/ultron_${DATE}.dump"

# Encrypt backup
echo "Encrypting backup..."
openssl enc -aes-256-cbc -salt -pbkdf2 \
    -in "${BACKUP_DIR}/ultron_${DATE}.dump" \
    -out "${BACKUP_DIR}/ultron_${DATE}.dump.enc" \
    -pass file:"${ENCRYPTION_KEY_FILE}"

# Remove unencrypted backup
shred -vfz -n 3 "${BACKUP_DIR}/ultron_${DATE}.dump"

# Create checksum
sha256sum "${BACKUP_DIR}/ultron_${DATE}.dump.enc" > "${BACKUP_DIR}/ultron_${DATE}.dump.enc.sha256"

# Sync to offsite storage (encrypted)
rclone copy "${BACKUP_DIR}/ultron_${DATE}.dump.enc" remote:ultron-backups/

# Cleanup old backups (keep 30 days)
find "${BACKUP_DIR}" -name "*.dump.enc" -mtime +30 -delete
```

### Backup Verification

```python
# security/backup_verification.py
import subprocess
import hashlib

class BackupVerifier:
    @staticmethod
    async def verify_backup(backup_path: str, checksum_path: str) -> bool:
        """Verify backup integrity"""
        # Read expected checksum
        with open(checksum_path, 'r') as f:
            expected_checksum = f.read().split()[0]
        
        # Calculate actual checksum
        sha256_hash = hashlib.sha256()
        with open(backup_path, 'rb') as f:
            for byte_block in iter(lambda: f.read(4096), b""):
                sha256_hash.update(byte_block)
        
        actual_checksum = sha256_hash.hexdigest()
        
        # Compare
        if actual_checksum != expected_checksum:
            await logger.aerror(
                "backup_verification_failed",
                backup_path=backup_path,
                expected=expected_checksum,
                actual=actual_checksum
            )
            return False
        
        return True
    
    @staticmethod
    async def test_restore(backup_path: str, encryption_key: str) -> bool:
        """Test backup restoration"""
        test_db = "ultron_test_restore"
        
        try:
            # Decrypt backup
            decrypted_path = backup_path.replace('.enc', '.test')
            subprocess.run([
                'openssl', 'enc', '-d', '-aes-256-cbc', '-pbkdf2',
                '-in', backup_path,
                '-out', decrypted_path,
                '-pass', f'pass:{encryption_key}'
            ], check=True)
            
            # Test restore
            subprocess.run(['createdb', test_db], check=True)
            subprocess.run(['pg_restore', '-d', test_db, decrypted_path], check=True)
            
            # Cleanup
            subprocess.run(['dropdb', test_db], check=True)
            os.remove(decrypted_path)
            
            return True
        except subprocess.CalledProcessError as e:
            await logger.aerror("backup_restore_test_failed", error=str(e))
            return False
```

## Security Configuration

### Environment Variables

```bash
# .env.example
# Authentication
MICROSOFT_CLIENT_ID=your-client-id
MICROSOFT_CLIENT_SECRET=your-client-secret
JWT_SECRET_KEY=generate-strong-secret-key
SESSION_SECRET_KEY=another-strong-secret-key

# Database
DATABASE_URL=postgresql://ultron_user:strong-password@localhost:5432/ultron
DATABASE_ENCRYPTION_KEY=database-encryption-key

# Encryption
MASTER_ENCRYPTION_KEY=master-encryption-key
BACKUP_ENCRYPTION_KEY=backup-encryption-key

# Security
ALLOWED_ORIGINS=https://ultron.local
SECURE_COOKIES=true
CSRF_SECRET_KEY=csrf-protection-key

# Rate Limiting
RATE_LIMIT_ENABLED=true
RATE_LIMIT_DEFAULT=100 per minute

# Monitoring
SENTRY_DSN=your-sentry-dsn
LOG_LEVEL=INFO
```

### Security Headers

```python
# middleware/security_headers.py
from fastapi import FastAPI
from starlette.middleware.trustedhost import TrustedHostMiddleware
from starlette.middleware.cors import CORSMiddleware

def setup_security_headers(app: FastAPI):
    """Configure security headers"""
    
    # Trusted hosts
    app.add_middleware(
        TrustedHostMiddleware,
        allowed_hosts=["ultron.local", "*.ultron.local"]
    )
    
    # CORS
    app.add_middleware(
        CORSMiddleware,
        allow_origins=os.getenv("ALLOWED_ORIGINS", "").split(","),
        allow_credentials=True,
        allow_methods=["GET", "POST", "PUT", "DELETE"],
        allow_headers=["*"],
    )
    
    # Custom security headers
    @app.middleware("http")
    async def add_security_headers(request, call_next):
        response = await call_next(request)
        
        # Security headers
        response.headers["X-Content-Type-Options"] = "nosniff"
        response.headers["X-Frame-Options"] = "DENY"
        response.headers["X-XSS-Protection"] = "1; mode=block"
        response.headers["Strict-Transport-Security"] = "max-age=31536000; includeSubDomains"
        response.headers["Content-Security-Policy"] = (
            "default-src 'self'; "
            "script-src 'self' 'unsafe-inline' 'unsafe-eval'; "
            "style-src 'self' 'unsafe-inline'; "
            "img-src 'self' data: https:; "
            "connect-src 'self' wss://ultron.local"
        )
        response.headers["Referrer-Policy"] = "strict-origin-when-cross-origin"
        response.headers["Permissions-Policy"] = "geolocation=(), microphone=(), camera=()"
        
        return response
```