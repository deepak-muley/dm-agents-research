# 04 - Multi-Agent System (A2A Communication)

This example demonstrates agent-to-agent (A2A) communication, where multiple agents work together to solve complex tasks.

## What It Does

This example includes multiple agents that can communicate with each other:
- **Coordinator Agent**: Orchestrates tasks and delegates to specialist agents
- **Kubernetes Specialist Agent**: Handles all Kubernetes-related queries
- **Analytics Agent**: Performs analysis and reporting tasks

Agents can:
- Delegate tasks to other agents
- Request information from other agents
- Coordinate complex workflows
- Specialize in different domains

## Agent Architecture

```
User Query
    ↓
Coordinator Agent (orchestrates)
    ├──→ Kubernetes Specialist (handles K8s queries)
    ├──→ Analytics Agent (performs analysis)
    └──→ Returns combined results
```

## Deployment

```bash
# From project root
# Deploy all agents in the multi-agent system
./kagent-cluster install-agent 04-multi-agent
```

This will deploy:
- `coordinator-agent` - Main orchestrator
- `kubernetes-specialist` - Kubernetes expert
- `analytics-agent` - Analysis specialist

## How A2A Communication Works

1. **User asks a question** to the coordinator agent
2. **Coordinator analyzes** the request and determines which specialist(s) to involve
3. **Coordinator delegates** to appropriate specialist agents
4. **Specialists respond** with their findings
5. **Coordinator synthesizes** responses and provides final answer

## Example Scenarios

**Scenario 1: Complex Kubernetes Analysis**
- User: "Analyze the cluster and tell me which namespace has the most pods and why"
- Coordinator → Kubernetes Specialist: "Get pod counts per namespace"
- Coordinator → Analytics Agent: "Analyze the data and provide insights"
- Coordinator: Combines results and provides answer

**Scenario 2: Multi-Domain Query**
- User: "Check the cluster health and compare it with last week's metrics"
- Coordinator delegates to multiple agents
- Combines Kubernetes data with historical analysis

## Learning Points

- How to design multi-agent systems
- Agent-to-agent communication patterns
- Task delegation and orchestration
- Specialization and domain expertise
- Coordinating complex workflows

## Testing

1. Deploy all agents
2. Open dashboard and select the `coordinator-agent`
3. Try complex queries that require multiple agents:
   - "Analyze the cluster and provide recommendations"
   - "Compare resource usage across namespaces"
   - "What's the health status of all deployments?"

## Configuration

Each agent is configured to:
- Know about other agents in the system
- Have specific capabilities and tools
- Communicate through kagent's A2A protocol

