# MCP-Stack Copilot Instructions

## Project Overview

**mcp-stack** is a VS Code MCP (Model Context Protocol) server integration setup that bridges VS Code to a Grafana instance via the official `mcp/grafana` MCP server. This allows AI assistants in VS Code to interact with Grafana's monitoring capabilities through MCP tools.

### Architecture

```
VS Code (MCP Client)
    ↓ (SSE transport)
mcp-grafana Container (MCP Server)
    ↓ (HTTP requests)
Grafana Service (Internal Docker: localhost:3000)
```

## Key Files & Their Roles

- **`docker-compose.yml`**: Orchestrates the MCP Grafana server container. Exposes port 8000 for VS Code to connect via SSE (Server-Sent Events).
- **`.vscode/settings.json`**: VS Code MCP client configuration that registers and connects to the mcp-grafana server at `http://localhost:8000` using SSE transport.

## Critical Developer Workflows

### Starting/Stopping the MCP Server

```bash
# Start the container
docker-compose -f docker-compose.yml up -d

# Stop the container
docker-compose -f docker-compose.yml down

# View logs
docker logs -f mcp-grafana

# Check if container is running
docker ps | grep mcp-grafana
```

### Verifying MCP Connectivity

1. Start the container: `docker-compose up -d`
2. Open VS Code and check MCP server status (should show "connected" in the MCP sidebar)
3. Verify Grafana backend is reachable from the container (test URL internally: `http://localhost:3000`)

### Common Issues & Fixes

| Issue | Root Cause | Solution |
|-------|-----------|----------|
| "Connection refused" in VS Code | Container not running | Run `docker-compose up -d` |
| MCP server crashes | Invalid/expired `GRAFANA_SERVICE_ACCOUNT_TOKEN` | Update token in `docker-compose.yml` |
| Cannot reach Grafana | Token permissions insufficient | Regenerate token with Viewer+ role in Grafana UI |
| Port 8000 already in use | Port conflict on host | Modify host port in `docker-compose.yml` |

## Project-Specific Conventions

### Environment Variables in docker-compose.yml

- **`GRAFANA_URL`**: Must use internal Docker hostname (`http://localhost:3000`), NOT your external Grafana URL. This is for the container's perspective.
- **`GRAFANA_SERVICE_ACCOUNT_TOKEN`**: Sensitive credential. Use a service account token (starts with `glsa_`) with Viewer permissions or higher. Rotate regularly in production.

### MCP Server Configuration in .vscode/settings.json

- **`transport: "sse"`**: Server-Sent Events is required (not WebSocket). The server supports SSE on the `/sse` endpoint at the configured address/port.
- **`url: "http://localhost:8000"`**: Must match the host port exposed in docker-compose.yml, not internal Docker port.

## Integration Points

1. **Grafana Backend**: The mcp-grafana server communicates via Grafana's HTTP API using the service account token for authentication.
2. **VS Code MCP Extension**: Listens on `http://localhost:8000` and invokes MCP tools to query/interact with Grafana (dashboards, datasources, alerts, etc.).
3. **Docker Network**: Container and Grafana service communicate on Docker's internal network (ensure both are running in same network or accessible).

## When to Edit Each File

| File | When to Edit | Examples |
|------|-------------|----------|
| `docker-compose.yml` | Container setup changes, token rotation, port mapping | Change exposed port, update service account token, add environment variables |
| `.vscode/settings.json` | MCP client connection changes | Change transport method, update server URL, adjust timeouts |

## Quick Checklist for New Developers

- [ ] Run `docker-compose up -d` to start the MCP server
- [ ] Verify Grafana is running (check `/home/ubuntu/monitoring` for its docker-compose)
- [ ] Confirm VS Code MCP sidebar shows "docker-grafana-mcp" as connected
- [ ] Test a simple MCP action (e.g., list dashboards) via the MCP tool UI
- [ ] Check `docker logs mcp-grafana` for any errors during tool invocation

## References

- **MCP Protocol**: https://github.com/modelcontextprotocol
- **Grafana MCP Server**: https://github.com/grafana/mcp-grafana
- **Grafana API Docs**: https://grafana.com/docs/grafana/latest/developers/http_api/
