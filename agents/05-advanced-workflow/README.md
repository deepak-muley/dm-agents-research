# 05 - Advanced Workflow Agent

This example demonstrates an agent with advanced workflow capabilities, including multi-step operations, conditional logic, and complex automation.

## What It Does

This agent demonstrates:
- **Multi-step workflows**: Breaking complex tasks into sequential steps
- **Conditional logic**: Making decisions based on cluster state
- **State management**: Tracking progress through workflows
- **Error handling**: Gracefully handling failures and retries
- **Automation**: Automating repetitive or complex operations

## Example Workflows

### Workflow 1: Cluster Health Check
1. Check all namespaces
2. For each namespace, check pod status
3. Identify any unhealthy pods
4. Generate a health report
5. Provide recommendations

### Workflow 2: Resource Cleanup
1. Identify unused resources
2. Verify they're safe to delete
3. Create a cleanup plan
4. Execute cleanup (with confirmation)
5. Report results

### Workflow 3: Deployment Analysis
1. List all deployments
2. Check resource usage for each
3. Compare against best practices
4. Generate optimization recommendations
5. Create action plan

## Agent Configuration

This agent uses:
- Advanced system prompts with workflow instructions
- Multiple tool integrations
- Conditional reasoning capabilities
- State tracking through conversation context

## Deployment

```bash
# From project root
./kagent-cluster install-agent 05-advanced-workflow
```

## Testing

Try these workflow queries:

**Health Check Workflow:**
- "Perform a complete cluster health check and provide a report"
- "Check all deployments and identify any issues"

**Analysis Workflow:**
- "Analyze all namespaces and recommend optimizations"
- "Compare resource usage across all namespaces and provide insights"

**Automation Workflow:**
- "Find all pods that have been restarting and investigate why"
- "Check for any resources that might be consuming too much memory"

## Learning Points

- Designing multi-step workflows
- Implementing conditional logic in agents
- State management and progress tracking
- Error handling and recovery
- Complex automation patterns
- Combining multiple tools in workflows

## Advanced Features

This agent demonstrates:
- **Workflow orchestration**: Coordinating multiple steps
- **Decision making**: Choosing paths based on conditions
- **Data aggregation**: Collecting and synthesizing information
- **Report generation**: Creating structured outputs
- **Action planning**: Creating and executing plans

## Use Cases

- Automated cluster maintenance
- Health monitoring and alerting
- Resource optimization
- Compliance checking
- Incident response workflows
- Capacity planning

