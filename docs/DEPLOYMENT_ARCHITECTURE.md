# Deployment Architecture

Infrastructure overview for administrators planning a Kiteworks MCP Server deployment.

**Mode**: Remote HTTPS with OAuth 2.1

**Role**: Proxy between MCP clients (Claude Code, VS Code, etc.) and Kiteworks API

---

## Security Architecture

### Authentication Flow

```
┌─────────────┐         ┌──────────────┐         ┌─────────────┐
│   Client    │         │  MCP Server  │         │  Kiteworks  │
│ (3rd Party) │         │   (Proxy)    │         │    (IdP)    │
└──────┬──────┘         └──────┬───────┘         └──────┬──────┘
       │                       │                        │
       │ 1. OAuth start        │                        │
       ├──────────────────────>│                        │
       │                       │ 2. Redirect to IdP     │
       │                       ├───────────────────────>│
       │                       │                        │
       │                       │ 3. User authenticates  │
       │                       │<───────────────────────┤
       │                       │                        │
       │                       │ 4. Get OAuth tokens    │
       │                       │<───────────────────────┤
       │                       │                        │
       │ 5. JWT session token  │ (Store encrypted)      │
       │<──────────────────────┤                        │
       │                       │                        │
       │ 6. MCP request        │                        │
       │  + JWT session token  │                        │
       ├──────────────────────>│                        │
       │                       │ 7. Validate JWT        │
       │                       │ (refresh if needed)    │
       │                       │                        │
       │                       │ 8. API request         │
       │                       │  + OAuth access token  │
       │                       ├───────────────────────>│
       │                       │                        │
       │                       │ 9. API response        │
       │                       │<───────────────────────┤
       │ 10. MCP response      │
       │<──────────────────────┤
```

### What's Stored

| Location | Data | Details |
|----------|------|---------|
| **Client** | JWT session token | Signed with RS256, contains user ID and scopes |
| **Server disk** | User credentials (encrypted) | User info, JWT Access token (~24h), JWT refresh token (~90d, single-use), Kiteworks access and refresh tokens |
| **Server memory** | Active sessions, RSA signing key | Loaded from PEM file at startup |

No Kiteworks credentials are ever sent to MCP clients.

---

## Server Requirements

- **OS**: Linux (recommended), macOS, or Windows
- **RAM**: 512MB minimum
- **Disk**: 50MB for binary + ~15KB per user credential file
- **CPU**: Low (mostly I/O bound)

**Capacity estimates**: 1GB RAM ≈ 10,000 concurrent users · 7GB disk ≈ 500,000 credential files

---

## Network Requirements

### Ports

| Port | Protocol | Direction | Purpose |
|------|----------|-----------|---------|
| 443 | HTTPS | Inbound | MCP clients → Reverse proxy → MCP Server |
| 8443 | HTTPS | Internal/Inbound | Direct TLS on MCP Server (no reverse proxy) |
| 8080 | HTTP | Internal | Reverse proxy → MCP Server (TLS disabled) |
| 8443 | HTTP | Internal | Reverse proxy → MCP Server (TLS enabled) |
| 443 | HTTPS | Outbound | MCP Server → Kiteworks API |

### Connections

```
                     With reverse proxy (recommended):
MCP Clients ──HTTPS :443──▶ [Reverse Proxy] ──HTTP──▶ [MCP Server :8080]
                     Or:
MCP Clients ──HTTPS :443──▶ [Reverse Proxy] ──HTTPS──▶ [MCP Server :8443]

                     Without reverse proxy:
MCP Clients ──HTTPS :8443──▶ [MCP Server :8443]

                     Outbound:
                             [MCP Server] ──HTTPS :443──▶ Kiteworks API
```

### Firewall Rules

| Rule | From | To | Port |
|------|------|----|------|
| Allow inbound | MCP clients | Reverse proxy | 443 |
| Allow internal | Reverse proxy | MCP Server | 8080 or 8443 |
| Block external | External | MCP Server | 8080 or 8443 |
| Allow outbound | MCP Server | Kiteworks instance | 443 |

Without a reverse proxy, allow inbound to MCP Server on port 443 or 8443 instead.

---

## Folder Structure

```
kiteworks-mcp/
├── kiteworks-mcp          # Binary
├── .env (or conf/.env)    # Configuration (chmod 600)
├── secrets/
│   ├── token_sign.pem     # RSA JWT signing key (chmod 600)
│   ├── confirm_sign.key   # Confirmation token signing key (chmod 600)
│   ├── encryption.key     # AES-256 encryption key (chmod 600)
│   ├── tls_cert.pem       # TLS certificate (chmod 600)
│   └── tls_key.pem        # TLS private key (chmod 600)
└── data/
    └── credentials/       # Encrypted user credential files (chmod 700)
        ├── <user-hash>.enc
        └── ...
```

| Directory | Contents | Permissions | Sensitive |
|-----------|----------|-------------|-----------|
| `secrets/` | Cryptographic keys, TLS certificates | `700` (dir), `600` (files) | Yes — never expose |
| `data/credentials/` | AES-256-GCM encrypted OAuth tokens per user | `700` | Yes — back up regularly |
| `conf/.env` | Server configuration, OAuth client secret | `600` | Yes — contains secrets |

Docker deployments use the same structure mapped to container volumes. Secrets are mounted at `/run/secrets/` via Docker secrets.
