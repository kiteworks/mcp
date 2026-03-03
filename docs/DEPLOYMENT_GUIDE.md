# Deployment Guide — Remote HTTPS Server

Remote HTTPS mode is designed for multi-user deployments where MCP clients (Claude Code, VS Code, etc.) connect to a centralized server. The server acts as an OAuth proxy between clients and the Kiteworks API.

> **Note:** The remote server does not have access to users' local files — uploads and downloads are not available in this mode.

---

## Contents

1. [Create Kiteworks OAuth Application](#1-create-kiteworks-oauth-application)
2. [Prepare File Structure](#2-prepare-file-structure)
3. [systemd Service (Linux)](#3-systemd-service-linux)
4. [Docker Compose](#4-docker-compose)

---

## 1. Create Kiteworks OAuth Application

Create a custom OAuth application in the Kiteworks Admin Console:

1. Navigate to **Application Setup → Clients and Plugins → API**
2. Click **Create Custom Application**
3. Configure:
   - **Authorization Code Flow**: Enabled
   - **Refresh Token**: Enabled
   - **Redirect URI**: `https://<your-mcp-server>:<port>/oauth/callback`
4. Save the **Client Application ID** and **Client Secret Key**

**Required Scopes:**

| Resource | Scopes |
|----------|--------|
| Files    | `CREATE`, `READ`, `UPDATE`, `DELETE` |
| Folders  | `CREATE`, `READ`, `UPDATE`, `DELETE` |
| Search   | `READ` |
| Users    | `READ` |

> Remove `DELETE` scopes if you don't want to allow deleting files or folders.

---

## 2. Prepare File Structure

Regardless of deployment method, you need the same set of directories and secrets.

### 2.1 Create Directories

```bash
mkdir -p secrets data conf
chmod 700 secrets data conf
```

| Directory  | Purpose |
|------------|---------|
| `secrets/` | Cryptographic keys and TLS certificates |
| `data/`    | Persistent credential storage (read-write) |
| `conf/`    | Environment configuration file (read-only at runtime) |

### 2.2 Generate Secrets

**RSA signing key** (JWT tokens, minimum 3072-bit for FIPS 140-3):
```bash
openssl genrsa 3072 > secrets/token_sign.pem
chmod 600 secrets/token_sign.pem
```

**Encryption key** (AES-256-GCM, 32-byte base64):
```bash
openssl rand -base64 32 > secrets/encryption.key
chmod 600 secrets/encryption.key
```

### 2.3 TLS Certificates

Place your TLS certificate and private key in the secrets directory:

```bash
cp /path/to/cert.pem secrets/tls_cert.pem
cp /path/to/key.pem  secrets/tls_key.pem
chmod 600 secrets/tls_*.pem
```

> **Reverse proxy alternative:** If TLS is terminated by a reverse proxy, skip the TLS files and set `KW_MCP_TLS_DISABLED=true` in your `.env` (see [Reverse Proxy](#reverse-proxy)).

---

## 3. systemd Service (Linux)

### 3.1 Create Service User

```bash
sudo useradd -r -s /bin/false -d /home/mcp -m mcp
```

### 3.2 Install Binary and Files

```bash
sudo mkdir -p /home/mcp/kiteworks-mcp
sudo cp kiteworks-mcp /home/mcp/kiteworks-mcp/
sudo chmod 755 /home/mcp/kiteworks-mcp/kiteworks-mcp

# Copy prepared directories
sudo cp -r data secrets /home/mcp/kiteworks-mcp/

sudo chown -R mcp:mcp /home/mcp/kiteworks-mcp
```

### 3.3 Create .env

Create `/home/mcp/kiteworks-mcp/.env`:
```bash
KW_MCP_MODE=http
KW_MCP_ADDRESS=:8443
KW_MCP_PUBLIC_URL=https://mcp.example.com:8443

KW_MCP_KITEWORKS_URL=https://kiteworks.example.com
KW_MCP_OAUTH_CLIENT_ID=<client-id>
KW_MCP_OAUTH_CLIENT_SECRET=<client-secret>

KW_MCP_STORAGE_TYPE=volume
KW_MCP_STORAGE_PATH=/home/mcp/kiteworks-mcp/data

KW_MCP_TOKEN_SIGN_KEY_FILE=/home/mcp/kiteworks-mcp/secrets/token_sign.pem
KW_MCP_ENCRYPTION_KEY_FILE=/home/mcp/kiteworks-mcp/secrets/encryption.key

KW_MCP_TLS_CERT=/home/mcp/kiteworks-mcp/secrets/tls_cert.pem
KW_MCP_TLS_KEY=/home/mcp/kiteworks-mcp/secrets/tls_key.pem
```

Set permissions:
```bash
sudo chown mcp:mcp /home/mcp/kiteworks-mcp/.env
sudo chmod 600 /home/mcp/kiteworks-mcp/.env
```


### 3.4 Install and Start Service

```bash
sudo cp dist/systemd/kiteworks-mcp.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now kiteworks-mcp
```

### 3.5 Verify

```bash
sudo systemctl status kiteworks-mcp
sudo journalctl -u kiteworks-mcp -f
```

The service file ([`dist/systemd/kiteworks-mcp.service`](../dist/systemd/kiteworks-mcp.service)) includes hardening: `NoNewPrivileges`, `PrivateTmp`, `ProtectSystem=strict`, and restricted `ReadWritePaths`.

---

## 4. Docker Compose

### 4.1 Create .env

Create `conf/.env`:
```bash
KW_MCP_MODE=http
KW_MCP_ADDRESS=:8080
KW_MCP_PUBLIC_URL=https://mcp.example.com:8080

KW_MCP_KITEWORKS_URL=https://kiteworks.example.com
KW_MCP_OAUTH_CLIENT_ID=<client-id>
KW_MCP_OAUTH_CLIENT_SECRET=<client-secret>

KW_MCP_STORAGE_TYPE=volume
KW_MCP_STORAGE_PATH=/data/credentials

KW_MCP_TOKEN_SIGN_KEY_FILE=/run/secrets/token_sign_key
KW_MCP_ENCRYPTION_KEY_FILE=/run/secrets/encryption_key

KW_MCP_TLS_CERT=/run/secrets/tls_cert
KW_MCP_TLS_KEY=/run/secrets/tls_key

# Token lifetimes
#KW_MCP_ACCESS_TOKEN_LIFETIME=24h
#KW_MCP_REFRESH_TOKEN_LIFETIME=90d
#KW_MCP_TOKEN_CLOCK_SKEW=5m
#KW_MCP_REFRESH_TOKEN_GRACE_PERIOD=15m

# Reverse proxy (only if behind TLS-terminating proxy)
#KW_MCP_TLS_DISABLED=true
#KW_MCP_PROXY_ENABLED=true
#KW_MCP_PROXY_TRUSTED_IPS=127.0.0.1,::1
# Examples:
# - Same host: 127.0.0.1,::1
# - Private network: 10.0.0.0/8,172.16.0.0/12,192.168.0.0/16
# - AWS VPC (default): 172.31.0.0/16
# - AWS VPC (custom): 10.0.0.0/8
# - AWS ALB/NLB: Use VPC CIDR (e.g., 10.16.0.0/16)
# - Specific proxy IP: 10.10.10.10
# - Multiple proxies: 10.10.10.10,10.10.10.11,172.31.0.0/16

#KW_MCP_DISABLE_DESTRUCTIVE_TOOLS=false

#KW_MCP_CORS_ALLOWED_ORIGINS=https://mcp.example.com,https://kiteworks.example.com

# Logging
#KW_MCP_LOG_LEVEL=info
#KW_MCP_LOG_FORMAT=json
```

Set permissions:
```bash
chmod 600 conf/.env
```

### 4.2 Set Ownership

The container runs as UID/GID `2000`:

```bash
sudo chown -R 2000:2000 conf/ data/ secrets/
```

### 4.3 docker-compose.yml

```yaml
services:
  kiteworks-mcp:
    container_name: mcp-server
    image: ghcr.io/kiteworks/kiteworks-mcp:latest
    restart: unless-stopped
    user: "2000:2000"

    read_only: true
    security_opt:
      - no-new-privileges:true
    cap_drop:
      - ALL
    cap_add:
      - NET_BIND_SERVICE

    ports:
      - "${KW_MCP_PORT:-8080}:8080"
    environment:
      - KW_MCP_ENV_FILE=/conf/.env
      # Uncomment to enable strict FIPS 140-3 mode
      #- GODEBUG=fips140=only

    tmpfs:
      - /tmp:rw,noexec,nosuid,nodev,size=4m,mode=1777

    volumes:
      - ./data:/data
      - ./conf:/conf:ro

    secrets:
      - token_sign_key
      - encryption_key
      - tls_cert
      - tls_key
    # Secrets are mounted at /run/secrets/<name> inside the container:
    # ./secrets/token_sign.pem  → /run/secrets/token_sign_key  (KW_MCP_TOKEN_SIGN_KEY_FILE)
    # ./secrets/encryption.key  → /run/secrets/encryption_key  (KW_MCP_ENCRYPTION_KEY_FILE)
    # ./secrets/tls_cert.pem    → /run/secrets/tls_cert        (KW_MCP_TLS_CERT)
    # ./secrets/tls_key.pem     → /run/secrets/tls_key         (KW_MCP_TLS_KEY)

    healthcheck:
      # HTTPS (skip verification for internal loopback check):
      test: ["CMD", "wget", "--no-verbose", "--tries=1", "--spider", "--no-check-certificate", "https://localhost:8080/health"]
      # HTTP (when TLS is disabled behind reverse proxy):
      #test: ["CMD", "wget", "--no-verbose", "--tries=1", "--spider", "http://localhost:8080/health"]
      interval: 30s
      timeout: 3s
      start_period: 5s
      retries: 3

    networks:
      - mcp-network

secrets:
  token_sign_key:
    file: ./secrets/token_sign.pem
  encryption_key:
    file: ./secrets/encryption.key
  tls_cert:
    file: ./secrets/tls_cert.pem
  tls_key:
    file: ./secrets/tls_key.pem

networks:
  mcp-network:
    driver: bridge
```

### 4.4 Run and Verify

```bash
docker pull ghcr.io/kiteworks/kiteworks-mcp:latest
docker compose up -d
docker compose ps
# Use https:// if TLS is enabled, http:// if behind reverse proxy
curl -k https://localhost:8080/health
```

---

## Reverse Proxy

To run the MCP server behind a TLS-terminating proxy, set these in your `.env`:

```bash
KW_MCP_TLS_DISABLED=true
KW_MCP_PROXY_ENABLED=true
KW_MCP_PROXY_TRUSTED_IPS=127.0.0.1,::1,<proxy IP>
```

`KW_MCP_PUBLIC_URL` must still be the external HTTPS URL used by clients.

### nginx

```nginx
upstream kiteworks-mcp {
    server localhost:8080;
}

server {
    listen 443 ssl http2;
    server_name mcp.example.com;

    ssl_certificate /path/to/cert.pem;
    ssl_certificate_key /path/to/key.pem;
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers HIGH:!aNULL:!MD5;

    location / {
        proxy_pass http://kiteworks-mcp;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        # SSE (Server-Sent Events) support for MCP streaming
        proxy_set_header Connection '';
        proxy_http_version 1.1;
        proxy_buffering off;
        proxy_cache off;
        proxy_read_timeout 86400s;
        chunked_transfer_encoding off;
    }
}
```

### Apache

```apache
<VirtualHost *:443>
    ServerName mcp.example.com

    SSLEngine on
    SSLCertificateFile /path/to/cert.pem
    SSLCertificateKeyFile /path/to/key.pem
    SSLProtocol all -SSLv3 -TLSv1 -TLSv1.1

    ProxyPreserveHost On
    ProxyPass / http://localhost:8080/ flushpackets=on
    ProxyPassReverse / http://localhost:8080/

    RequestHeader set X-Forwarded-Proto "https"
    RequestHeader set X-Forwarded-For "expr=%{REMOTE_ADDR}"

    # SSE support
    ProxyTimeout 86400
</VirtualHost>
```

### Traefik (Docker labels)

```yaml
labels:
  - "traefik.enable=true"
  - "traefik.http.routers.mcp.rule=Host(`mcp.example.com`)"
  - "traefik.http.routers.mcp.tls=true"
  - "traefik.http.services.mcp.loadbalancer.server.port=8080"
```

---

## Related Documentation

- **Full environment variable reference**: [`ENV_FILE_CONFIGURATION.md`](ENV_FILE_CONFIGURATION.md)
- **Architecture & security**: [`DEPLOYMENT_ARCHITECTURE.md`](DEPLOYMENT_ARCHITECTURE.md)
