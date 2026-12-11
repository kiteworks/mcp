# Environment File Configuration

The Kiteworks MCP Server supports running as a service in Remote HTTPS mode, using the **serve** command. In this mode, configuration is read from `.env` file.<br>
Supports Docker, systemd, or standalone deployment.

## Non-Exported Variables

Unlike some `.env` implementations, this system **does not export variables to the process environment**. Variables are read directly from the file into an internal map, which provides better isolation and prevents accidental credential leaks to child processes.

## File Location and Loading Priority

The server searches for `.env` file in the following order:

1. Custom path specified in `KW_MCP_ENV_FILE` environment variable
2. `.env` in the current directory

Environment variables are loaded in this priority order (highest to lowest):

1. **`.env` file variables** - If a variable exists in the `.env` file, it takes precedence
2. **System environment variables** - Only used as fallback for variables NOT present in `.env` file

**Important:** `.env` file variables CANNOT be overridden by system environment variables. If a value is set in the `.env` file, that value will always be used, regardless of any environment variable with the same name.

## File Permission Validation

For security, the `.env` file **must have restricted permissions**. If the file has world-readable or group-readable permissions, the server will refuse to load it and return an error.

**Note:** On Windows, the permission validation is advisory. Ensure you follow proper access control practices using Windows ACLs.

### Linux / macOS
```bash
chmod 600 .env
```

### Windows

```powershell
# Remove inheritance and grant read/write to current user
icacls .env /inheritance:r /grant:r "%USERNAME%:(R,W)"
```

## Configuration Reference

All variables use the `KW_MCP_` prefix. Sensitive values that support a `_FILE` suffix (noted below) can be loaded from a file instead of being set inline — the server reads the file contents at startup.

---

| **Meta** | Default | Description |
|---|---|---|
| `KW_MCP_ENV_FILE` | — | Custom path to the `.env` file. Overrides the default search. |

| **MCP Server** | Default | Description |
|---|---|---|
| `KW_MCP_ADDRESS` | `:8443` | Listen address (e.g. `:8080`, `0.0.0.0:443`). |
| `KW_MCP_PUBLIC_URL` | — | **Required.** Public HTTPS URL for OAuth callbacks. Must use `https://`. |

