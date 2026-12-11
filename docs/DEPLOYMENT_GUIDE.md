# Deployment Guide

## Contents

1. [Enable MCP in Kiteworks](#1-enable-mcp-in-kiteworks)
2. [Optional: Register custom OAuth Application](#2-optional-register-custom-oauth-application)
3. [Prepare File Structure for Remote HTTPS Docker or Systemd deployment](#3-prepare-file-structure-for-remote-https-docker-or-systemd-deployment)
4. [Systemd Service (Linux)](#4-systemd-service-linux)
5. [Docker Compose](#5-docker-compose)

**Local STDIO** mode is designed for single-user deployments, able to upload / download files locally. For this mode it is sufficient to only enable MCP and configure scopes in the Kiteworks Admin console.

**Remote HTTPS** mode is designed for multi-user deployments where MCP clients (Claude Code, VS Code, etc.) connect to a centralized server.<br>
The remote MCP server does not have access to users' local files — uploads and downloads are not available in this mode.

---

## 1. Enable MCP in Kiteworks

This enables the built-in, PKCE-enforced public-client OAuth app "Kiteworks MCP" with configurable scopes. It is used by default by both Local STDIO and Remote HTTPS deployments of the Kiteworks MCP Server.

### Enable MCP

1. In the Kiteworks Admin console, navigate to **Application Setup → Clients and Plugins → MCP** (beside SFTP Settings)
2. Set the application to Enabled
3. For a Remote HTTPS MCP server, configure the Redirect URL: `https://<your-mcp-server>:<port>/oauth/callback`
4. Leave local mode enabled, which is the default. It permits the fixed local callback `http://localhost:9999/callback`, used by the Kiteworks MCP server running in Local STDIO mode. Turn it off only if you do not want users connecting from their own devices at all
5. Review the **scopes**, see below
6. Save

### Configure Scopes

Enabling the application turns on the scopes needed by the tools that ship enabled by
default. Grant the rest only if you want the tools they unlock.

| Resource | Scopes | Default | Enables |
|----------|--------|---------|---------|
| Files    | `CREATE`, `READ`, `UPDATE`, `DELETE` | Yes | File download, read, rename, move, copy, delete; `list_folder_or_file_activity` and `list_folder_or_file_access` (with Folders `READ`) |
| Folders  | `CREATE`, `READ`, `UPDATE`, `DELETE` | Yes | Folder browse, create, rename, move, delete; uploads; file requests; form creation; `list_folder_or_file_activity` and `list_folder_or_file_access` (with Files `READ`) |
| Uploads  | `CREATE` | Yes | File content for uploads, `create_file_from_content` and form creation (with Folders `CREATE`) |
| Search   | `READ` | Yes | `search_files_and_folders` |
| Users    | `READ` | Yes | Current user info, user lookup by email, LDAP search; `compose_email` and `create_form` (with their Mail or Folders scopes) |
| Mail     | `CREATE`, `READ`, `UPDATE` | Yes | Mail listing and counters; `compose_email`; `send_email`; `get_email_tracking`; `list_email_tracking` (with Shared Mailboxes `READ`) |
| Activities | `READ` | No | `list_my_activity` (with Users `READ`) |
| Shared Mailboxes | `READ` | No | `list_email_tracking`, which also needs Mail `READ` |
| Admin    | `READ` | No | `search_users`, `get_user`, `list_shared_mailboxes`, `search_audit_log`, and the read-only user profile tools (`list_user_profiles`, `get_user_profile`, `list_users_in_profile`, `check_user_profile_mapping`). With `compact=false`, `search_audit_log` puts email subjects, recipients, file names, host, user agent and client device of all users into the LLM context |
| Admin    | `CREATE` | No | `create_user`, `reset_user_totp`, `create_shared_mailbox` |
| Admin    | `UPDATE` | No | `update_user`, `assign_users_to_profile` |
| Admin    | `DELETE` | No | `delete_shared_mailbox` |
| Admin    | all (`*`) | No | `update_shared_mailbox_members`, which uses `PATCH`; the console grants that only with all Admin operations |
| Profiles | `CREATE` | No | `create_user_profile` |
| Risk Policies | `READ` | No | `list_risk_policies` |
| Tags     | `READ`, `CREATE` | No | Tag reference data for policies; `create_security_tag` |

Every Admin write tool also needs Admin `READ`, to name users and profiles in its confirmation prompt.
`request_file_upload` needs Folders `READ` as well as `CREATE`, to name the folder in its confirmation prompt.

A scope you do not grant disables only the tools that require it. The server starts
normally and hides them from `tools/list`, so removing `DELETE` from Files and Folders
is enough to take deletion off the table (it also removes `manage_folder_or_file_access`, which
needs every Files and Folders method because one tool adds, changes and removes access). Withholding Admin `CREATE` prevents new
accounts from being provisioned (and removes `reset_user_totp` and
`create_shared_mailbox`); `create_user` cannot create administrators in any case,
because the Kiteworks API ignores an admin role on that endpoint.

Cases where the scope is not the obvious one: uploads need Folders `CREATE` and
Uploads `CREATE` rather than Files `CREATE`; moving a file or folder needs `CREATE`
rather than `UPDATE`, because Kiteworks moves with a `POST`; and the user profile
tools other than `create_user_profile` use Admin scopes, because Kiteworks serves
them under `/rest/admin/profiles`.

After changing scopes in Kiteworks, users have to sign in again for them to apply.

### Re-authentication

A user idle for longer than the Kiteworks application's refresh token lifetime (7 days by
default, set per application in the Kiteworks Admin console), or whose sessions an
administrator revoked, has to sign in again; `KW_MCP_REFRESH_TOKEN_LIFETIME` only limits the
MCP server's own token and cannot extend the Kiteworks one.

### Sign-in confirmation

When an MCP client's redirect URI is not on the user's own machine (`localhost`, `127.0.0.1`
or `[::1]`), for example a web-hosted client, the user sees a page naming the site that
will get access after signing in to Kiteworks, and has to continue or cancel. Clients
with a loopback redirect URI, such as Claude Code, Cursor and VS Code, are not affected.
A sign-in opened at `/oauth/start` without a client must be finished in the same browser.

---

## 2. Optional: Register custom OAuth Application

No Kiteworks OAuth app registration is required by default. The MCP server uses a built-in, PKCE-enforced public-client OAuth app "Kiteworks MCP" with configurable scopes.

If you want to configure multiple Kiteworks MCP Servers that expose different tools — for example, one MCP Server exposing Kiteworks user management tools only, and another exposing end-user tools for file and folder management — you need to register a custom OAuth application in Kiteworks for each MCP server. Then configure each MCP server to use it by supplying the corresponding Client ID and Secret.

Create a custom OAuth application in the Kiteworks Admin Console:

1. Navigate to **Application Setup → Clients and Plugins → API**
2. Click **Create Custom Application**
3. Configure:
   - **Authorization Code Flow**: Enabled
   - **Refresh Token**: Enabled
   - **Redirect URI**: `https://<your-mcp-server>:<port>/oauth/callback`
4. Save the **Client Application ID** and **Client Secret Key**
5. Configure Scopes

---

## 3. Prepare File Structure for Remote HTTPS Docker or Systemd deployment

Regardless of deployment method (systemd or Docker), you need the same set of directories and secrets.

### 3.1 Create Directories

```bash
mkdir -p secrets data conf
chmod 700 secrets data conf
```

| Directory  | Purpose |
|------------|---------|
| `secrets/` | Cryptographic keys and TLS certificates |
| `data/`    | Persistent credential storage (read-write) |
| `conf/`    | Environment configuration file (read-only at runtime) |

### 3.2 Generate Secrets

| Secret | File | Requirement |
|---|---|---|
| JWT signing key | `token_sign.pem` | RSA, 4096 bits recommended (minimum 3072) |
| Confirmation signing key | `confirm_sign.key` | 32 random bytes, base64 |
| Encryption key | `encryption.key` | 32 random bytes, base64 |

```bash
umask 077
openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:4096 -out secrets/token_sign.pem
openssl rand -base64 32 > secrets/confirm_sign.key
openssl rand -base64 32 > secrets/encryption.key
```

On Windows without OpenSSL, generate each random secret in PowerShell:

```powershell
$b = New-Object byte[] 32
[System.Security.Cryptography.RandomNumberGenerator]::Create().GetBytes($b)
[Convert]::ToBase64String($b)
```

### 3.3 TLS Certificates

Place your TLS certificate and private key in the secrets directory:

```bash
cp /path/to/cert.pem secrets/tls_cert.pem
cp /path/to/key.pem  secrets/tls_key.pem
chmod 600 secrets/tls_*.pem
```

Use an RSA key (4096 bits recommended, minimum 3072) or an ECDSA P-384 key, with no ECDSA P-256 key anywhere in the chain. From March 15, 2027, Chrome warns on chains with a P-256 CA key. The same applies to your Kiteworks web UI certificate.

Generate the key and a certificate signing request (CSR) for your CA:

```bash
umask 077
openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:4096 -out secrets/tls_key.pem
openssl req -new -key secrets/tls_key.pem -subj "/CN=mcp.example.com" \
  -addext "subjectAltName=DNS:mcp.example.com" -out tls.csr
```

With certbot, use `--key-type rsa --rsa-key-size 4096` or `--key-type ecdsa --elliptic-curve secp384r1`.

To check a chain's key types (`id-ecPublicKey, 256 (bit)` on a CA entry means P-256):

```bash
openssl s_client -connect mcp.example.com:443 -showcerts </dev/null 2>/dev/null | grep -E '^ *[0-9]+ s:|a:PKEY'
```

> **Reverse proxy alternative:** If TLS is terminated by a reverse proxy, skip the TLS files and set `KW_MCP_TLS_DISABLED=true` in your `.env` (see [Reverse Proxy](#reverse-proxy)).

### 3.4 Post-Quantum Key Exchange

All connections use TLS 1.3 with hybrid post-quantum (ML-KEM) key exchange, also in FIPS 140-3 mode. `KW_MCP_TLS_PQC` sets the level for MCP clients, `KW_MCP_KITEWORKS_TLS_PQC` for connections to Kiteworks. Both default to `prefer`.

| Level | Key exchange |
|---|---|
| `compat` | Go's defaults, including plain P-256 and X25519 |
| `prefer` | ML-KEM hybrids, with P-384 as the only fallback |
| `require` | ML-KEM hybrids only |

The server logs the group negotiated with Kiteworks at startup, and with `KW_MCP_LOG_LEVEL=debug` the group of every connection. Before choosing `require`, check that clients, health checkers and Kiteworks show `post_quantum=true`.

---

## 4. Systemd Service (Linux)

### 4.1 Create Service User

```bash
sudo useradd -r -s /bin/false -d /home/mcp -m mcp
```

### 4.2 Install Binary and Files

```bash
sudo mkdir -p /home/mcp/kiteworks-mcp
sudo cp kiteworks-mcp /home/mcp/kiteworks-mcp/
sudo chmod 755 /home/mcp/kiteworks-mcp/kiteworks-mcp

# Copy prepared directories
sudo cp -r data secrets /home/mcp/kiteworks-mcp/

sudo chown -R mcp:mcp /home/mcp/kiteworks-mcp
```

### 4.3 Create .env

Create `/home/mcp/kiteworks-mcp/.env`:
```bash
KW_MCP_ADDRESS=:8443
KW_MCP_PUBLIC_URL=https://mcp.example.com:8443

KW_MCP_KITEWORKS_URL=https://kiteworks.example.com

# when using custom OAuth app
# KW_MCP_OAUTH_CLIENT_ID=<client-id>
# KW_MCP_OAUTH_CLIENT_SECRET=<client-secret>

KW_MCP_STORAGE_TYPE=volume
KW_MCP_STORAGE_PATH=/home/mcp/kiteworks-mcp/data

KW_MCP_TOKEN_SIGN_KEY_FILE=/home/mcp/kiteworks-mcp/secrets/token_sign.pem
KW_MCP_CONFIRM_SIGN_KEY_FILE=/home/mcp/kiteworks-mcp/secrets/confirm_sign.key
KW_MCP_ENCRYPTION_KEY_FILE=/home/mcp/kiteworks-mcp/secrets/encryption.key

KW_MCP_TLS_CERT=/home/mcp/kiteworks-mcp/secrets/tls_cert.pem
KW_MCP_TLS_KEY=/home/mcp/kiteworks-mcp/secrets/tls_key.pem
```

Set permissions:
```bash
sudo chown mcp:mcp /home/mcp/kiteworks-mcp/.env
sudo chmod 600 /home/mcp/kiteworks-mcp/.env
```


### 4.4 Install and Start Service

> **Privileged port:** If binding to a port below 1024 (e.g., `:443`), uncomment the `AmbientCapabilities` and `CapabilityBoundingSet` lines in the service file to grant `CAP_NET_BIND_SERVICE`.

```bash
sudo cp dist/systemd/kiteworks-mcp.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now kiteworks-mcp
```

### 4.5 Verify

```bash
sudo systemctl status kiteworks-mcp
sudo journalctl -u kiteworks-mcp -f
```

The service file ([`dist/systemd/kiteworks-mcp.service`](../dist/systemd/kiteworks-mcp.service)) includes hardening: `NoNewPrivileges`, `PrivateTmp`, `ProtectSystem=strict`, and restricted `ReadWritePaths`.

---

## 5. Docker Compose

### 5.1 Create .env

Create `conf/.env`:
```bash
KW_MCP_ADDRESS=:8080
KW_MCP_PUBLIC_URL=https://mcp.example.com:8080

KW_MCP_KITEWORKS_URL=https://kiteworks.example.com

# when using custom OAuth app
# KW_MCP_OAUTH_CLIENT_ID=<client-id>
# KW_MCP_OAUTH_CLIENT_SECRET=<client-secret>

KW_MCP_STORAGE_TYPE=volume
KW_MCP_STORAGE_PATH=/data/credentials

KW_MCP_TOKEN_SIGN_KEY_FILE=/run/secrets/token_sign_key
KW_MCP_CONFIRM_SIGN_KEY_FILE=/run/secrets/confirm_sign_key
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

### 5.2 Set Ownership

The container runs as UID/GID `2000`:

```bash
sudo chown -R 2000:2000 conf/ data/ secrets/
```

### 5.3 docker-compose.yml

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
      - "${KW_MCP_DIAGNOSTICS_PORT:-9080}:9080"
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
      - confirm_sign_key
      - encryption_key
      - tls_cert
      - tls_key
    # Secrets are mounted at /run/secrets/<name> inside the container:
    # ./secrets/token_sign.pem   → /run/secrets/token_sign_key    (KW_MCP_TOKEN_SIGN_KEY_FILE)
    # ./secrets/confirm_sign.key → /run/secrets/confirm_sign_key  (KW_MCP_CONFIRM_SIGN_KEY_FILE)
    # ./secrets/encryption.key   → /run/secrets/encryption_key    (KW_MCP_ENCRYPTION_KEY_FILE)
    # ./secrets/tls_cert.pem     → /run/secrets/tls_cert          (KW_MCP_TLS_CERT)
    # ./secrets/tls_key.pem      → /run/secrets/tls_key           (KW_MCP_TLS_KEY)

    healthcheck:
      # HTTPS (skip verification for internal loopback check):
      test: ["CMD", "wget", "--no-verbose", "--tries=1", "--spider", "--no-check-certificate", "https://localhost:9443/live"]
      # HTTP (when TLS is disabled behind reverse proxy):
      #test: ["CMD", "wget", "--no-verbose", "--tries=1", "--spider", "http://localhost:9080/live"]
      interval: 30s
      timeout: 3s
      start_period: 5s
      retries: 3

    networks:
      - mcp-network

secrets:
  token_sign_key:
    file: ./secrets/token_sign.pem
  confirm_sign_key:
    file: ./secrets/confirm_sign.key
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

### 5.4 Run and Verify

```bash
docker pull ghcr.io/kiteworks/kiteworks-mcp:latest
docker compose up -d
docker compose ps
# Verify liveness via the diagnostics port (default: 9080 plain HTTP, 9443 TLS)
curl http://localhost:9080/live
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

The proxy must pass `Cookie` and `Set-Cookie` headers through unchanged.

The proxy handles client TLS, so its certificate follows [3.3 TLS Certificates](#33-tls-certificates). The examples match the `prefer` level and need OpenSSL 3.5 or later.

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
    ssl_protocols TLSv1.3;
    ssl_ecdh_curve X25519MLKEM768:SecP384r1MLKEM1024:SecP256r1MLKEM768:secp384r1;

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
    SSLProtocol -all +TLSv1.3
    SSLOpenSSLConfCmd Groups X25519MLKEM768:SecP384r1MLKEM1024:SecP256r1MLKEM768:secp384r1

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
