# AgentFlow v2 Architecture

## Overview

v2 is a complete rewrite using Svelte Flow + Astro to address v1's limitations:
- editor.astro grew to 4000+ lines
- Custom implementations for 4-port nodes and smart routing
- No dashboard or management screens

## Tech Stack

| Category | Technology | Reason |
|----------|------------|--------|
| **Framework** | Astro + Svelte | Static deploy, Svelte integration |
| **Canvas** | Svelte Flow | 4-port nodes, smart routing, minimap built-in |
| **State** | nanostores | Astro recommended, lightweight |
| **Styling** | Tailwind CSS | Utility-first, v1 continuity |
| **UI Components** | Melt UI / Skeleton | Svelte native, accessible |

## Directory Structure

```
src/
├── components/
│   ├── canvas/           # Svelte Flow components
│   │   ├── AgentNode.svelte
│   │   ├── AgentEdge.svelte
│   │   └── Minimap.svelte
│   ├── chat/             # Chat UI
│   │   ├── ChatPanel.svelte
│   │   └── MessageBubble.svelte
│   ├── dashboard/        # Dashboard components
│   │   ├── OrgCard.svelte
│   │   ├── StatsBar.svelte
│   │   └── AgentTable.svelte
│   └── ui/               # Shared UI
│       ├── Button.svelte
│       ├── Modal.svelte
│       └── Sidebar.svelte
├── stores/               # State management (nanostores)
│   ├── org.ts            # Organization data
│   ├── gateway.ts        # Gateway connection
│   ├── canvas.ts         # Canvas state
│   └── chat.ts           # Chat state
├── lib/                  # Utilities
│   ├── gateway-client.ts # RPC/WebSocket client
│   ├── config-parser.ts  # OpenClaw config conversion
│   └── utils.ts
├── pages/                # Astro pages
│   ├── index.astro       # Dashboard
│   ├── editor/[id].astro # Canvas editor
│   └── settings.astro    # Settings
└── styles/
    └── tokens.css        # Design tokens
```

## Pages

### 1. Dashboard `/`
- Organization list with stats
- Agent table with status
- Token usage display
- Quick actions

### 2. Editor `/editor/[id]`
- Svelte Flow canvas
- Minimap
- Side panel (Properties / Chat / Timeline)
- Toolbar

### 3. Settings `/settings`
- Gateway connection
- Theme selection
- Export/Import

## Code Quality Rules

1. **1 component = 1 file, max 300 lines**
2. **Stores separated by feature** (org/gateway/canvas/chat)
3. **Business logic in lib/**
4. **Pages handle routing only, no logic**

## Milestones

| Phase | Duration | Deliverable |
|-------|----------|-------------|
| M1 | 3 days | Svelte Flow foundation |
| M2 | 2 days | Gateway integration |
| M3 | 3 days | Dashboard |
| M4 | 1 day | Settings |
| M5 | 2 days | Migration complete |

**Total: 2 weeks**

## Why These Choices?

### Svelte Flow over Drawflow
- ✅ 4-port nodes built-in (no custom implementation)
- ✅ Smart routing built-in (no pathfinding.js)
- ✅ Minimap, undo/redo included
- ✅ Better TypeScript support
- ✅ Active community

### nanostores over Svelte stores
- ✅ Framework agnostic (works with Astro islands)
- ✅ Tiny bundle size
- ✅ Simple API

### Astro (kept)
- ✅ Static deployment to GitHub Pages
- ✅ Svelte integration works
- ✅ No migration overhead
