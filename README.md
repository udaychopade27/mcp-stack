# MCP Stack - Grafana Integration

AI-powered monitoring integration bringing Grafana capabilities to VS Code through the Model Context Protocol (MCP).

## 📚 Documentation Files

This directory contains comprehensive documentation for the MCP Grafana server:

| File | Purpose |
|------|---------|
| **[MCP_SERVER_GUIDE.md](MCP_SERVER_GUIDE.md)** | Complete usage guide (start here) |
| **[QUICK_START.md](QUICK_START.md)** | Quick reference commands |
| **[SETUP_AND_TROUBLESHOOTING.md](SETUP_AND_TROUBLESHOOTING.md)** | Detailed setup & troubleshooting |
| **[docker-compose.yml](docker-compose.yml)** | Container configuration |
| **[.vscode/mcp.json](.vscode/mcp.json)** | VS Code MCP client settings |
| **[.github/copilot-instructions.md](.github/copilot-instructions.md)** | AI agent instructions |

## 🚀 Quick Start (30 seconds)

### Start the MCP Server
```bash
cd /home/ubuntu/mcp-stack
docker-compose up -d
```

### Verify It's Running
```bash
docker ps | grep mcp-grafana
```

### Expected Output
```
mcp-grafana   Up 2 seconds   0.0.0.0:8000->8000/tcp
```

### Stop the Server
```bash
docker-compose down
```

## 🔍 What is MCP?

Model Context Protocol (MCP) is a standardized way for AI assistants to interact with external services. This setup enables VS Code's AI assistant to access Grafana monitoring and alerting capabilities.

### Architecture

```
┌─────────────┐
│  VS Code    │ (MCP Client)
│  + AI Chat  │
└──────┬──────┘
       │ SSE Transport
       │ (Server-Sent Events)
       ▼
┌──────────────────────────┐
│  mcp-grafana Container   │ (MCP Server)
│  Port: 8000              │
└──────┬───────────────────┘
       │ HTTP API Requests
       ▼
┌──────────────────────────┐
│  Grafana Server          │
│  http://localhost:3000   │
└──────┬───────────────────┘
       │ Queries
       ▼
┌──────────────────────────┐
│  Prometheus              │
│  Metrics Storage         │
└──────────────────────────┘
```

## ⚡ Key Commands

```bash
# Start server
docker-compose up -d

# Stop server
docker-compose down

# Check status
docker ps | grep mcp-grafana

# View real-time logs
docker logs -f mcp-grafana

# Restart server
docker-compose restart mcp-grafana

# Full rebuild
docker-compose down && docker-compose pull && docker-compose up -d
```

## 🔧 Configuration

### Environment Variables (docker-compose.yml)

| Variable | Value | Notes |
|----------|-------|-------|
| `GRAFANA_URL` | `http://localhost:3000` | Internal Docker URL |
| `GRAFANA_SERVICE_ACCOUNT_TOKEN` | `glsa_xxxx...` | Generate in Grafana Admin |

### VS Code Settings (.vscode/mcp.json)

```json
{
    "servers": {
        "grafana-monitoring": {
            "url": "http://localhost:8000",
            "transport": "sse"
        }
    }
}
```

## 📖 Documentation Guide

### For Getting Started
→ Read **[QUICK_START.md](QUICK_START.md)** (2 minutes)

### For Complete Guide
→ Read **[MCP_SERVER_GUIDE.md](MCP_SERVER_GUIDE.md)** (15 minutes)

### For Troubleshooting
→ Read **[SETUP_AND_TROUBLESHOOTING.md](SETUP_AND_TROUBLESHOOTING.md)** (10 minutes)

### For AI Agents
→ Read **[.github/copilot-instructions.md](.github/copilot-instructions.md)**

## ✅ Verification Checklist

