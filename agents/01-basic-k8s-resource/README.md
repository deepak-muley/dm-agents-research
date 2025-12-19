# 01 - Basic Kubernetes Resource Agent

This is the simplest agent example - a basic Kubernetes resource query agent that uses built-in MCP tools.

## What It Does

This agent can:
- List pods, deployments, services, and other Kubernetes resources
- Get information about available API resources in the cluster
- Answer questions about cluster state
- Query resources across different namespaces

## Agent Configuration

The agent uses:
- **Type**: Declarative (simple YAML configuration)
- **Tools**: Built-in Kubernetes MCP tools from `kagent-tool-server`
  - `k8s_get_resources` - Query Kubernetes resources
  - `k8s_get_available_api_resources` - List available API resources

## Deployment

```bash
# From project root
./kagent-cluster install-agent 01-basic-k8s-resource
```

## Testing

Once deployed, try asking in the dashboard:

**Basic Queries:**
- "What pods are running in the cluster?"
- "List all deployments in the test-app namespace"
- "What services are available?"
- "Show me all namespaces"

**More Specific:**
- "How many pods are running in the default namespace?"
- "What API resources are available in this cluster?"
- "Tell me about the nginx deployment"

## Learning Points

- How to define a basic Declarative agent
- How to use built-in MCP tools
- How system messages guide agent behavior
- Basic Kubernetes resource querying

