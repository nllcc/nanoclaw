# MiniMax API + MCP Web Search Setup

NanoClaw uses MiniMax as an Anthropic-compatible API proxy with MiniMax's MCP web search tool.

## How It Works

1. **API Proxy**: `ANTHROPIC_BASE_URL=https://api.minimax.io/anthropic` routes Claude SDK calls through MiniMax
2. **OneCLI Gateway**: Intercepts HTTPS traffic and injects the MiniMax API key from the `minimax` secret (hosted at `api.minimax.io`)
3. **MCP Web Search**: MiniMax's MCP server (`minimax-coding-plan-mcp`) runs inside the agent container via `uvx`, providing `web_search` and `understand_image` tools

## Changes Made

### 1. Dockerfile (`container/Dockerfile`)

Added `uvx` for running MCP servers:

```dockerfile
# Install system dependencies for Chromium and uvx (for MCP servers)
RUN apt-get update && apt-get install -y \
    ... \
    python3 \
    python3-pip \
    && rm -rf /var/lib/apt/lists/*

# Install uvx for running MCP servers (MiniMax web search, etc.)
RUN curl -LsSf https://astral.sh/uv/install.sh | sh && \
    cp /root/.local/bin/uvx /usr/local/bin/uvx && \
    cp /root/.local/bin/uv /usr/local/bin/uv && \
    chmod 755 /usr/local/bin/uvx /usr/local/bin/uv
ENV PATH="/usr/local/bin:$PATH"
```

### 2. Agent Runner (`container/agent-runner/src/index.ts`)

- Mounts host's `~/.claude/settings.json` into container (contains MiniMax API config)
- Adds MiniMax MCP server to the SDK's `mcpServers` config
- Adds `mcp__MiniMax__*` to `allowedTools`

Key additions:
```typescript
// Read MiniMax API key from host-mounted settings
const hostSettingsPath = '/home/node/.claude/settings.json';
let minimaxApiKey = '';
try {
  const hostSettings = JSON.parse(fs.readFileSync(hostSettingsPath, 'utf-8'));
  minimaxApiKey = hostSettings.env?.ANTHROPIC_AUTH_TOKEN || '';
} catch {}

// Add MiniMax MCP to mcpServers
mcpServers: {
  nanoclaw: { command: 'node', args: [mcpServerPath], env: {...} },
  ...(minimaxApiKey ? {
    MiniMax: {
      command: 'uvx',
      args: ['minimax-coding-plan-mcp', '-y'],
      env: { MINIMAX_API_KEY: minimaxApiKey, MINIMAX_API_HOST: 'https://api.minimax.io' },
    },
  } : {}),
}

// Add to allowedTools
allowedTools: [..., 'mcp__nanoclaw__*', 'mcp__MiniMax__*']
```

### 3. Container Runner (`src/container-runner.ts`)

Mounts host's Claude settings into container (read-only):

```typescript
const hostClaudeSettings = path.join(os.homedir(), '.claude', 'settings.json');
if (fs.existsSync(hostClaudeSettings)) {
  mounts.push({
    hostPath: hostClaudeSettings,
    containerPath: '/home/node/.claude/settings.json',
    readonly: true,
  });
}
```

### 4. Host Configuration

Host's `~/.claude/settings.json` contains:
```json
{
  "env": {
    "ANTHROPIC_BASE_URL": "https://api.minimax.io/anthropic",
    "ANTHROPIC_AUTH_TOKEN": "sk-cp-...",
    "ANTHROPIC_MODEL": "MiniMax-M2.7",
    ...
  }
}
```

### 5. OneCLI Secret

The `minimax` secret in OneCLI has:
- **Host pattern**: `api.minimax.io`
- **Type**: `anthropic`
- **Injection**: OneCLI's MITM proxy intercepts calls to `api.minimax.io` and injects the API key

## Data Flow

```
User Message → NanoClaw → Agent Container → Claude SDK
                                           ↓
                              OneCLI Gateway (MITM)
                                           ↓
                              MiniMax API (api.minimax.io/anthropic)
                                           ↓
                              MiniMax MCP Server (web_search tool)
```

## Verification

Check if MCP is running inside container:
```bash
docker exec <container-name> ps aux | grep minimax
```

Check OneCLI MITM logs:
```bash
docker logs onecli-app-1 --tail 20 | grep minimax
```

## Troubleshooting

**MCP not starting**: Ensure `uvx` is installed and accessible to the `node` user (not just root).

**API calls failing**: Verify OneCLI `minimax` secret exists and has correct host pattern.

**Tools not available**: Check `allowedTools` includes `mcp__MiniMax__*`.
