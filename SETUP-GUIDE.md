# Complete Setup Guide for Kagent Learning

This guide will walk you through setting up kagent on your kind cluster and verifying it works.

## Prerequisites Check ✅

All prerequisites are already installed:
- ✅ kind (v0.31.0)
- ✅ kubectl (v1.25.2)
- ✅ helm (v3.11.0)
- ✅ kagent CLI (v0.7.7) - installed in `./bin/kagent`

## Using the Unified CLI

This guide uses the **`kagent-cluster`** unified CLI tool. For a quick start, see [QUICK-START.md](./QUICK-START.md) or run `./kagent-cluster help`.

## Step 1: Set Your OpenAI API Key

Create a `.env` file with your OpenAI API key:

```bash
echo "OPENAI_API_KEY=your-openai-api-key-here" > .env
```

**Note:** The `.env` file is git-ignored for security. You can also use other LLM providers (Anthropic, Google Vertex AI, Azure OpenAI, Ollama). See the [kagent documentation](https://kagent.dev/docs/kagent/supported-providers) for configuration.

## Step 2: Create the Cluster

Create a kind cluster for kagent:

```bash
./kagent-cluster create-cluster
```

This will:
- Create a kind cluster named `kagent-learning`
- Set up the kubectl context automatically

## Step 3: Install Kagent

Install kagent with the demo profile (includes preloaded agents and tools):

```bash
./kagent-cluster install-kagent
```

This will:
- Load your API key from `.env` automatically
- Download kagent CLI if needed
- Install kagent with demo profile
- Create the `default` namespace (kagent installs there)
- Set up all kagent components

**Wait for installation to complete** (this may take a few minutes):

```bash
./kagent-cluster watch
```

Press `Ctrl+C` when all pods show `Running` status.

## Step 4: Deploy Test Resources

Deploy some test resources so the agent has something interesting to query:

```bash
./kagent-cluster install-test-resources
```

This creates:
- A `test-app` namespace
- An nginx deployment (2 replicas) in `test-app` namespace
- An nginx service in `test-app` namespace
- A redis deployment in `default` namespace
- A ConfigMap and Secret in `default` namespace

## Step 5: Deploy Your Learning Agent

Deploy the simple Kubernetes resource query agent:

```bash
./kagent-cluster install-resource-agent
```

Verify the agent is created:

```bash
./kagent-cluster status
```

## Step 6: Verify Everything Works

Run the verification command:

```bash
./kagent-cluster verify
```

This will:
- Check cluster connectivity
- Verify kagent is installed
- Check if the agent is deployed
- Verify test resources exist
- Provide next steps

## Step 7: Access the Dashboard

Open the kagent dashboard:

```bash
./kagent-cluster dashboard
```

This will:
- Set up port-forwarding automatically
- Open the dashboard in your browser

**Alternative:** Manual port-forward:

```bash
kubectl -n default port-forward svc/kagent-ui 8001:8080
# Then open http://localhost:8001 in your browser
```

## Step 7: Test the Agent

In the dashboard:

1. Navigate to the "Agents" section
2. Find and click on `k8s-resource-agent`
3. Use the chat interface to ask questions

### Example Questions to Try:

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
- "What resources are using the most resources?"

## Understanding How It Works

### Agent Configuration

The `k8s-resource-agent.yaml` defines:

1. **Agent Type**: `Declarative` - uses a simple YAML configuration
2. **Model Config**: Uses `default-model-config` (configured during installation)
3. **System Message**: Instructs the agent on its role and behavior
4. **Tools**: 
   - `k8s_get_resources`: Lists Kubernetes resources
   - `k8s_get_available_api_resources`: Lists available API resources

### How the Agent Works

1. **User asks a question** in natural language
2. **LLM processes the question** and determines which tools to use
3. **Agent calls the tools** (e.g., `k8s_get_resources`) to query the cluster
4. **Tools return data** from the Kubernetes API
5. **LLM formats the response** in a user-friendly way
6. **User sees the answer** in the dashboard

### What You're Learning

- **Agent Definition**: How to define agents using YAML
- **Tool Integration**: How agents use tools to interact with Kubernetes
- **Natural Language Interface**: How LLMs enable natural language queries
- **Kubernetes API Interaction**: How kagent tools query the Kubernetes API

## Troubleshooting

### Agent not responding?

1. Check agent status:
   ```bash
   ./kagent-cluster status
   kubectl get agent k8s-resource-agent -n default
   kubectl describe agent k8s-resource-agent -n default
   ```

2. Check kagent pods:
   ```bash
   ./kagent-cluster watch
   kubectl get pods -n default | grep kagent
   kubectl logs -n default -l app.kubernetes.io/name=kagent-ui
   ```

3. Verify API key is set:
   ```bash
   cat .env  # Should show OPENAI_API_KEY=...
   ```

### Dashboard not accessible?

1. Check port-forward:
   ```bash
   kubectl get svc -n default | grep kagent-ui
   kubectl port-forward -n default svc/kagent-ui 8001:8080
   ```

2. Try accessing directly:
   ```bash
   curl http://localhost:8001
   ```

### Agent can't see resources?

1. Verify test resources are deployed:
   ```bash
   ./kagent-cluster install-test-resources
   kubectl get pods --all-namespaces
   ```

2. Check agent has correct tools:
   ```bash
   kubectl get agent k8s-resource-agent -n default -o yaml | grep -A 10 tools
   ```

## Next Steps

Once you're comfortable with this simple agent:

1. **Explore More Tools**: Add more Kubernetes tools or MCP tools
2. **Custom Tools**: Create your own HTTP tools
3. **Multi-Agent**: Try agent-to-agent (A2A) communication
4. **Advanced Workflows**: Build complex automation workflows

## Resources

- [Kagent Documentation](https://kagent.dev/docs/kagent)
- [First Agent Guide](https://kagent.dev/docs/kagent/getting-started/first-agent)
- [MCP Tools Guide](https://kagent.dev/docs/kagent/getting-started/first-mcp-tool)
- [Examples](https://kagent.dev/docs/kagent/examples)

## Cleanup

When you're done learning:

```bash
# Delete the kind cluster
./kagent-cluster cleanup

# Or keep it for more experiments!
```

