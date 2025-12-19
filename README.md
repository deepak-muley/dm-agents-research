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
- `install-agent [name]` - Deploy an agent (list available if no name)
- `install-resource-agent` - Deploy the basic k8s-resource-agent (legacy)
- `list-agents` - List all available agent examples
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

# 4. Deploy an agent (list available agents first)
./kagent-cluster list-agents
./kagent-cluster install-agent 01-basic-k8s-resource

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

## 📁 Project Structure

- **`kagent-cluster`** - ⭐ **Main CLI tool** - Unified command-line interface for all operations
- **`agents/`** - 📚 **Agent Examples** - Structured examples of different agent types
  - `01-basic-k8s-resource/` - Basic Kubernetes resource query agent
  - `02-mcp-tools/` - Custom MCP tools integration
  - `03-http-tools/` - HTTP tools for external APIs
  - `04-multi-agent/` - Multi-agent system with A2A communication
  - `05-advanced-workflow/` - Advanced workflow automation
- **`test-resources.yaml`** - Test resources (nginx, redis, configmaps) to verify agents
- **`.env`** - API key storage (git-ignored, auto-loaded by CLI)
- **`SETUP-GUIDE.md`** - Complete detailed setup guide with troubleshooting
- **`QUICK-START.md`** - Quick start guide

## 🤖 Agent Examples

This project includes **5 different agent examples** organized in the `agents/` directory, each demonstrating different capabilities:

### Quick Overview

1. **[01 - Basic Kubernetes Resource Agent](agents/01-basic-k8s-resource/)** 
   - Simplest example - basic K8s resource queries
   - Perfect starting point

2. **[02 - Custom MCP Tools Agent](agents/02-mcp-tools/)**
   - Extend agents with custom MCP tools
   - Multiple MCP server integration

3. **[03 - HTTP Tools Agent](agents/03-http-tools/)**
   - Call external APIs and services
   - HTTP-based integrations

4. **[04 - Multi-Agent System (A2A)](agents/04-multi-agent/)**
   - Agent-to-agent communication
   - Coordinated multi-agent workflows

5. **[05 - Advanced Workflow Agent](agents/05-advanced-workflow/)**
   - Complex multi-step workflows
   - Automation and conditional logic

### Explore Agents

```bash
# List all available agents
./kagent-cluster list-agents

# View agent details
cat agents/01-basic-k8s-resource/README.md

# Deploy an agent
./kagent-cluster install-agent 01-basic-k8s-resource
```

See **[agents/README.md](agents/README.md)** for detailed documentation on all agent examples.

## Learning Path

1. **Start Simple** → `01-basic-k8s-resource`
   - Understand basic agent configuration
   - Learn about Declarative agents and MCP tools

2. **Extend Tools** → `02-mcp-tools` or `03-http-tools`
   - Add custom capabilities
   - Understand tool integration patterns

3. **Multi-Agent** → `04-multi-agent`
   - Learn agent-to-agent communication
   - Understand orchestration patterns

4. **Advanced** → `05-advanced-workflow`
   - Build complex workflows
   - Implement automation

## Resources

- [Kagent Documentation](https://kagent.dev/docs/kagent)
- [First Agent Guide](https://kagent.dev/docs/kagent/getting-started/first-agent)
- [MCP Tools Guide](https://kagent.dev/docs/kagent/getting-started/first-mcp-tool)
- [Examples](https://kagent.dev/docs/kagent/examples)

