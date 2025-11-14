# MCP Server - Quick Reference

## Start Server
```bash
cd /home/ubuntu/mcp-stack
docker-compose up -d
```

## Stop Server
```bash
cd /home/ubuntu/mcp-stack
docker-compose down
```

## Check Status
```bash
docker ps | grep mcp-grafana
```

## View Logs
```bash
docker logs -f mcp-grafana
```

## Server Details
- **Container Name**: mcp-grafana
- **Port**: 8000
- **Transport**: SSE (Server-Sent Events)
- **Grafana URL**: http://localhost:3000
- **Image**: mcp/grafana:latest

## Configuration Files
- **Docker Compose**: `docker-compose.yml`
- **MCP Settings**: `.vscode/mcp.json`
- **Environment Token**: Set in `docker-compose.yml`

## Connection Test
```bash
# Test if MCP server is running
curl http://localhost:8000/

# Test Grafana connection from container
docker exec mcp-grafana curl http://grafana:3000/api/org
```

## Common Tasks

### Restart Server
```bash
docker-compose restart mcp-grafana
```

### Update Token
1. Edit `docker-compose.yml`
2. Replace `GRAFANA_SERVICE_ACCOUNT_TOKEN` value
3. Run: `docker-compose restart mcp-grafana`

### Change Port
1. Edit `docker-compose.yml`: Change `8000:8000` to `8001:8000`
2. Edit `.vscode/mcp.json`: Change `url` to `http://localhost:8001`
3. Run: `docker-compose restart mcp-grafana`

### Full Rebuild
```bash
docker-compose down
docker-compose up -d
```

## Troubleshooting

| Problem | Solution |
|---------|----------|
| Container won't start | Check logs: `docker logs mcp-grafana` |
| Port 8000 in use | Change port in `docker-compose.yml` |
| Can't connect to Grafana | Verify Grafana is running: `docker ps \| grep grafana` |
| Invalid token | Generate new in Grafana Admin → Service Accounts |
| VS Code shows disconnected | Restart: `docker-compose restart mcp-grafana` |

## Resources
- Full guide: `MCP_SERVER_GUIDE.md`
- AI instructions: `.github/copilot-instructions.md`
- Monitoring setup: `../monitoring/ALERT_SETUP.md`
