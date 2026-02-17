# Architecture

## Overview

AgentFlow consists of two deployment modes:

```
┌─────────────────────────────────────────────────────────┐
│                    GitHub Pages Mode                      │
│  (Static hosting, design + export only)                   │
│                                                           │
│  Browser → AgentFlow UI → Export config.json              │
└─────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────┐
│                   Self-Hosted Mode                        │
│  (Full features, live monitoring)                         │
│                                                           │
│  Browser → AgentFlow UI ←WebSocket→ OpenClaw Gateway     │
│                              ↓                            │
│                    sessions.list, chat.history            │
└─────────────────────────────────────────────────────────┘
```

## Tech Stack

| Component | Technology |
|-----------|------------|
| Frontend | Astro + vanilla JS |
| Canvas | Drawflow (forked) |
| Layout | dagre (auto-layout) |
| Styling | CSS (no framework) |
| Build | Vite |
| Hosting | GitHub Pages / Docker |

## OpenClaw Gateway Integration

### Connection

```
Protocol: WebSocket
Endpoint: ws://127.0.0.1:18789
Auth: Bearer token (from gateway.auth.token)
```

### Connection Flow

```
1. Client opens WebSocket to ws://127.0.0.1:18789
2. Server sends: {type:"event", event:"connect.challenge", ...}
3. Client sends: {type:"req", id:"1", method:"connect", params:{
     role: "operator",
     auth: { token: "<gateway-token>" }
   }}
4. Server responds: {type:"res", id:"1", ok:true, payload:{type:"hello-ok"}}
5. Connection established, ready for RPC calls
```

### Frame Format

**Request:**
```json
{
  "type": "req",
  "id": "<unique-id>",
  "method": "<rpc-method>",
  "params": { ... }
}
```

**Response:**
```json
{
  "type": "res",
  "id": "<matching-id>",
  "ok": true,
  "payload": { ... }
}
```

**Event (server push):**
```json
{
  "type": "event",
  "event": "<event-name>",
  "payload": { ... }
}
```

### Available RPCs

| Method | Description | Use in AgentFlow |
|--------|-------------|------------------|
| `sessions.list` | List all sessions | Agent status display |
| `chat.history` | Get conversation history | Message history view |
| `chat.send` | Send message to session | Direct agent control |
| `chat.abort` | Abort running request | Cancel operations |
| `config.get` | Get current config | Import existing setup |
| `config.apply` | Apply new config | Live org changes |

### CORS Configuration

For self-hosted AgentFlow on a different port, add to `openclaw.json`:

```json
{
  "gateway": {
    "controlUi": {
      "allowedOrigins": ["http://localhost:3000"]
    }
  }
}
```

## Alternative: HTTP API

For simpler polling-based implementations:

```
POST http://localhost:18789/tools/invoke
Authorization: Bearer <token>

{
  "tool": "sessions_list",
  "args": { "messageLimit": 1 }
}
```

Available tools: `sessions_list`, `sessions_history`

Note: WebSocket is preferred for real-time features.

## File Structure

```
agentflow/
├── src/
│   ├── pages/
│   │   ├── index.astro      # Landing page
│   │   └── editor/
│   │       └── index.astro  # Main editor
│   ├── components/          # Astro components
│   └── styles/              # CSS
├── public/                  # Static assets
├── docs/                    # Documentation
└── docker-compose.yml       # Self-host config
```
