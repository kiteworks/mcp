# Quick Start Guide for macOS Users

This guide walks you through setting up the Kiteworks MCP Server on macOS.

## Download

Download the latest darwin-based Kiteworks MCP server binary for macOS from the official release. Official builds are code-signed for your security.

## MCP Client Configuration

Use the Kiteworks MCP Server with any compatible MCP client. This guide covers:
- Claude Desktop
- Claude Code with AWS Bedrock

**⚠️ LLM Integration Disclaimer**

Customers are responsible for selecting and configuring their MCP Client and LLM. Ensure your chosen LLM aligns with your organization's compliance policies, security requirements, and data handling guidelines. Different LLM providers offer varying levels of data privacy and security.

### Claude Desktop Configuration

**Prerequisites:** Claude Desktop installed

> **Note:** Claude Desktop uses Anthropic's public LLMs. Verify this aligns with your organization's policies.

Open Claude Desktop settings and click "Edit Config":

<img src="img/claude_desktop_settings.png" alt="Claude Desktop Settings" width="800"/>

Add to your configuration:

```json
{
  "mcpServers": {
    "kiteworks": {
      "command": "/path/to/kiteworks-mcp",
      "args": ["start", "https://your.kiteworks.domain"]
    }
  }
}
```

**First Use Authentication**: On first use, your browser will open automatically to authenticate with your Kiteworks instance.

<img src="img/grant_access.png" alt="Grant Access" width="800"/>

**Optional flags:**
- Enable absolute paths: `--insecure-absolute-paths`
- Custom CA certificate: `--ca-cert /path/to/ca_chain.pem`
- Enable move/delete tools: `--enable-destructive-tools` (disabled by default)

**Important:** Restart Claude Desktop after configuration changes.

Verify the server is running and test it:

<img src="img/claude_desktop_running.png" alt="Claude Desktop Running" width="800"/>

<img src="img/claude_desktop_success.png" alt="Claude Desktop Success" width="800"/>


### Claude Code with AWS Bedrock

**Prerequisites:**
- AWS CLI installed
- Claude Code installed and authenticated
- AWS Bedrock access enabled

**Configure AWS Bedrock:**
```bash
export CLAUDE_CODE_USE_BEDROCK=1
export AWS_REGION=<YOUR_AWS_REGION>
export ANTHROPIC_MODEL=<CLAUDE_SONNET_MODEL_ID>
export ANTHROPIC_SMALL_FAST_MODEL=<CLAUDE_HAIKU_MODEL_ID>
export AWS_PROFILE=<AWS_PROFILE>
```

**Add Kiteworks MCP Server:**
```bash
claude mcp add --transport stdio kiteworks /path/to/kiteworks-mcp start https://your.kiteworks.domain
```

**Test the connection:**

<img src="img/claude_mcp_success.png" alt="Claude MCP Success" width="800"/>

<img src="img/claude_status.png" alt="Claude Status" width="800"/>

## Building from Source

If you're building the MCP server from source instead of using official builds, you'll need to complete a one-time OAuth login.

### OAuth Application Setup

Create a custom OAuth application in your Admin Console (Application Setup → Clients and Plugins → API):

<img src="img/adm_console.png" alt="Admin Console" width="800"/>

**Required Configuration:**
- Redirect URI: `http://localhost:9999/callback`
- `Authorization Code` flow: enabled
- `Refresh Token`: enabled

<img src="img/custom_app.png" alt="Custom Application" width="800"/>

**Required Scopes:**
- Files: `CREATE`, `READ`, `UPDATE`, `DELETE`
- Folders: `CREATE`, `READ`, `UPDATE`, `DELETE`
- Search: `READ`
- Users: `READ`

Save your `Client Application ID` and `Client Secret Key`:

<img src="img/app_credentials.png" alt="Application Credentials" width="800"/>

Verify the application appears in your applications list:

<img src="img/app_created.png" alt="Application Created" width="800"/>

### Login Command

After building the binary, run the login command to authenticate:

```bash
./kiteworks-mcp login https://your.kiteworks.domain
```

During login, you'll be prompted to enter your OAuth Client ID and Client Secret. Your browser will open automatically for Kiteworks authentication, then you can proceed with the MCP client configuration steps above.

## Testing with MCP Inspector

MCP Inspector helps validate server functionality. Requires Node.js v18+.

Start the inspector:

```bash
npx @modelcontextprotocol/inspector
```

Configure the connection:
- Transport Type: `STDIO`
- Command: `/path/to/kiteworks-mcp`
- Arguments: `start https://your.kiteworks.domain`

Click **Connect** to access available tools and resources:

<img src="img/mcp_inspector.png" alt="MCP Inspector" width="800"/>
