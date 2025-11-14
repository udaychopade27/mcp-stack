# MCP Server Setup & Troubleshooting

## Initial Setup Checklist

### Prerequisites
- [ ] Docker and Docker Compose installed
- [ ] Grafana running (http://localhost:3000)
- [ ] Service account token from Grafana
- [ ] VS Code with MCP extension installed
- [ ] Port 8000 available on your system

### Step 1: Verify Grafana is Running
```bash
docker ps | grep grafana
curl -H "Authorization: Bearer YOUR_TOKEN" http://localhost:3000/api/org
```

### Step 2: Update Configuration
1. Open `/home/ubuntu/mcp-stack/docker-compose.yml`
2. Update `GRAFANA_SERVICE_ACCOUNT_TOKEN` with your token
3. Verify `GRAFANA_URL=http://localhost:3000`

### Step 3: Start MCP Server
```bash
cd /home/ubuntu/mcp-stack
docker-compose up -d
docker logs -f mcp-grafana
```

Wait for message: `Starting Grafana MCP server using SSE transport`

### Step 4: Configure VS Code
1. Verify `.vscode/mcp.json` exists with:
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
2. Reload VS Code (Ctrl+Shift+P → Reload Window)
3. Check MCP sidebar - should show "grafana-monitoring" as connected

### Step 5: Test Connection
In VS Code AI chat:
- "List all Grafana dashboards"
- Should receive dashboard list

---

## Troubleshooting Guide

### 1. Container Won't Start

**Error:** `docker-compose up -d` fails

**Diagnosis:**
```bash
docker logs mcp-grafana
docker-compose logs mcp-grafana
```

**Common Solutions:**

a) **Token Invalid**
- Error message: `authentication failed` or `unauthorized`
- Solution:
  1. Go to Grafana: http://localhost:3000
  2. Admin → Service Accounts
  3. Generate new token
  4. Update `docker-compose.yml`
  5. Restart: `docker-compose restart mcp-grafana`

b) **Grafana Not Reachable**
- Error message: `connection refused` to localhost:3000
- Solution:
  ```bash
  # Check if Grafana is running
  docker ps | grep grafana
  
  # If not running, start it
  cd ../monitoring
  docker-compose up -d
  ```

c) **Image Not Available**
- Error message: `mcp/grafana:latest not found`
- Solution:
  ```bash
  docker pull mcp/grafana:latest
  docker-compose up -d
  ```

### 2. Port 8000 Already in Use

**Error:** `Port 8000 is already allocated`

**Diagnosis:**
```bash
lsof -i :8000
netstat -tulpn | grep 8000
```

**Solution A: Kill Conflicting Process**
```bash
# Find PID and kill it
lsof -i :8000
kill -9 <PID>
docker-compose up -d
```

**Solution B: Use Different Port**
```bash
# Edit docker-compose.yml
# Change: - "8000:8000"
# To:     - "8001:8000"

# Edit .vscode/mcp.json
# Change: "url": "http://localhost:8000"
# To:     "url": "http://localhost:8001"

docker-compose up -d
```

### 3. VS Code Shows "Disconnected"

**Problem:** MCP server in sidebar shows disconnected/error

**Diagnosis:**
```bash
# Check if server is running
docker ps | grep mcp-grafana

# Check if port is open
curl http://localhost:8000/

# Check logs
docker logs -f mcp-grafana
```

**Solutions:**

a) **Server Not Running**
```bash
docker-compose up -d
docker logs mcp-grafana  # Wait for SSE server message
```

b) **Wrong URL in .vscode/mcp.json**
- Verify URL matches exposed port: `http://localhost:8000`
- Reload VS Code: Ctrl+Shift+P → Reload Window

c) **Firewall Blocking**
```bash
# On macOS, allow Docker:
# System Preferences → Security & Privacy → Firewall Options

# On Linux:
sudo ufw allow 8000/tcp
```

d) **Network Issues**
```bash
# Verify VS Code can reach server
curl http://localhost:8000/ -v

# Check if server is listening
netstat -tulpn | grep 8000
```

### 4. Grafana Connection Errors

**Error:** MCP server runs but can't reach Grafana

**Diagnosis:**
```bash
# Test from container
docker exec mcp-grafana curl http://grafana:3000/api/org

# Test from host
curl -H "Authorization: Bearer YOUR_TOKEN" http://localhost:3000/api/org
```

**Solutions:**

a) **Grafana Not Running**
```bash
docker ps | grep grafana
# If not running:
cd ../monitoring && docker-compose up -d
```

