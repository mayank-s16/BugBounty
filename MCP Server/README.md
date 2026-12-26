## MCP Server Vulnerabilities
### Important Endpoints for MCP Server Security Testing
The burp extension which is extremly useful to perform assessments on MCP server is MCP Server Scanner. Below are the body of a POST request that security testers send to /mcp endpoints to gather information about MCP Server.
```json
POST /mcp HTTP/1.1
Content-Type: application/json
Accept: application/json, text/event-stream

{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "initialize",
  "params": {
    "protocolVersion": "2025-06-18",
    "capabilities": {},
    "clientInfo": {
      "name": "repeater",
      "version": "1.0"
    }
  }
}
```
```
{
  "jsonrpc": "2.0",
  "id": 2,
  "method": "tools/list"
}
```

### 1. SQL injection in an MCP server tool
