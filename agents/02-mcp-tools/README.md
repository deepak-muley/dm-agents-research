# 02 - Custom MCP Tools Agent

This example demonstrates how to create an agent that uses custom MCP (Model Context Protocol) tools.

## What It Does

This agent extends the basic agent with additional MCP tools. In a real scenario, you would connect to your own MCP server, but this example shows the structure and how to configure multiple MCP tool sources.

## Agent Configuration

The agent demonstrates:
- Using multiple MCP servers
- Selecting specific tools from MCP servers
- Combining built-in Kubernetes tools with custom tools

## Example Use Cases

Custom MCP tools could provide:
- Database queries
- External API integrations
- File system operations
- Custom business logic
- Integration with other services

## Deployment

```bash
# From project root
./kagent-cluster install-agent 02-mcp-tools
```

## Configuration Notes

To use this agent with real custom MCP tools:

1. **Deploy your MCP server** as a RemoteMCPServer resource in Kubernetes
2. **Update the agent YAML** to reference your MCP server
3. **Specify tool names** that your MCP server provides

Example RemoteMCPServer:
```yaml
apiVersion: kagent.dev/v1alpha2
kind: RemoteMCPServer
metadata:
  name: my-custom-mcp-server
spec:
  url: http://my-mcp-server:8080
```

## Learning Points

- How to configure multiple MCP servers
- How to select specific tools from MCP servers
- How to combine different tool sources
- Understanding the MCP protocol integration

## Next Steps

- Create your own MCP server
- Deploy it as a RemoteMCPServer
- Connect it to this agent configuration