b) **Token Invalid or Expired**
```bash
# Check token in Grafana
# Admin → Service Accounts → Find your token
# Verify it's not revoked or deleted

# Generate new token:
curl -X POST \
  -H "Content-Type: application/json" \
  -u admin:admin \
  -d '{
    "name":"mcp-server",
    "role":"Viewer"
  }' \
  http://localhost:3000/api/serviceaccounts
```

c) **Wrong Grafana URL**
- Container should use: `http://localhost:3000` or `http://grafana:3000`
- Not external URLs like `http://192.168.x.x:3000`
- Edit `docker-compose.yml` → GRAFANA_URL

d) **Different Docker Networks**
```bash
# Check networks
docker network ls
docker network inspect monitoring_default
docker network inspect mcp-stack_default

# If different, add both containers to same network:
docker network connect monitoring_default mcp-grafana
```

### 5. AI Assistant Can't Access Tools

**Problem:** VS Code AI assistant says "MCP tools not available"

**Diagnosis:**
```bash
# Verify server connection
curl http://localhost:8000/sse -v

# Check AI extension compatibility
# VS Code → Extensions → Search "MCP"
```

**Solutions:**

a) **Extension Not Installed**
- Install "MCP" or equivalent extension in VS Code

b) **Reload Required**
```bash
# Reload VS Code
Ctrl+Shift+P → Developer: Reload Window
```

c) **Configuration Not Loaded**
```bash
# Verify .vscode/mcp.json is valid JSON
cat /home/ubuntu/mcp-stack/.vscode/mcp.json

# Check syntax with:
python3 -m json.tool /home/ubuntu/mcp-stack/.vscode/mcp.json
```

### 6. High Latency or Slow Responses

**Problem:** MCP server responds slowly

**Solutions:**

a) **Check Resource Usage**
```bash
docker stats mcp-grafana
# If CPU/Memory high, server may be under load
```

b) **Check Network Latency**
```bash
docker exec mcp-grafana ping grafana
# Should see <5ms latency
```

c) **Restart Server**
```bash
docker-compose restart mcp-grafana
```

d) **Check Grafana Performance**
```bash
curl http://localhost:3000/api/health
# Should return quickly
```

---

## Diagnostic Commands

### Full Health Check
```bash
#!/bin/bash
echo "=== Docker Status ==="
docker ps | grep mcp-grafana

echo -e "\n=== MCP Server Logs (Last 10 lines) ==="
docker logs --tail 10 mcp-grafana

echo -e "\n=== Port Status ==="
netstat -tulpn | grep 8000

echo -e "\n=== Grafana Connectivity ==="
docker exec mcp-grafana curl -s http://grafana:3000/api/org | python3 -m json.tool

echo -e "\n=== VS Code Configuration ==="
cat /home/ubuntu/mcp-stack/.vscode/mcp.json | python3 -m json.tool

echo -e "\n=== Docker Compose Status ==="
cd /home/ubuntu/mcp-stack && docker-compose ps
```

### Save as script:
```bash
cat > /home/ubuntu/mcp-stack/health-check.sh << 'EOF'
[paste script above]
EOF

chmod +x /home/ubuntu/mcp-stack/health-check.sh
./health-check.sh
```

---

## Reset Procedures

### Soft Reset (Restart Container)
```bash
docker-compose restart mcp-grafana
docker logs -f mcp-grafana
```

### Hard Reset (Remove & Recreate)
```bash
docker-compose down
docker-compose up -d
docker logs -f mcp-grafana
```

### Full Rebuild (Clean Everything)
```bash
docker-compose down -v
docker rmi mcp/grafana:latest
docker-compose pull
docker-compose up -d
docker logs -f mcp-grafana
```

---

## Getting Help

### Information to Gather

When reporting issues, provide:

1. **Container Status**
   ```bash
   docker ps | grep mcp-grafana
   docker logs mcp-grafana
   ```

2. **Configuration**
   ```bash
   cat docker-compose.yml | grep -A 5 "mcp-grafana:"
   cat .vscode/mcp.json
   ```

3. **Network Status**
   ```bash
   curl -v http://localhost:8000/
   docker exec mcp-grafana curl -v http://grafana:3000/api/org
   ```

4. **System Info**
   ```bash
   docker --version
   docker-compose --version
   uname -a
   ```

### Resources
- MCP Protocol: https://github.com/modelcontextprotocol
- Grafana MCP: https://github.com/grafana/mcp-grafana
- Docker Docs: https://docs.docker.com/
- This guide: MCP_SERVER_GUIDE.md

---

**Last Updated:** November 14, 2025
**Version:** 1.0