- [ ] Docker and Docker Compose installed
- [ ] Grafana running: `docker ps | grep grafana`
- [ ] MCP server running: `docker-compose up -d`
- [ ] Port 8000 open: `curl http://localhost:8000/`
- [ ] Grafana reachable from container: `docker exec mcp-grafana curl http://grafana:3000/api/org`
- [ ] VS Code has MCP extension installed
- [ ] `.vscode/mcp.json` configured correctly
- [ ] VS Code shows "grafana-monitoring" as connected

## 🐛 Troubleshooting

### Quick Diagnosis
```bash
# 1. Is container running?
docker ps | grep mcp-grafana

# 2. Are logs clean?
docker logs mcp-grafana

# 3. Can we reach it?
curl http://localhost:8000/

# 4. Can it reach Grafana?
docker exec mcp-grafana curl http://grafana:3000/api/org
```

### Common Issues

| Problem | Solution |
|---------|----------|
| Port 8000 in use | Change port in `docker-compose.yml` |
| Container won't start | Check `GRAFANA_SERVICE_ACCOUNT_TOKEN` is valid |
| VS Code shows disconnected | Restart: `docker-compose restart mcp-grafana` |
| Can't reach Grafana | Verify Grafana is running in `/home/ubuntu/monitoring/` |

**For detailed troubleshooting**, see [SETUP_AND_TROUBLESHOOTING.md](SETUP_AND_TROUBLESHOOTING.md)

## 📁 Project Structure

```
/home/ubuntu/mcp-stack/
├── docker-compose.yml                    # Container definition & config
├── .vscode/
│   ├── settings.json                    # VS Code settings
│   └── mcp.json                         # MCP server configuration
├── .github/
│   └── copilot-instructions.md          # AI agent guidance
├── README.md                            # This file
├── QUICK_START.md                       # Quick reference
├── MCP_SERVER_GUIDE.md                  # Complete guide
├── SETUP_AND_TROUBLESHOOTING.md         # Setup & troubleshooting
└── health-check.sh                      # Diagnostic script
```

## 🔗 Related Projects

The MCP server integrates with:

- **Monitoring Stack**: `/home/ubuntu/monitoring/`
  - Grafana: http://localhost:3000
  - Prometheus: http://localhost:9090
  - Node Exporter: Port 9100
  - Documentation: `ALERT_SETUP.md`, `GOOGLE_CHAT_QUICK_START.txt`

## 📚 References

- [MCP Protocol Documentation](https://github.com/modelcontextprotocol)
- [Grafana MCP Server](https://github.com/grafana/mcp-grafana)
- [Grafana API Documentation](https://grafana.com/docs/grafana/latest/developers/http_api/)
- [Docker Documentation](https://docs.docker.com/)
- [VS Code MCP Extension](https://marketplace.visualstudio.com/)

## 🚦 Status Indicator

| Service | Status Command | Expected |
|---------|---|---|
| MCP Server | `docker ps \| grep mcp-grafana` | Running on port 8000 |
| Grafana | `docker ps \| grep grafana` | Running on port 3000 |
| Prometheus | `docker ps \| grep prometheus` | Running on port 9090 |

## 💡 Tips

- **Keep logs open** while developing: `docker logs -f mcp-grafana`
- **Test connectivity** frequently: `curl http://localhost:8000/`
- **Monitor resource usage**: `docker stats mcp-grafana`
- **Update tokens regularly** for security

## 🆘 Getting Help

1. Check logs: `docker logs mcp-grafana`
2. Review relevant guide document (see above)
3. Run diagnostic: See SETUP_AND_TROUBLESHOOTING.md
4. Verify all prerequisites are met

## 📝 License & Credits

- **MCP Protocol**: Open standard
- **Grafana MCP Server**: Official Grafana project
- **Setup**: Configured for monitoring infrastructure at `/home/ubuntu/`

---

**Last Updated:** November 14, 2025  
**Version:** 1.0  
**Status:** ✅ Ready for Production
