# Claude Code Quick Start Guide & Remote HTTPS mode

This guide will help you connect Claude Code to your Kiteworks MCP Server, running in Remote HTTPS mode.

## Prerequisites

1. **Kiteworks Instance**: Access to a Kiteworks instance
2. **MCP Enabled in Kiteworks**: A Kiteworks administrator has enabled the built-in **Kiteworks MCP** application
3. **MCP Server**: Kiteworks MCP Server installed and running in Remote HTTPS mode
4. **Claude Code**: Claude Code installed

## Step 1: Enable MCP in Kiteworks

1. In the Kiteworks Admin console, navigate to **Application Setup → Clients and Plugins → MCP** (beside SFTP Settings)
2. Set the application to Enabled
3. Configure the Redirect URL: `https://your-mcp-server.example.com/oauth/callback`
4. Review the **scopes** — they determine which tools the server exposes. See [Configure Scopes](DEPLOYMENT_GUIDE.md#configure-scopes) for what each scope enables
5. Save

Local mode can stay enabled, which is the default. It only permits the local callback used by Local STDIO clients and does not affect this Remote HTTPS setup.

## Step 2: Optional — Register a custom OAuth Application

Skip this step unless you run several Kiteworks MCP Servers that must expose different tool sets — for example, one server with user management tools only and another with end-user file and folder tools. In that case, register a custom OAuth application per server and configure each server with its own Client ID and Secret.

In the Kiteworks Admin Console:

1. Navigate to **Application Setup → Clients and Plugins → API**
2. Click **Create Custom Application**
3. Configure the following:
   - **Authorization Code Flow**: Enabled
   - **Refresh Token**: Enabled
   - **Redirect URI**: `https://your-mcp-server.example.com/oauth/callback`
   - **Scopes**: Files (CREATE, READ, UPDATE, DELETE), Folders (CREATE, READ, UPDATE, DELETE), Uploads (CREATE), Search (READ), Users (READ), Mail (CREATE, READ, UPDATE)
   - **Optional scopes**: Admin (READ) for the read-only admin user, shared mailbox, audit log and user profile tools, plus Admin (CREATE, UPDATE, DELETE) for the admin write tools and all Admin operations for `update_shared_mailbox_members`; Profiles (CREATE) for `create_user_profile`; Risk Policies (READ) and Tags (READ, plus CREATE for `create_security_tag`) for the risk policy and tag tools; Shared Mailboxes (READ) for `list_email_tracking`. See [Configure Scopes](DEPLOYMENT_GUIDE.md#configure-scopes) for what each scope enables.
4. Save the **Client Application ID** and **Client Secret Key**, then set them as `KW_MCP_OAUTH_CLIENT_ID` and `KW_MCP_OAUTH_CLIENT_SECRET` in Step 3

## Step 3: Configure MCP Server Environment Variables

### Generate Security Keys

Generate the required security keys (requirements in [Generate Secrets](DEPLOYMENT_GUIDE.md#32-generate-secrets)):

```bash
umask 077

# JWT signing key (RSA)
openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:4096 -out token_sign.pem

# Confirmation token signing key
openssl rand -base64 32 > confirm_sign.key

# Encryption key
openssl rand -base64 32
```

On Windows without OpenSSL, generate each random secret in PowerShell:

```powershell
$b = New-Object byte[] 32
[System.Security.Cryptography.RandomNumberGenerator]::Create().GetBytes($b)
[Convert]::ToBase64String($b)
```

### Create .env File

Create a `.env` file in your project directory:

```bash
# Server Configuration
KW_MCP_ADDRESS=:8080
KW_MCP_PUBLIC_URL=https://your-mcp-server.example.com

# TLS Configuration
KW_MCP_TLS_CERT=/path/to/cert.pem
KW_MCP_TLS_KEY=/path/to/key.pem

# Kiteworks Configuration
KW_MCP_KITEWORKS_URL=https://your.kiteworks.domain

# Only when using a custom OAuth application (from Step 2)
# KW_MCP_OAUTH_CLIENT_ID=your-client-id
# KW_MCP_OAUTH_CLIENT_SECRET=your-client-secret

# Token Security Configuration
# RSA private key for JWT signing (RS256)
KW_MCP_TOKEN_SIGN_KEY_FILE=/path/to/token_sign.pem
# Signing key for destructive-tool confirmation tokens (32-byte base64)
KW_MCP_CONFIRM_SIGN_KEY_FILE=/path/to/confirm_sign.key
# Access token lifetime (default: 24h)
KW_MCP_ACCESS_TOKEN_LIFETIME=24h
# Refresh token lifetime (default: 90d)
KW_MCP_REFRESH_TOKEN_LIFETIME=90d

# Storage Configuration
KW_MCP_STORAGE_TYPE=volume
KW_MCP_STORAGE_PATH=/data/credentials
KW_MCP_ENCRYPTION_KEY=your-generated-base64-key
```

**Important**: Set file permissions to protect sensitive data:
```bash
# Windows
icacls .env /inheritance:r /grant:r "%USERNAME%:F"

# Linux/macOS:
chmod 600 .env
```

## Step 4: Start the MCP Server

Start the MCP server:

```bash
# Windows
kiteworks-mcp.exe serve

# Linux/macOS
./kiteworks-mcp serve
```

The server will start and display:
```
INFO: Starting Kiteworks MCP HTTPS Server
INFO: Address: 0.0.0.0:8443
INFO: Public URL: https://your-mcp-server.example.com
```

## Step 5: Add MCP Server to Claude Code CLI

Add your Kiteworks MCP server using the Claude Code CLI:

```bash
claude mcp add --transport http kiteworks https://your-mcp-server.example.com/mcp
```

This command:
- Adds the Kiteworks MCP server to Claude Code
- Names it "kiteworks"
- Configures it to use HTTP transport (uses HTTPS if URL starts with https://)
- Points to your MCP server endpoint

## Step 6: Authenticate with Kiteworks

### Trust Custom TLS Certificates (if applicable)

If your MCP server uses a self-signed or custom TLS certificate, you need to add the Root CA certificate chain so it can be trusted:

```bash
# Windows:
$env:NODE_EXTRA_CA_CERTS="ca_chain.pem"

# Linux/macOS:
export NODE_EXTRA_CA_CERTS=ca_chain.pem
```

Replace `ca_chain.pem` with the path to your Root CA certificate chain file.

### Authenticate

1. **Run Claude Code** in the command line:
   ```bash
   claude
   ```
   
 2. **Open MCP servers list** by typing:
   ```
   /mcp
   ```

3. **Select "kiteworks"** from the list

4. **Choose "Authenticate"**

5. This will trigger the OAuth flow:
   - Your browser will open automatically
   - Sign in to Kiteworks
   - Approve the connection
   - Return to Claude Code

6. **Done!** Claude Code is now connected

You should see:
- Connection successful message
- Kiteworks tools available in Claude Code

## Expected Flow

```
Claude Code → Discovery (GET /.well-known/openid-configuration)
        ↓
Claude Code → Registration (POST /oauth/register)
        ↓
Browser Opens → User signs in to Kiteworks
        ↓
Browser → Redirects back to Claude Code
        ↓
Claude Code → Token exchange (POST /oauth/token)
        ↓
Connected → MCP tools available
```

## Server Logs to Monitor

Successful connection shows:

```
level=INFO msg="Dynamic client registration successful" client_name="Claude Code (username)"
level=INFO msg="OAuth flow initiated (standard OAuth client)" using_kwapi_pkce=true
level=INFO msg="Token exchange successful with kwapi client"
level=INFO msg="Session linked to authenticated user"
level=INFO msg="OAuth Bearer token detected"
level=INFO msg="OAuth authentication successful"
level=INFO msg="Session authenticated, proceeding"
```

## Advanced Configuration

### Custom Port
```bash
kiteworks-mcp serve --port 9443
```

### Custom TLS Certificates
```bash
kiteworks-mcp serve --cert /path/to/cert.pem --key /path/to/key.pem
```

### Debug Logging
```bash
kiteworks-mcp serve --log-level debug
```

## Using Kiteworks with Claude Code

Once connected, you can ask Claude Code to:

- **List files**: "Show me the files in my Kiteworks root folder"
- **Upload files**: "Upload this file to my Kiteworks folder"
- **Download files**: "Download the latest report from Kiteworks"
- **Create folders**: "Create a new project folder in Kiteworks"
- **Rename files/folders**: "Rename this file to report_final.pdf"
- **Move files/folders**: "Move these files to the Archive folder"
- **Delete files/folders**: "Delete this old report" (single or multiple)
- **Search files**: "Find all PDF files in Kiteworks containing 'quarterly report'"

## Security Notes

### Authentication & Data Protection
- ✅ **OAuth 2.1 with PKCE and DCR**: Industry-standard secure authentication prevents code interception
- ✅ **Encrypted Storage**: All credentials encrypted at rest using AES-256-GCM (FIPS 140-3 compliant)
- ✅ **Secure Tokens**: Cryptographically signed JWT tokens with automatic rotation
- ✅ **TLS Required**: All connections encrypted with TLS 1.3+ and post-quantum hybrid ML-KEM key exchange
- ✅ **FIPS 140-3**: Full compliance when run with `GODEBUG=fips140=only`
- ✅ **Session Security**: Automatic session expiration and replay attack protection

### Access Controls
- ✅ **Multi-User Support**: Each user authenticates with their own Kiteworks account
- ✅ **Rate Limiting**: Built-in protection prevents abuse and resource exhaustion
- ✅ **Input Validation**: Comprehensive checks prevent path traversal and injection attacks
- ✅ **Secure Headers**: Industry-standard HTTP security headers (HSTS, CSP, X-Frame-Options)
- ✅ **CORS Protection**: Strict origin validation, wildcards not allowed

### Privacy Guarantee
**Your Kiteworks credentials are NEVER sent to Claude/Anthropic.** All authentication data remains securely stored on your MCP server:
- Each user authenticates with their own Kiteworks credentials
- OAuth tokens stored encrypted and never exposed to Claude Code
- User IDs hashed and masked in logs