# Quick Start Guide for macOS Users

This guide walks you through setting up the Kiteworks MCP Server on macOS.

## Download

Download the latest darwin-based Kiteworks MCP server binary for macOS from the official release. Official builds are code-signed for your security.

## Before You Start: Make Sure the MCP Application Is Enabled

The server authenticates through a built-in **Kiteworks MCP** OAuth application, so
there is nothing to register and no client ID or secret to copy. The application is
**disabled by default**, so ask a Kiteworks administrator to enable it under
**Application Setup → Clients and Plugins → MCP** (Kiteworks 9.5 or later).

**Local mode** is what lets the STDIO server on your machine complete the login, using
the callback `http://localhost:9999/callback`. It is enabled by default, so nothing else
is needed here unless your administrator has deliberately turned it off.

The scopes granted to the application determine which tools you see:
[Configure Scopes](DEPLOYMENT_GUIDE.md#configure-scopes).

On Kiteworks versions before 9.5 there is no MCP settings page. Use a custom OAuth
application instead, as described under
[OAuth Application Setup](#oauth-application-setup-optional-for-a-custom-oauth-app).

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
- Approve a folder for file transfers: `--allow-dir ~/Documents` (repeat for more; defaults to the working directory)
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

If you're building the MCP server from source instead of using official builds, you'll need to complete a one-time OAuth login. By default this uses a built-in public-client OAuth app and needs no setup — the steps below are only needed if you want to register and use your own custom OAuth application.

### OAuth Application Setup (optional, for a custom OAuth app)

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

Optional — grant these only for the corresponding tools:
- Admin: `READ` — admin user tools, shared mailboxes, admin activity log, `list_user_profiles`
- Admin: `CREATE` — `create_user` only, which also needs Admin `READ`
- Profiles: `CREATE` — the remaining profile tools, including the read-only ones
  (`get_profile`, `list_profile_users`, `get_profile_eligibility`), which the
  Kiteworks API gates on this scope
- RiskPolicies: `CREATE`, `READ`, `UPDATE`, `DELETE` — risk policy tools; `READ` also
  covers Secure Data Forms
- Tags: `READ` (policies reference tags to resolve names to IDs), plus `CREATE` for
  the `create_tag` tool

A scope you don't grant disables only the tools that need it; the server still starts.

Save your `Client Application ID` and `Client Secret Key`:

<img src="img/app_credentials.png" alt="Application Credentials" width="800"/>

Verify the application appears in your applications list:

<img src="img/app_created.png" alt="Application Created" width="800"/>

### Login Command

After building the binary, run the login command to authenticate:

```bash
./kiteworks-mcp login https://your.kiteworks.domain
```

Your browser will open automatically for Kiteworks authentication using the built-in public-client OAuth app, then you can proceed with the MCP client configuration steps above.

To use a custom OAuth application (set up above) instead, pass `--oauth-client-id`:

```bash
./kiteworks-mcp login --oauth-client-id your-client-id https://your.kiteworks.domain
```

You'll then be prompted to enter your OAuth Client Secret (or pass it directly with `--oauth-client-secret`).

By default the token is not persisted, so `kiteworks-mcp start` runs a quick OAuth flow each launch. In a trusted environment, add `--persist-token` to cache the refresh token and skip the prompt on restarts:

```bash
./kiteworks-mcp login --persist-token https://your.kiteworks.domain
```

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