| **TLS** | Default | Description |
|---|---|---|
| `KW_MCP_TLS_DISABLED` | `false` | Disable TLS. **Only** when behind a TLS-terminating reverse proxy. |
| `KW_MCP_TLS_CERT` | — | Path to TLS certificate PEM file. |
| `KW_MCP_TLS_KEY` | — | Path to TLS private key PEM file. |
| `KW_MCP_TLS_PQC` | `prefer` | Post-quantum key exchange for MCP clients: `compat`, `prefer` or `require`. See [Post-Quantum Key Exchange](DEPLOYMENT_GUIDE.md#34-post-quantum-key-exchange). |
| `KW_MCP_KITEWORKS_TLS_PQC` | `prefer` | The same, for connections to Kiteworks. |

| **Diagnostics Server** | Default | Description |
|---|---|---|
| `KW_MCP_DIAGNOSTICS_ADDRESS` | `:9080` (plain) / `:9443` (TLS) | Listen address for the diagnostics server serving `/live`, `/ready`, `/startup`, and `/metrics`. Runs on a separate port from the main MCP/OAuth server. |

| **Reverse Proxy** | Default | Description |
|---|---|---|
| `KW_MCP_PROXY_ENABLED` | `false` | Trust `X-Forwarded-For` headers from trusted sources. |
| `KW_MCP_PROXY_TRUSTED_IPS` | — | Comma-separated trusted proxy IPs/CIDRs (e.g. `10.0.0.0/8,172.16.0.0/12`). |

| **Kiteworks OAuth** | Default | Description |
|---|---|---|
| `KW_MCP_KITEWORKS_URL` | — | **Required.** Kiteworks instance URL (e.g. `https://acme.kiteworks.com`). |
| `KW_MCP_OAUTH_CLIENT_ID` | — | **Required.** OAuth application client ID. |
| `KW_MCP_OAUTH_CLIENT_SECRET` | — | **Required.** OAuth application client secret. |
| `KW_MCP_OAUTH_CALLBACK_PATH` | `/oauth/callback` | OAuth redirect path. |
| `KW_MCP_OAUTH_STATE_TTL` | `5m` | OAuth state token time-to-live. |

| **MCP JWT Token Security** | Default | Description |
|---|---|---|
| `KW_MCP_TOKEN_SIGN_KEY_FILE` | — | **Required.** Path to RSA private key PEM for JWT signing (RS256). See [Generate Secrets](DEPLOYMENT_GUIDE.md#32-generate-secrets) for the required size and command. |
| `KW_MCP_ACCESS_TOKEN_LIFETIME` | `24h` | Access token lifetime. Range: `1h` – `168h` (7 days). |
| `KW_MCP_REFRESH_TOKEN_LIFETIME` | `2160h` (90d) | Refresh token lifetime. Range: `24h` – `8760h` (365 days). Forces re-authentication on expiry. |
| `KW_MCP_TOKEN_CLOCK_SKEW` | `5m` | Clock skew tolerance for token validation. Range: `1s` – `15m`. |
| `KW_MCP_REFRESH_TOKEN_GRACE_PERIOD` | `15m` | Grace period allowing retries with a used refresh token. Range: `1m` – `1h`. |
| `KW_MCP_CONFIRM_SIGN_KEY_FILE` | — | Path to a base64 secret (≥ 32 bytes) signing destructive-tool confirmation tokens. Generate with `openssl rand -base64 32 > confirm_sign.key`. Must be identical across replicas. If unset, the JWT signing key is reused and rotating it invalidates outstanding confirmations. |

| **Credentials Storage** | Default | Description |
|---|---|---|
| `KW_MCP_STORAGE_TYPE` | — | Required: `volume`. Remote MCP fails to start with any other value. |
| `KW_MCP_STORAGE_PATH` | `/data/credentials` | Directory for encrypted credential files (volume mode only). |
| `KW_MCP_ENCRYPTION_KEY` | — | Base64-encoded 32-byte key for credential encryption. Generate with `openssl rand -base64 32`. Supports `_FILE` suffix. |
| `KW_MCP_ENCRYPTION_KEY_FILE` | — | Path to a file containing the base64-encoded encryption key. Used instead of `KW_MCP_ENCRYPTION_KEY`. |

| **Logging** | Default | Description |
|---|---|---|
| `KW_MCP_LOG_LEVEL` | `info` | Log level: `debug`, `info`, `warn`, `error`. |
| `KW_MCP_LOG_FORMAT` | `text` | Log format: `text` or `json`. Timestamps are automatically suppressed under systemd. |

The STDIO message trace, `KW_MCP_STDIO_TRACE`, is not read from this file; see [Message Trace](../README.md#message-trace).

| **MCP Tools** | Default | Description |
|---|---|---|
| `KW_MCP_DISABLE_DESTRUCTIVE_TOOLS` | `false` | When `true`, tools that can delete or move data, send email with your files or messages, change access or run admin actions (such as `delete_file`, `move_folder`, `create_shared_mailbox`, `assign_users_to_profile`) are not registered. |
| `KW_MCP_ENABLED_TOOLS` | — | Comma-separated allowlist of tool names to register. Empty or unset means all tools are enabled. A tool must pass both this check and `DISABLE_DESTRUCTIVE_TOOLS`. See [Available Tools](AVAILABLE_TOOLS.md) for valid names. |

| **CORS** | Default | Description |
|---|---|---|
| `KW_MCP_CORS_ALLOWED_ORIGINS` | `*` | Comma-separated list of allowed origins. |

| **Rate Limiting** | Default | Description |
|---|---|---|
| `KW_MCP_RATE_LIMIT_GLOBAL` | `100` | Max requests/second globally. Applied before authentication, so it covers every endpoint. |
| `KW_MCP_RATE_LIMIT_PER_IP` | `30` | Max requests/second per client IP, before authentication — this is what meters rejected bearer tokens, discovery and 404s. Keep above `PER_USER`: one IP can front many users behind NAT. |
| `KW_MCP_RATE_LIMIT_PER_USER` | `10` | Max requests/second per user. Applied after authentication. |
| `KW_MCP_RATE_LIMIT_PER_CLIENT` | `5` | Max requests/second per OAuth client (registration/installation). Applied after authentication. |

| **Timeouts** | Default | Description |
|---|---|---|
| `KW_MCP_SESSION_TIMEOUT` | `24h` | Idle session timeout before the user must re-authenticate. |
| `KW_MCP_READ_TIMEOUT` | `30s` | HTTP read timeout. |
| `KW_MCP_WRITE_TIMEOUT` | `30s` | HTTP write timeout. |
| `KW_MCP_IDLE_TIMEOUT` | `90s` | HTTP idle connection timeout. |

### Traffic Capture (debugging only)

> **⚠️ Disable in production.** Captured files may contain sensitive data.

| Variable | Default | Description |
|---|---|---|
| `KW_MCP_TRAFFIC_CAPTURE_ENABLED` | `false` | Enable traffic capture. |
| `KW_MCP_TRAFFIC_CAPTURE_DIR` | `./traffic_captures` | Output directory for capture files. |
| `KW_MCP_TRAFFIC_CAPTURE_MAX_BODY_SIZE` | `1048576` | Max body size to capture (bytes). |
| `KW_MCP_TRAFFIC_CAPTURE_TYPES` | `oauth,mcp` | Comma-separated capture types: `oauth`, `mcp`, `all`. |
