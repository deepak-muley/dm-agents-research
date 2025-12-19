# kagent-cluster CLI Reference

Unified command-line tool for managing your kagent learning environment.

## Usage

```bash
./kagent-cluster <command> [options]
```

## Commands

### `create-cluster`

Create a new kind cluster for kagent learning.

```bash
./kagent-cluster create-cluster
```

**What it does:**
- Checks for prerequisites (kind, kubectl, helm)
- Creates a kind cluster named `kagent-learning` (or value of `KAGENT_CLUSTER_NAME`)
- Sets up kubectl context

**Environment Variables:**
- `KAGENT_CLUSTER_NAME` - Cluster name (default: `kagent-learning`)

---

### `install-kagent`

Install kagent in the cluster using API key from `.env` file.

```bash
./kagent-cluster install-kagent
```

**What it does:**
- Loads `OPENAI_API_KEY` from `.env` file
- Downloads kagent CLI if needed
- Installs kagent with demo profile
- Creates all necessary Kubernetes resources

**Requirements:**
- `.env` file with `OPENAI_API_KEY` set
- Cluster must exist (run `create-cluster` first)

---

### `install-resource-agent`

Deploy the k8s-resource-agent to the cluster.

```bash
./kagent-cluster install-resource-agent
```

**What it does:**
- Applies `k8s-resource-agent.yaml` to the cluster
- Creates the agent resource

**Requirements:**
- Kagent must be installed
- `k8s-resource-agent.yaml` file must exist

---

### `install-test-resources`

Deploy test resources (nginx, redis, configmaps, secrets) for testing.

```bash
./kagent-cluster install-test-resources
```

**What it does:**
- Applies `test-resources.yaml` to the cluster
- Creates test-app namespace
- Deploys nginx and redis deployments
- Creates services, configmaps, and secrets

---

### `verify`

Verify the setup and show detailed status.

```bash
./kagent-cluster verify
```

**What it checks:**
1. Cluster connectivity
2. Kagent installation status
3. Agent deployment status
4. Test resources availability
5. Shows next steps

---

### `watch`

Watch kagent pods in real-time (like `kubectl get pods -w`).

```bash
./kagent-cluster watch
```

**What it does:**
- Monitors pods in the kagent namespace
- Updates in real-time
- Press Ctrl+C to stop

---

### `dashboard`

Open the kagent dashboard in your browser.

```bash
./kagent-cluster dashboard
```

**What it does:**
- Starts port-forwarding automatically
- Opens dashboard in default browser
- Uses kagent CLI's built-in dashboard command

---

### `test`

Show example questions to test your agent.

```bash
./kagent-cluster test
```

**What it shows:**
- List of example questions to ask the agent
- Basic and advanced query examples
- Instructions to open dashboard

---

### `status`

Show quick status of cluster and kagent.

```bash
./kagent-cluster status
```

**What it shows:**
- Cluster information
- Kagent pods status
- Deployed agents list
- Resource counts (pods, deployments, services)

---

### `cleanup`

Delete the kind cluster.

```bash
./kagent-cluster cleanup
```

**What it does:**
- Prompts for confirmation
- Deletes the kind cluster
- Cleans up all resources

---

### `help`

Show help message with all available commands.

```bash
./kagent-cluster help
# or
./kagent-cluster --help
# or
./kagent-cluster -h
```

---

## Environment Variables

- `KAGENT_CLUSTER_NAME` - Name of the kind cluster (default: `kagent-learning`)
- `KAGENT_NAMESPACE` - Kubernetes namespace for kagent (default: `default`)
- `OPENAI_API_KEY` - OpenAI API key (loaded from `.env` file)

## Complete Workflow Example

```bash
# 1. Create cluster
./kagent-cluster create-cluster

# 2. Install kagent
./kagent-cluster install-kagent

# 3. Watch installation (in another terminal)
./kagent-cluster watch

# 4. Deploy test resources
./kagent-cluster install-test-resources

# 5. Deploy agent
./kagent-cluster install-resource-agent

# 6. Verify setup
./kagent-cluster verify

# 7. Open dashboard
./kagent-cluster dashboard

# 8. See test questions
./kagent-cluster test

# 9. Check status anytime
./kagent-cluster status

# 10. Cleanup when done
./kagent-cluster cleanup
```

## Troubleshooting

**Command not found:**
- Make sure `kagent-cluster` is executable: `chmod +x kagent-cluster`

**Cluster connection errors:**
- Run `./kagent-cluster create-cluster` to ensure cluster exists
- Check kubectl context: `kubectl config current-context`

**API key errors:**
- Ensure `.env` file exists with `OPENAI_API_KEY=your-key`
- Check file permissions: `ls -la .env`

**Installation taking long:**
- This is normal! Kagent pulls several container images
- Use `./kagent-cluster watch` to monitor progress
- Installation typically takes 3-5 minutes

