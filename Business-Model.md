# Business Model

## Overview

AgentFlow follows an **Open Core + Hosted SaaS** model, similar to GitLab, Supabase, and PostHog.

```
┌─────────────────────────────────────────────────┐
│                   OSS (MIT)                      │
│  • Design + export features                      │
│  • Self-hostable                                 │
│  • Community-driven development                  │
└─────────────────────────────────────────────────┘
                      ↓
┌─────────────────────────────────────────────────┐
│                  SaaS (Paid)                     │
│  • Hosted infrastructure                         │
│  • Managed updates                               │
│  • Support SLA                                   │
│  • Team features                                 │
└─────────────────────────────────────────────────┘
```

---

## Why Open Source?

### Strategic Benefits
1. **Adoption**: No barrier to entry, maximum reach
2. **Trust**: Users can inspect code, no vendor lock-in
3. **Community**: Contributions, feedback, evangelism
4. **OpenClaw alignment**: OSS ecosystem expects OSS tools

### Risk: "Someone forks and competes"

**Reality:**
- At 0 users, no one will fork
- At 10K users, we have brand + community + velocity
- Code is commodity; execution is moat

**Mitigation:**
- Move fast (first-mover advantage)
- Build community relationships
- If needed later: relicense to BSL (Business Source License)

---

## Revenue Streams

### 1. SaaS Hosting (Primary)

| Tier | Price | Features |
|------|-------|----------|
| Free | $0 | GitHub Pages demo, design + export |
| Pro | $25/mo | Hosted instance, live monitoring, saved orgs |
| Team | $100/mo | Multi-user, collaboration, priority support |
| Enterprise | Custom | SSO, audit logs, dedicated instance |

### 2. Support & Consulting (Secondary)

- Custom integrations
- Training workshops
- Implementation support

### 3. Sponsorship (Early Stage)

- GitHub Sponsors for individuals
- Corporate sponsorship for roadmap influence

---

## Market Sizing

### TAM (Total Addressable Market)
- AI agent tooling market: $5B+ (rapidly growing)

### SAM (Serviceable Available Market)
- OpenClaw ecosystem: 200K+ GitHub stars
- Multi-agent users: ~20K (estimate)

### SOM (Serviceable Obtainable Market)
- Year 1 target: 1,000 users
- Year 1 revenue target: $50K ARR

---

## Competitive Landscape

| Tool | OpenClaw Integration | Visual Design | Live Monitoring |
|------|---------------------|---------------|-----------------|
| **AgentFlow** | ✅ Native | ✅ | ✅ (self-host) |
| Flowise | ❌ | ✅ | ❌ |
| LangFlow | ❌ | ✅ | ❌ |
| n8n | ❌ | ✅ | ✅ |

**Differentiation:** Only OpenClaw-native visual tool with live agent monitoring.

---

## Funding Strategy

### Pre-Seed Round (Target: March 2026)

**Ask:** $50K - $100K

**Use of Funds:**
- 70% Team (quit day jobs, hire designer)
- 20% Marketing (developer community outreach)
- 10% Infrastructure (hosting, tools)

**Milestone for Pitch:**
- 50+ GitHub Stars
- 10+ real users
- $100+ revenue
- Working demo

### Future Rounds
- Seed ($500K-1M): Scale SaaS, expand team
- Series A: Only if product-market fit is proven

---

## Key Metrics to Track

### Growth
- GitHub Stars (weekly)
- Unique visitors (daily)
- New users (weekly)
- Docker pulls (monthly)

### Engagement
- Sessions per user
- Orgs created per user
- Config exports per session
- Return rate (7-day, 30-day)

### Revenue
- MRR (Monthly Recurring Revenue)
- Conversion rate (free → paid)
- Churn rate
- LTV (Lifetime Value)

---

## Decision Log

| Date | Decision | Rationale |
|------|----------|-----------|
| 2026-02-17 | MIT License | OpenClaw ecosystem alignment, max adoption |
| 2026-02-17 | WebSocket over HTTP | Real-time UX is differentiator |
| 2026-02-17 | Self-host primary | SaaS = hosted self-host, same codebase |
| 2026-02-17 | No Electron | Web UI sufficient, reduce complexity |
