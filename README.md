# Kagent Learning Project

This project contains a simple kagent example to learn kagent on a kind cluster.

## 🎯 Unified CLI Tool

All operations are managed through the **`kagent-cluster`** command-line tool:

```bash
./kagent-cluster <command>
```

### Available Commands

- `create-cluster` - Create a new kind cluster
- `install-kagent` - Install kagent in the cluster
- `install-resource-agent` - Deploy the k8s-resource-agent
- `install-test-resources` - Deploy test resources (nginx, redis, etc.)
- `verify` - Verify the setup and show status
- `watch` - Watch kagent pods (like kubectl get pods -w)
- `dashboard` - Open the kagent dashboard
- `test` - Show test questions for the agent
- `status` - Show cluster and kagent status
- `cleanup` - Delete the kind cluster
- `help` - Show help message

### 🚀 Quick Start

**Complete setup from scratch:**

```bash
# 1. Create cluster
./kagent-cluster create-cluster

# 2. Install kagent (uses API key from .env)
./kagent-cluster install-kagent

# 3. Deploy test resources
./kagent-cluster install-test-resources

# 4. Deploy your agent
./kagent-cluster install-resource-agent

# 5. Verify everything
./kagent-cluster verify

# 6. Open dashboard
./kagent-cluster dashboard
```

**Quick status check:**

```bash
./kagent-cluster status
```

**Watch installation progress:**

```bash
./kagent-cluster watch
```

## ✅ Current Status

Run `./kagent-cluster status` to see current cluster state, or `./kagent-cluster verify` for detailed verification.

## 📁 Project Files

- **`kagent-cluster`** - ⭐ **Main CLI tool** - Unified command-line interface for all operations
- **`k8s-resource-agent.yaml`** - Simple Kubernetes resource query agent
- **`test-resources.yaml`** - Test resources (nginx, redis, configmaps) to verify agent works
- **`.env`** - API key storage (git-ignored, auto-loaded by CLI)
- **`SETUP-GUIDE.md`** - Complete detailed setup guide with troubleshooting
- **`QUICK-START.md`** - Quick start guide

### Legacy Scripts (deprecated, use `kagent-cluster` instead)

- `install-kagent.sh` → Use `./kagent-cluster install-kagent`
- `verify-agent.sh` → Use `./kagent-cluster verify`
- `setup-kind-cluster.sh` → Use `./kagent-cluster create-cluster`

## 🤖 Simple Agent: Kubernetes Resource Query Agent

The `k8s-resource-agent.yaml` defines a simple agent that can:
- List pods, deployments, services, and other Kubernetes resources
- Get information about available API resources in the cluster
- Answer questions about cluster state
- Query resources across different namespaces

### Example Questions to Ask

Once the agent is deployed and you're in the dashboard, try asking:

**Basic Queries:**
- "What pods are running in the cluster?"
- "List all deployments in the test-app namespace"
- "What services are available?"
- "Show me all namespaces"

**More Specific:**
- "How many pods are running in the default namespace?"
- "What API resources are available in this cluster?"
- "Tell me about the nginx deployment"
- "What's the status of pods in the test-app namespace?"

**Advanced:**
- "Compare the number of pods in default namespace vs test-app namespace"

## Learning Path

1. **Start Simple**: Use the provided `k8s-resource-agent.yaml` to understand basic agent configuration
2. **Explore Tools**: Check what other built-in Kubernetes tools are available
3. **Add Custom Tools**: Learn to add MCP tools or custom HTTP tools
4. **Multi-Agent**: Explore agent-to-agent (A2A) communication
5. **Advanced**: Build more complex workflows and automations

## Resources

- [Kagent Documentation](https://kagent.dev/docs/kagent)
- [First Agent Guide](https://kagent.dev/docs/kagent/getting-started/first-agent)
- [MCP Tools Guide](https://kagent.dev/docs/kagent/getting-started/first-mcp-tool)
- [Examples](https://kagent.dev/docs/kagent/examples)

