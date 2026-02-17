# Feature Requirements

## Current MVP (Implemented)

### Core Features
- ✅ Agent add/edit/delete
- ✅ Drag-and-drop canvas with auto-layout (dagre)
- ✅ Connection types: Command (🔴) / Communication (🔵) / Review (🟡)
- ✅ Group management with visual overlay
- ✅ Templates: Startup, Hierarchical, Flat
- ✅ OpenClaw config export
- ✅ Config import (visualize existing setups)
- ✅ Export preview modal with tabs
- ✅ Mobile responsive

### Agent Configuration
- Name, role, personality
- Model selection (Claude, GPT, Gemini, etc.)
- Tool profile (minimal / coding / messaging / full)
- System prompt
- Initial memory (MEMORY.md)

---

## Phase 2: Agent Communication Monitor

**Status:** In Development  
**Target:** Post-MVP  
**Constraint:** Self-hosted version only (requires localhost WebSocket)

### Requirements

```
Feature: Agent Communication Monitor v1.0

Input:
- Gateway URL (default: ws://127.0.0.1:18789)
- Authentication token

Display:
- Agent status on nodes: 🟢 active / ⚪ idle
- Last activity timestamp
- Connection health indicator

Interaction:
- Click node → show recent conversation (sessions_history)
- Real-time status updates via WebSocket

Future (v2):
- Message flow animation on connection lines
- Live message streaming display
- Direct message sending from UI
```

### Technical Implementation

```javascript
// WebSocket connection
const ws = new WebSocket('ws://127.0.0.1:18789');

// Authentication
ws.send(JSON.stringify({
  type: 'req',
  id: '1',
  method: 'connect',
  params: {
    role: 'operator',
    auth: { token: USER_TOKEN }
  }
}));

// Get sessions
ws.send(JSON.stringify({
  type: 'req',
  id: '2',
  method: 'sessions.list',
  params: {}
}));
```

### Priority Tiers

| Tier | Feature | Cost | Differentiation |
|------|---------|------|-----------------|
| 1 | Agent status display | Low | High |
| 2 | Live org changes | Medium | Medium |
| 3 | Message sending | Low | Low |
| 4 | Communication logs | High | Low |

**Decision (2026-02-17):** Implement Tier 1 first, evaluate user feedback before Tier 2+.

---

## Phase 3: Advanced Features (Future)

### Potential Features
- [ ] Workflow automation (n8n-style triggers)
- [ ] Permission/access control visualization
- [ ] Cost tracking per agent
- [ ] Performance metrics dashboard
- [ ] Multi-organization management

### Not Planned
- ❌ Electron desktop app (Web UI is sufficient)
- ❌ Mobile native app
- ❌ Built-in LLM (relies on OpenClaw)

---

## Design Principles

1. **OSS-first**: Core features always open source
2. **Self-host friendly**: No vendor lock-in
3. **OpenClaw native**: Deep integration, not generic
4. **Visual-first**: If it can be shown, don't make users type it
5. **Incremental value**: Each feature stands alone
