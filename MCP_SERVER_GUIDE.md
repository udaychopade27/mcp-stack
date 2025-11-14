# MCP Grafana Server - Complete Usage Guide

## Overview

This guide covers how to use the MCP (Model Context Protocol) Grafana server, which provides AI assistants in VS Code with access to Grafana monitoring capabilities through the official `mcp/grafana` MCP server.

### What is MCP?

Model Context Protocol (MCP) is a standardized protocol that allows AI assistants to interact with external tools and services. In this setup, it bridges VS Code to Grafana for monitoring and alerting operations.

### Architecture

```
VS Code (MCP Client)
    ↓ (SSE: Server-Sent Events)
mcp-grafana Container (MCP Server on port 8000)
    ↓ (HTTP requests)
Grafana Service (localhost:3000)
    ↓
Prometheus (localhost:9090)
```

---

## Quick Start

### 1. Start the MCP Server

```bash
cd /home/ubuntu/mcp-stack
docker-compose up -d
```

**Verify it's running:**
```bash
docker ps | grep mcp-grafana
```

Expected output:
```
383446fd738c   mcp/grafana:latest   ...   Up X minutes   0.0.0.0:8000->8000/tcp
```

### 2. Verify Connection in VS Code

1. Open VS Code
2. Check the MCP server status in the sidebar (should show "connected")
3. Your AI assistant can now access Grafana tools

### 3. Stop the MCP Server

```bash
cd /home/ubuntu/mcp-stack
docker-compose down
```

---

## Starting the MCP Server

### Method 1: Docker Compose (Recommended)

**Start the server:**
```bash
cd /home/ubuntu/mcp-stack
docker-compose up -d
```

**View logs in real-time:**
```bash
docker logs -f mcp-grafana
```

**Stop the server:**
```bash
docker-compose down
```

**Restart the server:**
```bash
docker-compose restart mcp-grafana
```

### Method 2: Direct Docker Commands

**Start:**
```bash
docker run -d \
  --name mcp-grafana \
  -p 8000:8000 \
  -e GRAFANA_URL=http://localhost:3000 \
  -e GRAFANA_SERVICE_ACCOUNT_TOKEN=<grafans servie account token here> \
  mcp/grafana:latest
```

**Stop:**
```bash
docker stop mcp-grafana
docker rm mcp-grafana
```

---

## Configuration

### Environment Variables

Located in `docker-compose.yml`:

| Variable | Value | Purpose |
|----------|-------|---------|
| `GRAFANA_URL` | `http://localhost:3000` | Internal Docker URL for Grafana (not external URL) |
| `GRAFANA_SERVICE_ACCOUNT_TOKEN` | `glsa_xxxx...` | Authentication token for Grafana API access |

### Grafana Service Account Token

**Location in docker-compose.yml:**
```yaml
environment:
  - GRAFANA_SERVICE_ACCOUNT_TOKEN=<grafans servie account token here>
```

**To generate a new token:**
1. Go to Grafana: http://localhost:3000
2. Admin → Service Accounts
3. Create new service account with "Viewer" role
4. Generate token
5. Update `docker-compose.yml`
6. Restart the MCP server

### VS Code Configuration

Located in `.vscode/mcp.json`:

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

**Configuration Options:**
- **`url`**: Must match the host port exposed in docker-compose.yml (8000)
- **`transport`**: Must be `"sse"` (Server-Sent Events) - this is required
- **`servers`**: Object containing MCP server definitions

---

## Using the MCP Server with VS Code

### 1. Prerequisites

- Docker and Docker Compose running
- MCP Grafana container started (`docker-compose up -d`)
- VS Code with MCP extension installed
- Grafana running (typically on `http://localhost:3000`)

### 2. Accessing MCP Tools in VS Code

Once the server is running and connected:

1. **Open the MCP Sidebar**
   - Look for the MCP icon in VS Code's left sidebar
   - Or press: `Ctrl+Shift+P` → "MCP: Show Servers"

2. **View Available Tools**
   - The sidebar shows "grafana-monitoring" as "Connected"
   - Click to expand and see available Grafana tools

3. **Example Tools Available**
   - List dashboards
   - Query dashboard data
   - Create/update alerts
   - Get datasources
   - Execute Grafana API queries

### 3. Example: Query Dashboards Using MCP

In VS Code with an AI assistant:

