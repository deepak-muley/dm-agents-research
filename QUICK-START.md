# Quick Start - Get Your Agent Running in 5 Minutes

## 🎯 Using the Unified CLI

All operations are managed through the **`kagent-cluster`** command:

```bash
./kagent-cluster <command>
```

## ✅ What's Already Done

Run `./kagent-cluster status` to check current state, or see below for setup steps.

## 🚀 Complete Setup (5 Steps)

### Step 1: Create Cluster

```bash
./kagent-cluster create-cluster
```

### Step 2: Install Kagent

Your API key is already saved in `.env`. Just run:

```bash
./kagent-cluster install-kagent
```

**Watch the installation progress** (in another terminal):

```bash
./kagent-cluster watch
```

Wait until all pods show `Running` status, then press `Ctrl+C`.

### Step 3: Deploy Test Resources

```bash
./kagent-cluster install-test-resources
```

### Step 4: Deploy Your Agent

```bash
./kagent-cluster install-resource-agent
```

### Step 5: Verify & Test

```bash
# Verify everything
./kagent-cluster verify

# Open dashboard
./kagent-cluster dashboard

# See test questions
./kagent-cluster test
```

## 🎉 Test Your Agent!

In the dashboard:
1. Click on "Agents" in the sidebar
2. Find `k8s-resource-agent` and click on it
3. Try asking: **"What pods are running in the cluster?"**

The agent should list all the pods, including:
- nginx pods in `test-app` namespace
- redis pod in `default` namespace
- system pods in `kube-system`

## 🧪 Test Questions to Try

Once your agent is working, try these questions:

1. **"What pods are running in the cluster?"**
2. **"List all deployments in the test-app namespace"**
3. **"How many pods are in the default namespace?"**
4. **"What services are available?"**
5. **"Show me all namespaces"**
6. **"What API resources are available in this cluster?"**

## 🎓 What You're Learning

This simple agent demonstrates:

1. **Agent Definition**: How to define agents using YAML
2. **Tool Integration**: How agents use Kubernetes tools (`k8s_get_resources`, `k8s_get_available_api_resources`)
3. **Natural Language Interface**: How LLMs enable natural language queries to Kubernetes
4. **Real-time Cluster Queries**: The agent queries your actual cluster in real-time

## 🐛 Troubleshooting

**Agent not showing up?**
```bash
kubectl get agents -n kagent
kubectl describe agent k8s-resource-agent -n kagent
```

**Dashboard not opening?**
```bash
# Manual port-forward
kubectl -n kagent port-forward svc/kagent 8001:80
# Then open http://localhost:8001
```

**Agent not responding?**
- Check if pods are running: `kubectl get pods -n kagent`
- Check logs: `kubectl logs -n kagent -l app=kagent`

## 📚 Next Steps After This Works

1. **Explore More Tools**: Add more Kubernetes tools to your agent
2. **Custom Tools**: Create your own HTTP tools or MCP tools
3. **Multi-Agent**: Try agent-to-agent communication
4. **Read the Full Guide**: See [SETUP-GUIDE.md](./SETUP-GUIDE.md) for detailed explanations

## 🎉 Success!

If your agent can answer questions about your cluster, you've successfully:
- Set up kagent on Kubernetes
- Created your first AI agent
- Verified it works with real cluster data

Congratulations! You're now ready to explore more advanced kagent features.

