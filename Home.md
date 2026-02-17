# AgentFlow

**Visual Organization Designer for OpenClaw Multi-Agent Systems**

AgentFlow is an open-source, browser-based tool for designing and managing multi-agent organizations on OpenClaw.

## Quick Links

- [Live Demo](https://frexida.github.io/agentflow/editor/)
- [GitHub Repository](https://github.com/Frexida/agentflow)
- [Architecture](Architecture)
- [Feature Requirements](Feature-Requirements)
- [Roadmap](Roadmap)
- [Business Model](Business-Model)

## What is AgentFlow?

AgentFlow provides a visual interface for:

1. **Designing** multi-agent team structures with drag-and-drop
2. **Exporting** OpenClaw-compatible configurations
3. **Monitoring** live agent status and communication (self-hosted version)

## Target Users

- OpenClaw users managing 3+ agents
- Teams building multi-agent AI systems
- Developers who prefer visual tools over config file editing

## Key Features

| Feature | GitHub Pages | Self-Hosted |
|---------|--------------|-------------|
| Visual org design | ✅ | ✅ |
| Config export | ✅ | ✅ |
| Template library | ✅ | ✅ |
| Live agent status | ❌ | ✅ |
| Message monitoring | ❌ | ✅ |
| Real-time updates | ❌ | ✅ |

## Getting Started

### Try Online
Visit [frexida.github.io/agentflow/editor/](https://frexida.github.io/agentflow/editor/)

### Self-Host with Docker
```bash
git clone https://github.com/Frexida/agentflow.git
cd agentflow
docker compose up -d
```

## License

MIT License - See [LICENSE](https://github.com/Frexida/agentflow/blob/main/LICENSE)
