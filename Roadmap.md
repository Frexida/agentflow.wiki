# Roadmap

## Timeline Overview

```
2026-02-17  ████████████  MVP Complete + Marketing Launch
2026-02-20  ████          Weekend Checkpoint (Go/No-Go for pitch)
2026-02-27  ████████      Phase 2 Complete (Agent Monitor)
2026-03-XX  ████          Rocket Pitch (if checkpoint passed)
2026-04-XX  ████████████  SaaS Beta Launch
```

---

## Phase 1: MVP ✅ COMPLETE

**Timeline:** 2026-02-15 → 2026-02-17

### Deliverables
- [x] Visual org chart editor
- [x] Agent configuration (name, role, model, prompt)
- [x] Three connection types (command/comm/review)
- [x] Group management
- [x] Templates (startup/hierarchical/flat)
- [x] OpenClaw config export
- [x] Config import
- [x] Export preview modal
- [x] Mobile responsive
- [x] Full English localization
- [x] MIT license
- [x] GitHub Pages deployment
- [x] Docker self-host support

### Marketing
- [x] Dev.to article published
- [x] LinkedIn post
- [ ] OpenClaw Discord #self-promotion (2026-02-18, after mute expires)

---

## Checkpoint: 2026-02-20

**Purpose:** Go/No-Go decision for March Rocket Pitch

### Success Criteria

| Metric | Target | Status |
|--------|--------|--------|
| GitHub Stars | 20-30 | Tracking |
| Real Users | 3-5 | Tracking |
| Reactions (multi-platform) | 10+ | Tracking |
| Payment System | Ready | In Progress |

### Decision Tree
```
IF targets met:
  → Proceed to Rocket Pitch prep
  → Implement Phase 2 features
ELSE:
  → Postpone pitch to April+
  → Focus on product-market fit
```

---

## Phase 2: Agent Communication Monitor

**Timeline:** 2026-02-21 → 2026-02-27  
**Condition:** Checkpoint passed

### Deliverables
- [ ] Gateway connection UI (URL + token input)
- [ ] WebSocket RPC integration
- [ ] Agent status display (🟢 active / ⚪ idle)
- [ ] Click-to-view conversation history
- [ ] Connection health indicator

### Technical Stack
- WebSocket to OpenClaw Gateway (ws://127.0.0.1:18789)
- sessions.list, chat.history RPCs
- Self-hosted version only (CORS constraint)

---

## Phase 3: Rocket Pitch

**Timeline:** Early March 2026  
**Condition:** Checkpoint passed + Phase 2 demo ready

### Pitch Deck (7 slides)
1. Problem: OpenClaw is CLI-only
2. Market: 200K+ devs, zero GUI tools
3. Solution: Visual org designer
4. Timing: OpenClaw adoption wave
5. Traction: [Weekend numbers]
6. Team: Proven builders
7. Ask: $50K-100K pre-seed

### Minimum Requirements
- 50+ GitHub Stars
- 10+ real users
- $100+ revenue
- Perfect 5-minute demo

---

## Phase 4: SaaS Beta

**Timeline:** April 2026  
**Condition:** Funding secured OR organic growth

### Features
- Hosted AgentFlow instance
- User accounts
- Saved organizations
- Team collaboration
- Usage-based pricing

### Pricing Model (Draft)
- **Free**: Design + export (current GitHub Pages)
- **Pro ($25/mo)**: Hosted instance, live monitoring
- **Team ($100/mo)**: Multi-user, shared orgs

---

## Long-term Vision

**Goal:** Become the default GUI for OpenClaw multi-agent systems

```
Year 1: Establish OSS presence, 1000+ users
Year 2: SaaS revenue, enterprise features
Year 3: Platform ecosystem, integrations
```

### Moat Strategy
- Speed (first-mover in OpenClaw GUI)
- Community (OpenClaw ecosystem relationships)
- UX (make complex simple)
- Not: Patents, proprietary tech
