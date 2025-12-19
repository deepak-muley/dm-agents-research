# Agent Examples

This directory contains structured examples of different types of kagent agents, each demonstrating specific capabilities and patterns.

## 📁 Agent Examples

### [01 - Basic Kubernetes Resource Agent](./01-basic-k8s-resource/)
**The simplest agent** - A basic Kubernetes resource query agent using built-in MCP tools.

**What you'll learn:**
- Basic Declarative agent configuration
- Using built-in Kubernetes MCP tools
- System message design
- Simple resource querying

**Deploy:**
```bash
./kagent-cluster install-agent 01-basic-k8s-resource
```

---

### [02 - Custom MCP Tools Agent](./02-mcp-tools/)
**Extending with custom tools** - An agent that demonstrates how to integrate custom MCP (Model Context Protocol) tools.

**What you'll learn:**
- Configuring multiple MCP servers
- Selecting specific tools from MCP servers
- Combining built-in and custom tools
- MCP protocol integration

**Deploy:**
```bash
./kagent-cluster install-agent 02-mcp-tools
```

---

### [03 - HTTP Tools Agent](./03-http-tools/)
**External API integration** - An agent that uses HTTP tools to call external APIs and services.

**What you'll learn:**
- Configuring HTTP tools
- Setting up authentication
- Handling HTTP methods and parameters
- Integrating external services

**Deploy:**
```bash
./kagent-cluster install-agent 03-http-tools
```

---

### [04 - Multi-Agent System (A2A)](./04-multi-agent/)
**Agent-to-agent communication** - Multiple agents working together, demonstrating A2A (Agent-to-Agent) communication patterns.

**What you'll learn:**
- Multi-agent system design
- Agent-to-agent communication
- Task delegation and orchestration
- Specialization patterns
- Coordinating complex workflows

**Deploy:**
```bash
./kagent-cluster install-agent 04-multi-agent
```

This deploys:
- `coordinator-agent` - Main orchestrator
- `kubernetes-specialist` - Kubernetes expert
- `analytics-agent` - Analysis specialist

---

### [05 - Advanced Workflow Agent](./05-advanced-workflow/)
**Complex automation** - An agent with advanced workflow capabilities including multi-step operations, conditional logic, and automation.

**What you'll learn:**
- Multi-step workflow design
- Conditional logic and decision making
- State management
- Error handling and recovery
- Complex automation patterns

**Deploy:**
```bash
./kagent-cluster install-agent 05-advanced-workflow
```

---

## 🚀 Quick Start

1. **List available agents:**
   ```bash
   ./kagent-cluster list-agents
   ```

2. **Deploy an agent:**
   ```bash
   ./kagent-cluster install-agent <agent-name>
   ```

3. **View agent details:**
   ```bash
   cat agents/<agent-name>/README.md
   ```

4. **Open dashboard and test:**
   ```bash
   ./kagent-cluster dashboard
   ```

## 📚 Learning Path

We recommend exploring agents in this order:

1. **Start Simple** → `01-basic-k8s-resource`
   - Understand basic agent concepts
   - Learn about Declarative agents
   - Get familiar with MCP tools

2. **Extend Tools** → `02-mcp-tools` or `03-http-tools`
   - Learn to add custom capabilities
   - Understand tool integration
   - Explore different tool types

3. **Multi-Agent** → `04-multi-agent`
   - Learn agent-to-agent communication
   - Understand orchestration patterns
   - See specialization in action

4. **Advanced** → `05-advanced-workflow`
   - Build complex workflows
   - Implement automation
   - Handle advanced scenarios

## 🛠️ Structure

Each agent example follows this structure:

```
agents/
├── <agent-name>/
│   ├── README.md          # Detailed documentation
│   ├── agent.yaml         # Agent configuration (or multiple YAMLs)
│   └── ...                # Additional files if needed
```

## 📖 Documentation

Each agent example includes:
- **README.md** - Detailed explanation, use cases, and learning points
- **agent.yaml** - Complete agent configuration
- **Examples** - Test questions and scenarios

## 🔧 Customization

Feel free to:
- Copy and modify agent configurations
- Combine patterns from different examples
- Create your own agent examples
- Share improvements back to the project

## 📝 Notes

- All agents use the shared `kagent-cluster` CLI tool
- Agents are deployed to the `default` namespace by default
- Test resources are shared across all agents
- Each agent can be deployed independently

## 🎯 Next Steps

After exploring these examples:
- Build your own custom agents
- Integrate with your own MCP servers
- Create domain-specific agents
- Design multi-agent systems for your use cases

