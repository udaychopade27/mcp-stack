# MCP Stack Documentation Index

**Last Updated:** November 14, 2025

## 📋 Documentation Overview

This directory contains complete documentation for the MCP (Model Context Protocol) Grafana server integration with VS Code.

### Start Here

1. **[README.md](README.md)** - Project overview and quick start (5 min read)
2. **[QUICK_START.md](QUICK_START.md)** - Essential commands reference (2 min read)
3. **[MCP_SERVER_GUIDE.md](MCP_SERVER_GUIDE.md)** - Complete usage guide (15 min read)

## 📚 Complete Documentation Set

### Getting Started
- **README.md** - Project overview, architecture, quick start
- **QUICK_START.md** - Command reference and common tasks
- **MCP_SERVER_GUIDE.md** - Comprehensive guide covering all aspects

### Troubleshooting & Setup
- **SETUP_AND_TROUBLESHOOTING.md** - Detailed setup checklist and troubleshooting guide

### Configuration Files
- **docker-compose.yml** - Container orchestration and environment setup
- **.vscode/mcp.json** - VS Code MCP client configuration
- **.vscode/settings.json** - VS Code general settings
- **.github/copilot-instructions.md** - AI agent instructions and conventions

## 🚀 Quick Navigation

### I want to...

**Start the MCP server**
→ [QUICK_START.md](QUICK_START.md#start-server)

**Stop the MCP server**
→ [QUICK_START.md](QUICK_START.md#stop-server)

**Set up MCP server for the first time**
→ [SETUP_AND_TROUBLESHOOTING.md](SETUP_AND_TROUBLESHOOTING.md#initial-setup-checklist)

**Understand how MCP works**
→ [README.md](README.md#-what-is-mcp) and [MCP_SERVER_GUIDE.md](MCP_SERVER_GUIDE.md#overview)

**Use MCP with VS Code AI assistant**
→ [MCP_SERVER_GUIDE.md](MCP_SERVER_GUIDE.md#using-the-mcp-server-with-vs-code)

**Fix a problem**
→ [SETUP_AND_TROUBLESHOOTING.md](SETUP_AND_TROUBLESHOOTING.md#troubleshooting-guide)

**Configure the server**
→ [MCP_SERVER_GUIDE.md](MCP_SERVER_GUIDE.md#configuration)

**Check server status**
→ [QUICK_START.md](QUICK_START.md#check-status)

**View server logs**
→ [QUICK_START.md](QUICK_START.md#view-logs)

## 📖 Document Descriptions

### README.md (⭐ START HERE)
- 7.9 KB | ~5 minute read
- **Contents:**
  - Project overview and quick start
  - Architecture diagram
  - Key commands reference
  - Configuration overview
  - Verification checklist
  - Quick troubleshooting
- **Best for:** Getting an overview of the project

### QUICK_START.md
- 1.9 KB | ~2 minute read
- **Contents:**
  - Essential commands (start, stop, check status)
  - Server details and ports
  - Configuration files location
  - Connection testing
  - Common tasks reference
  - Troubleshooting table
- **Best for:** Quick command lookup

### MCP_SERVER_GUIDE.md (📘 COMPREHENSIVE GUIDE)
- 12 KB | ~15 minute read
- **Contents:**
  - Complete overview and architecture
  - Starting and stopping procedures
  - Configuration details
  - Using MCP with VS Code
  - Troubleshooting with solutions
  - Advanced usage examples
  - Docker reference
  - Security considerations
  - Performance tuning
  - Integration with monitoring stack
- **Best for:** Complete understanding and reference

### SETUP_AND_TROUBLESHOOTING.md (🔧 TROUBLESHOOTING)
- 7.1 KB | ~10 minute read
- **Contents:**
  - Initial setup checklist
  - Step-by-step configuration
  - Comprehensive troubleshooting guide
  - Common errors and solutions
  - Diagnostic commands
  - Reset procedures
  - Health check script
- **Best for:** Setting up from scratch and fixing issues

## 🎯 Common Tasks

### Start the MCP Server
```bash
cd /home/ubuntu/mcp-stack
docker-compose up -d
```
**Time:** ~10 seconds  
**Reference:** [QUICK_START.md](QUICK_START.md#start-server)

### Stop the MCP Server
```bash
cd /home/ubuntu/mcp-stack
docker-compose down
```
**Time:** ~5 seconds  
**Reference:** [QUICK_START.md](QUICK_START.md#stop-server)

### Check Server Status
```bash
docker ps | grep mcp-grafana
```
**Time:** ~2 seconds  
**Reference:** [QUICK_START.md](QUICK_START.md#check-status)

### View Real-Time Logs
```bash
docker logs -f mcp-grafana
```
**Time:** Continuous  
**Reference:** [QUICK_START.md](QUICK_START.md#view-logs)

### Test Connection
```bash
curl http://localhost:8000/
```
**Time:** ~2 seconds  
**Reference:** [SETUP_AND_TROUBLESHOOTING.md](SETUP_AND_TROUBLESHOOTING.md#connection-test)

## 🔍 File Locations

```
/home/ubuntu/mcp-stack/
├── README.md                              ← Project overview
├── QUICK_START.md                         ← Command reference
├── MCP_SERVER_GUIDE.md                    ← Complete guide
├── SETUP_AND_TROUBLESHOOTING.md          ← Setup & troubleshooting
├── INDEX.md                               ← This file
├── docker-compose.yml                     ← Server configuration
├── .vscode/
│   ├── mcp.json                          ← MCP client config
│   └── settings.json                     ← VS Code settings
├── .github/
│   └── copilot-instructions.md           ← AI agent instructions
└── health-check.sh                        ← Diagnostic script
```

## 🚦 Server Status

**Current Status:** ⏹️ STOPPED (as of Nov 14, 2025)

To start: `docker-compose up -d`

To check: `docker ps | grep mcp-grafana`

## 📊 Document Statistics

| Document | Size | Read Time | Focus |
|----------|------|-----------|-------|
| README.md | 7.9 KB | 5 min | Overview & quick start |
| QUICK_START.md | 1.9 KB | 2 min | Commands reference |
| MCP_SERVER_GUIDE.md | 12 KB | 15 min | Complete guide |
| SETUP_AND_TROUBLESHOOTING.md | 7.1 KB | 10 min | Setup & debugging |
| **Total** | **29 KB** | **~40 min** | Full knowledge |

## 🎓 Reading Paths

### Path 1: Quick Start (5 minutes)
1. README.md - Overview section
2. QUICK_START.md - All sections

### Path 2: First Time Setup (20 minutes)
1. README.md - Full read
2. SETUP_AND_TROUBLESHOOTING.md - Initial Setup Checklist
3. QUICK_START.md - Reference

### Path 3: Complete Understanding (40 minutes)
1. README.md - Full read
2. MCP_SERVER_GUIDE.md - Full read
3. SETUP_AND_TROUBLESHOOTING.md - Full read

### Path 4: Troubleshooting (10 minutes)
1. QUICK_START.md - Troubleshooting table
2. SETUP_AND_TROUBLESHOOTING.md - Troubleshooting Guide section

## 🔗 Related Documentation

### Monitoring Stack
Located in `/home/ubuntu/monitoring/`

- **ALERT_SETUP.md** - Alert configuration guide
- **GOOGLE_CHAT_QUICK_START.txt** - Google Chat notifications setup
- **docker-compose.yml** - Monitoring services (Grafana, Prometheus, Node Exporter)

### Copilot Instructions
Located in `.github/copilot-instructions.md`

- AI agent conventions for this project
- Architecture understanding
- Developer workflows
- Project-specific patterns

## ✅ Pre-Flight Checklist

Before starting the MCP server:

- [ ] Docker installed: `docker --version`
- [ ] Docker Compose installed: `docker-compose --version`
- [ ] Grafana running: `docker ps | grep grafana`
- [ ] Port 8000 available: `netstat -tulpn | grep 8000` (should be empty)
- [ ] Service account token valid (in docker-compose.yml)

## 🆘 Emergency Troubleshooting

**"MCP server won't start"**
→ Check logs: `docker logs mcp-grafana`
→ Full guide: [SETUP_AND_TROUBLESHOOTING.md](SETUP_AND_TROUBLESHOOTING.md#1-container-wont-start)

**"Port 8000 already in use"**
→ Quick fix: [QUICK_START.md](QUICK_START.md#change-port)
→ Detailed: [SETUP_AND_TROUBLESHOOTING.md](SETUP_AND_TROUBLESHOOTING.md#2-port-8000-already-in-use)

**"VS Code shows disconnected"**
→ Restart: `docker-compose restart mcp-grafana`
→ Detailed: [SETUP_AND_TROUBLESHOOTING.md](SETUP_AND_TROUBLESHOOTING.md#3-vs-code-shows-disconnected)

**"Can't reach Grafana"**
→ Check: `docker ps | grep grafana`
→ Detailed: [SETUP_AND_TROUBLESHOOTING.md](SETUP_AND_TROUBLESHOOTING.md#4-grafana-connection-errors)

## 📞 Support Resources

- **Logs**: `docker logs -f mcp-grafana`
- **Status**: `docker ps`
- **Config**: `cat docker-compose.yml`
- **Health Check**: `./health-check.sh` (if created)
- **MCP Protocol**: https://github.com/modelcontextprotocol
- **Grafana MCP**: https://github.com/grafana/mcp-grafana

## 📝 Version History

| Version | Date | Changes |
|---------|------|---------|
| 1.0 | Nov 14, 2025 | Initial documentation creation |

---

**This index was auto-generated on November 14, 2025**

For the most up-to-date information, refer to the individual documentation files.
