# openHAB MCP Claude Connection Guide

## Installing the openHAB MCP Server

### Prerequisites

```bash
apt update && apt install -y git python3 python3-pip python3-venv
```

### Clone the Repository

```bash
git clone https://github.com/DrRSatzteil/openhab-mcp.git /opt/openhab-mcp
cd /opt/openhab-mcp
```

### Create Python Virtual Environment

```bash
python3 -m venv .
source bin/activate
pip install -e .
deactivate
```

### Configure Environment

Create the configuration file:

```bash
nano /opt/openhab-mcp/.env
```

Add the following content (adjust to your openHAB instance):

```env
OPENHAB_URL=http://192.168.0.196:8080
# Uncomment and set if openHAB requires authentication:
# OPENHAB_API_TOKEN=your_api_token_here
# Or basic auth:
# OPENHAB_USERNAME=admin
# OPENHAB_PASSWORD=yourpassword

# SSE transport settings
MCP_TRANSPORT=sse
MCP_PORT=8081
MCP_HOST=0.0.0.0
```

### Create systemd Service

```bash
nano /etc/systemd/system/openhab-mcp.service
```

```ini
[Unit]
Description=openHAB MCP Server
After=network.target

[Service]
Type=simple
User=root
WorkingDirectory=/opt/openhab-mcp
EnvironmentFile=/opt/openhab-mcp/.env
ExecStart=/opt/openhab-mcp/bin/python -m openhab_mcp
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
```

```bash
systemctl daemon-reload
systemctl enable --now openhab-mcp.service
systemctl status openhab-mcp.service
```

Verify the SSE endpoint is reachable:

```bash
curl -s http://localhost:8081/sse
```

---

## Adding the MCP Server to Claude Code

### Install Claude Code

You can install `Claude Code` with:

```
npm install -g mcp-remote
npm install -g @anthropic-ai/claude-code
```

Then you can login with:

```
claude
```

The browser will open → log in with your claude.ai account.

#### Adding the MCP Server to Claude Code on Windows

On Windows it could be that there are escaping problems. This command should work:

```
claude mcp add-json openhab-mcp '"{\"type\":\"stdio\",\"command\":\"mcp-remote\",\"args\":[\"http://192.168.0.196:8081/sse\",\"--allow-http\"]}"' --scope user
```

#### Adding the MCP Server to Claude Code on Linux

On Linux there should not be a escaping problem. You can run this command:

```
claude mcp add-json openhab-mcp '{"type":"stdio","command":"mcp-remote","args":["http://192.168.0.196:8081/sse","--allow-http"]}' --scope user
```

### Verifying if the MCP Server is added to Claude Code

Please make sure that you completely killed the process of `Claude Code` before starting it again.

```
claude mcp list
claude mcp get openhab-mcp
```
---

## Adding the MCP Server to Claude Desktop

Please make sure, that `mcp-remote` is installed:

```
npm install -g mcp-remote
```

### Adding the MCP Server to Claude Desktop on Windows

1. Download: Visit the official download page at [Claude.ai/download](https://claude.com/download).
2. Select a version: Click the button for Windows (or Windows ARM64 if you are using a system with an ARM processor).
3. Installation: Open the downloaded file (e.g., ClaudeSetup.exe or .msix) from your Downloads folder. Confirm the Windows security prompt to allow the installation wizard to make the changes.
4. Sign-in: After installation, the app will launch automatically, or you can find it in the Windows Start menu. Click "Get Started." You will be briefly redirected to your web browser for authentication, where you can sign in with your existing account (email or Google account).
5. Getting Started: Confirm your login in the browser and return to the app. Claude is now ready to use.

After that you have to make sure you kill the process of Claude Desktop. Only after a clean restarted the changes from the configuration is available.

Then you open this file in an editor:

```
C:\Users\<USERNAME>\AppData\Local\Packages\Claude_<CUSTOM_ID>\LocalCache\Roaming\Claude
```

Please notice, that `<USERNAME>` and `<CUSTOM_ID>` are different on each Windows computer!

The result could look like this:

```
{
  "mcpServers": {
    "openhab-mcp": {
      "command": "mcp-remote",
      "args": [
        "http://192.168.0.196:8081/sse",
        "--allow-http"
      ]
    }
  },
  "coworkUserFilesPath": "C:\\Users\\Admin\\Claude",
  "preferences": {
    "legacyQuickEntryEnabled": false,
    "coworkScheduledTasksEnabled": false,
    "coworkHipaaRestricted": false,
    "ccdScheduledTasksEnabled": true,
    "bypassPermissionsGateByAccount": {
      "857dd93c-a6d8-4ad9-893d-6a1bfd675b08": false
    },
    "coworkWebSearchEnabled": true,
    "coworkModelAutoFallbackByAccount": {
      "857dd93c-a6d8-4ad9-893d-6a1bfd675b08": true
    },
    "remoteToolsDeviceName": "desktop-cfc658v",
    "epitaxyPrefs": {
      "starred-local-code-sessions": [],
      "starred-cowork-sessions": [],
      "starred-session-groups": [],
      "dframe-local-slice": {
        "pinnedOrder": [],
        "customGroupAssignments": {},
        "customGroupOrder": {}
      },
      "starred-cowork-spaces": []
    }
  }
}
```

After saving this file you could start `Claude Desktop` and the `MCP Server` should be online.

### Adding the MCP Server to Claude Desktop on Linux

At first you have to make sure, that you install `Claude Desktop`. You can install it with:

```
# 1. Add the official Claude Code key and repository
sudo install -d -m 0755 /etc/apt/keyrings
curl -fsSL https://downloads.claude.ai/keys/claude-code.asc -o /etc/apt/keyrings/claude-code.asc
echo "deb [signed-by=/etc/apt/keyrings/claude-code.asc] https://downloads.claude.ai/claude-code/apt/stable stable main" | sudo tee /etc/apt/sources.list.d/claude-code.list

# 2. Update repositories and install Claude Code
sudo apt update
sudo apt install claude-code
```

And after that you have to edit the `claude_desktop_config.json` file. Please run `nano ~/.config/Claude/claude_desktop_config.json`. The result looks something like this:

```
{
  "preferences": {
    "coworkHipaaRestricted": false,
    "coworkWebSearchEnabled": true,
    "remoteToolsDeviceName": "hp-zbook-fury",
    "coworkModelAutoFallbackByAccount": {
      "857dd93c-a6d8-4ad9-893d-6a1bfd675b08": true
    },
    "coworkScheduledTasksEnabled": true,
    "ccdScheduledTasksEnabled": true,
    "epitaxyPrefs": {
      "starred-local-code-sessions": [],
      "starred-cowork-spaces": [],
      "starred-session-groups": [],
      "dframe-local-slice": {
        "pinnedOrder": [],
        "customGroupAssignments": {},
        "customGroupOrder": {}
      }
    },
    "bypassPermissionsGateByAccount": {
      "857dd93c-a6d8-4ad9-893d-6a1bfd675b08": false
    }
  },
  "coworkUserFilesPath": "/home/michael/Claude",
  "mcpServers": {
    "openhab-mcp": {
      "command": "mcp-remote",
      "args": [
        "http://192.168.0.196:8081/sse",
        "--allow-http"
      ]
    }
  }
}
```

After saving this file you could start `Claude Desktop` and the `MCP Server` should be online.

---