**User:** "List all Grafana dashboards"

**Behind the scenes:**
- VS Code → MCP Server (SSE) → mcp-grafana container
- mcp-grafana → Grafana API (http://localhost:3000)
- Response: List of dashboards in JSON format

**Expected response:**
```json
[
  {
    "id": 2,
    "uid": "ad6mhl2",
    "title": "Backend Metrics",
    "tags": []
  },
  {
    "id": 3,
    "uid": "2593e3c2-ce0b-4dcf-91ad-7c9e1bcda19b",
    "title": "CPU Monitoring - Node Exporter",
    "tags": ["cpu", "monitoring"]
  }
]
```

---

## Troubleshooting

### Issue: "Connection Refused" in VS Code

**Symptoms:** MCP server shows "disconnected" or "connection refused"

**Solutions:**
1. Check if container is running:
   ```bash
   docker ps | grep mcp-grafana
   ```
2. If not running, start it:
   ```bash
   docker-compose up -d
   ```
3. Check container logs:
   ```bash
   docker logs mcp-grafana
   ```
4. Verify port 8000 is not in use:
   ```bash
   netstat -tulpn | grep 8000
   ```

### Issue: MCP Server Crashes

**Symptoms:** Container exits with error

**Common causes:**
- Invalid `GRAFANA_SERVICE_ACCOUNT_TOKEN`
- Grafana service not reachable

**Solutions:**
1. Check logs:
   ```bash
   docker logs mcp-grafana
   ```
2. Verify Grafana is running:
   ```bash
   docker ps | grep grafana
   ```
3. Verify token is correct in `docker-compose.yml`
4. Regenerate token in Grafana if expired

### Issue: Cannot Reach Grafana from Container

**Symptoms:** Logs show "connection refused" to localhost:3000

**Solutions:**
1. Ensure Grafana is on the same Docker network:
   ```bash
   docker network ls
   docker network inspect monitoring_default
   ```
2. Verify Grafana container is running:
   ```bash
   docker ps | grep grafana
   ```
3. If using separate docker-compose files, ensure both are on the same network

### Issue: Port 8000 Already in Use

**Symptoms:** "Port 8000 is already allocated"

**Solutions:**
1. Find what's using port 8000:
   ```bash
   lsof -i :8000
   ```
2. Option A: Stop the conflicting service
3. Option B: Change port in `docker-compose.yml`:
   ```yaml
   ports:
     - "8001:8000"  # Change host port to 8001
   ```
   Then update `.vscode/mcp.json`:
   ```json
   "url": "http://localhost:8001"
   ```

### Issue: Invalid Grafana URL or Token

**Symptoms:** MCP server runs but API calls fail

**Solutions:**
1. Verify token is valid:
   ```bash
   curl -H "Authorization: Bearer YOUR_TOKEN" http://localhost:3000/api/org
   ```
2. Check token has "Viewer" role in Grafana Admin panel
3. Regenerate token if expired (tokens don't auto-expire but permissions may change)

---

## Advanced Usage

### Custom Grafana Queries

Once connected, you can query Grafana's HTTP API through the MCP server:

```bash
# Via curl (testing)
curl -H "Authorization: Bearer glsa_xxxx" http://localhost:3000/api/dashboards/uid/ad6mhl2

# Via MCP in VS Code (through AI assistant)
# Ask: "Get details for dashboard with UID: ad6mhl2"
```

### Accessing Different Endpoints

The MCP Grafana server proxies these endpoints:
- `/api/dashboards` - List/create dashboards
- `/api/datasources` - Manage data sources
- `/api/alerts` - View alerts
- `/api/annotations` - Create/view annotations
- `/api/rules` - Alert rules
- `/api/search` - Search dashboards and panels

### Monitoring the MCP Server

**View real-time logs:**
```bash
docker logs -f mcp-grafana
```

**Check container stats:**
```bash
docker stats mcp-grafana
```

**Inspect container details:**
```bash
docker inspect mcp-grafana
```

---

## File Structure

```
/home/ubuntu/mcp-stack/
├── docker-compose.yml          # Container orchestration & MCP config
├── .vscode/
│   ├── settings.json          # VS Code general settings
│   └── mcp.json               # MCP server configuration
├── .github/
│   └── copilot-instructions.md # AI agent instructions
└── MCP_SERVER_GUIDE.md        # This file
```

---

## Security Considerations

### Grafana Token Management

1. **Never commit tokens to git** - Use `.gitignore` for `docker-compose.yml`
2. **Rotate tokens regularly** - Generate new ones in Grafana Admin
3. **Use least privilege** - Service account should only have "Viewer" role
4. **Restrict network access** - Run on trusted networks only

### Environment Isolation

- MCP server only accessible on `localhost:8000` by default
- Use Docker networks to isolate from public internet
- Don't expose port 8000 to external networks

---

## Docker Compose Reference

### Full docker-compose.yml

```yaml
version: '3'
services:  
  mcp-grafana:
    image: mcp/grafana:latest
    container_name: mcp-grafana
    ports:
      - "8000:8000"  # Host:Container port mapping
    environment:
      - GRAFANA_URL=http://localhost:3000
      - GRAFANA_SERVICE_ACCOUNT_TOKEN=<grafans servie account token here>
```

### Useful Docker Compose Commands

```bash
# Start all services
docker-compose up -d

# Stop all services
docker-compose down

# View logs
docker-compose logs -f mcp-grafana

# Restart specific service
docker-compose restart mcp-grafana

# Remove all containers and volumes
docker-compose down -v

# Pull latest images
docker-compose pull
```

---

## Performance Tuning

### Resource Limits

To limit MCP server resource usage, add to `docker-compose.yml`:

```yaml
mcp-grafana:
  image: mcp/grafana:latest
  # ... existing config ...
  deploy:
    resources:
      limits:
        cpus: '0.5'
        memory: 512M
      reservations:
        cpus: '0.25'
        memory: 256M
```

### Network Optimization

For better performance on large Grafana instances:
- Ensure MCP server and Grafana are on the same Docker network
- Use bridge network instead of host network
- Monitor latency with: `docker exec mcp-grafana ping grafana`

---

## Integration with Monitoring Stack

The MCP server integrates with the monitoring stack at `/home/ubuntu/monitoring/`:

**Related Components:**
- **Grafana**: http://localhost:3000 (UI for dashboards)
- **Prometheus**: http://localhost:9090 (Time-series database)
- **Node Exporter**: Port 9100 (System metrics)

**Related Documentation:**
- `../monitoring/ALERT_SETUP.md` - Alert configuration
- `../monitoring/GOOGLE_CHAT_QUICK_START.txt` - Notification setup
- `.github/copilot-instructions.md` - AI agent guidance

---

## Quick Reference

### Commands Summary

```bash
# Start
docker-compose up -d

# Stop
docker-compose down

# Check status
docker ps | grep mcp-grafana

# View logs
docker logs -f mcp-grafana

# Restart
docker-compose restart mcp-grafana

# Full rebuild
docker-compose down && docker-compose up -d

# Verify connection
curl http://localhost:8000/
```

### Common Issues Checklist

- [ ] Container is running: `docker ps | grep mcp-grafana`
- [ ] Port 8000 is exposed: `netstat -tulpn | grep 8000`
- [ ] Grafana is reachable: `curl http://localhost:3000/api/org`
- [ ] Token is valid: Check in Grafana Admin → Service Accounts
- [ ] VS Code MCP extension is installed
- [ ] `.vscode/mcp.json` has correct URL and transport
- [ ] MCP server shows "connected" in VS Code sidebar

---

## References

- **MCP Protocol**: https://github.com/modelcontextprotocol
- **Grafana MCP Server**: https://github.com/grafana/mcp-grafana
- **Grafana API Docs**: https://grafana.com/docs/grafana/latest/developers/http_api/
- **Docker Documentation**: https://docs.docker.com/
- **VS Code MCP Extension**: Search "MCP" in VS Code Extensions

---

## Support & Troubleshooting

### Getting Help

1. Check container logs: `docker logs mcp-grafana`
2. Verify Grafana is running and accessible
3. Check `.vscode/mcp.json` configuration
4. Review this guide's Troubleshooting section

### Reporting Issues

Include the following when reporting problems:
- Container logs: `docker logs mcp-grafana`
- Docker status: `docker ps`
- Grafana API test: `curl -H "Authorization: Bearer TOKEN" http://localhost:3000/api/org`
- MCP configuration: `.vscode/mcp.json` contents

---

**Last Updated:** November 14, 2025
**Version:** 1.0
