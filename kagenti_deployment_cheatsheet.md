# Kagenti Deployment Cheatsheet

Complete guide for deploying agents and MCP tools in Kagenti using UI or kubectl.

## Table of Contents

- [Prerequisites](#prerequisites)
- [UI Deployment](#ui-deployment)
  - [Deploy Agent (UI - With Build)](#deploy-agent-ui---with-build)
  - [Deploy Agent (UI - Pre-built Image)](#deploy-agent-ui---pre-built-image)
  - [Deploy MCP Tool (UI - With Build)](#deploy-mcp-tool-ui---with-build)
  - [Deploy MCP Tool (UI - Pre-built Image)](#deploy-mcp-tool-ui---pre-built-image)
- [kubectl Deployment](#kubectl-deployment)
  - [Deploy Agent (kubectl - With Build)](#deploy-agent-kubectl---with-build)
  - [Deploy Agent (kubectl - Pre-built Image)](#deploy-agent-kubectl---pre-built-image)
  - [Deploy MCP Tool (kubectl - With Build)](#deploy-mcp-tool-kubectl---with-build)
  - [Deploy MCP Tool (kubectl - Pre-built Image)](#deploy-mcp-tool-kubectl---pre-built-image)
- [MCP Gateway Registration](#mcp-gateway-registration)
- [Common Troubleshooting](#common-troubleshooting)

---

## Prerequisites

### Required Secrets

**1. Create GitHub token secret (for building from source):**
```bash
kubectl create secret generic github-token-secret \
  --from-literal=user=<your-github-username> \
  --from-literal=token=<your-github-token> \
  -n <your-namespace>
```

**2. Create API key secrets (for agents/tools that need them):**
```bash
# OpenAI API Key
kubectl create secret generic openai-secret \
  --from-literal=apikey=<your-openai-api-key> \
  -n <your-namespace>

# Slack API Key (if using Slack tools)
kubectl create secret generic slack-secret \
  --from-literal=apikey=<your-slack-api-key> \
  -n <your-namespace>
```

### Enable Namespace for Kagenti

```bash
kubectl label namespace <your-namespace> kagenti-enabled=true
```

### Verify Kagenti Platform is Running

```bash
kubectl get deployment -n kagenti-system kagenti-platform-operator
kubectl get deployment -n mcp-system mcp-broker-router
```

---

## UI Deployment

Access the Kagenti UI at `http://kagenti-ui.localtest.me:8080` (or your configured URL).

### Deploy Agent (UI - With Build)

**Steps:**

1. Navigate to **"Import New Agent"** page
2. Fill in the form:
   - **Agent Name**: `my-weather-agent` (must be DNS-compatible)
   - **Namespace**: Select from enabled namespaces (e.g., `team1`)
   - **Protocol**: `a2a`
   - **Framework**: `LangGraph` (or your framework)
   - **Build from Source**: ✅ **Enabled**
   - **Repository URL**: `github.com/kagenti/agent-examples`
   - **Branch/Revision**: `main`
   - **Subfolder Path**: `a2a/weather_service` (or your agent path)
   - **Image Tag**: `v0.0.1`
   - **Registry**: Select `Local Registry` or configure external registry
   - **Build Mode**: `dev-local` (for local registry) or `dev-external` (for external registry)

3. **Environment Variables** (optional):
   - The UI automatically includes default env vars
   - Add additional vars as needed (e.g., `OPENAI_API_KEY` from secret)
   - Use JSON format for secret references:
     ```json
     {"secretKeyRef": {"name": "openai-secret", "key": "apikey"}}
     ```

4. Click **"Import Agent"**

5. Monitor the build:
   ```bash
   kubectl get pipelinerun -n <namespace> -w
   kubectl logs -n <namespace> -l tekton.dev/pipelineRun=<run-name> -f
   ```

6. Verify deployment:
   ```bash
   kubectl get component my-weather-agent -n <namespace>
   kubectl get deployment my-weather-agent -n <namespace>
   kubectl get pods -n <namespace> -l app=my-weather-agent
   ```

### Deploy Agent (UI - Pre-built Image)

**Steps:**

1. Navigate to **"Import New Agent"** page
2. Fill in the form:
   - **Agent Name**: `my-prebuilt-agent`
   - **Namespace**: Select from enabled namespaces
   - **Protocol**: `a2a`
   - **Framework**: Select appropriate framework
   - **Build from Source**: ❌ **Disabled**
   - **Image URL**: `docker.io/myorg/my-agent:latest` (full image path)
   - **Image Pull Policy**: `Always` or `IfNotPresent`

3. **Image Pull Secret** (if using private registry):
   - Create secret first:
     ```bash
     kubectl create secret docker-registry my-registry-secret \
       --docker-server=docker.io \
       --docker-username=<username> \
       --docker-password=<password> \
       -n <namespace>
     ```
   - Reference in UI or add to Component spec

4. **Environment Variables**:
   - Add required env vars for your agent

5. Click **"Import Agent"**

6. Verify deployment:
   ```bash
   kubectl get component my-prebuilt-agent -n <namespace>
   kubectl get deployment my-prebuilt-agent -n <namespace>
   ```

### Deploy MCP Tool (UI - With Build)

**Steps:**

1. Navigate to **"Import New Tool"** page
2. Fill in the form:
   - **Tool Name**: `my-weather-tool`
   - **Namespace**: Select from enabled namespaces
   - **Protocol**: `streamable_http` or `sse`
   - **Framework**: `Python` (or your framework)
   - **Build from Source**: ✅ **Enabled**
   - **Repository URL**: `github.com/kagenti/agent-examples`
   - **Branch/Revision**: `main`
   - **Subfolder Path**: `mcp/weather_tool` (or your tool path)
   - **Image Tag**: `v0.0.1`
   - **Registry**: Select registry type
   - **Build Mode**: `custom` or `dev-local`

3. **Environment Variables**:
   - Default env vars are auto-included
   - Add tool-specific vars (e.g., API keys)

4. Click **"Import Tool"**

5. Monitor build and verify deployment (same as agent)

6. **Register with MCP Gateway** (see [MCP Gateway Registration](#mcp-gateway-registration))

### Deploy MCP Tool (UI - Pre-built Image)

**Steps:**

1. Navigate to **"Import New Tool"** page
2. Fill in the form:
   - **Tool Name**: `my-prebuilt-tool`
   - **Namespace**: Select from enabled namespaces
   - **Protocol**: `streamable_http`
   - **Framework**: `Python`
   - **Build from Source**: ❌ **Disabled**
   - **Image URL**: `docker.io/myorg/my-tool:latest`

3. Add environment variables as needed

4. Click **"Import Tool"**

5. **Register with MCP Gateway** (see [MCP Gateway Registration](#mcp-gateway-registration))

---

## kubectl Deployment

### Deploy Agent (kubectl - With Build)

**Create Component YAML:**

```yaml
apiVersion: kagenti.operator.dev/v1alpha1
kind: Component
metadata:
  name: weather-service
  namespace: team1
  labels:
    kagenti.io/type: agent
    kagenti.io/protocol: a2a
    kagenti.io/framework: LangGraph
    app.kubernetes.io/created-by: kubectl
    app.kubernetes.io/name: kagenti-operator
spec:
  description: "Weather service agent built from source"
  suspend: false  # Set to true to prevent immediate deployment

  # Build configuration
  agent:
    build:
      mode: dev-local  # or dev-external
      cleanupAfterBuild: true
      pipeline:
        namespace: team1
        parameters:
          - name: SOURCE_REPO_SECRET
            value: github-token-secret
          - name: repo-url
            value: github.com/kagenti/agent-examples
          - name: revision
            value: main
          - name: subfolder-path
            value: a2a/weather_service
          - name: image
            value: registry.cr-system.svc.cluster.local:5000/weather-service:v0.0.1
        steps:
          - name: github-clone
            configMap: github-clone-step
            enabled: true
          - name: folder-verification
            configMap: check-subfolder-step
            enabled: true
          - name: kaniko-build
            configMap: kaniko-docker-build-step-local
            enabled: true

  # Deployment configuration
  deployer:
    name: weather-service
    namespace: team1
    deployAfterBuild: true

    # Environment variables
    env:
      - name: PORT
        value: "8000"
      - name: HOST
        value: "0.0.0.0"
      - name: OTEL_EXPORTER_OTLP_ENDPOINT
        value: http://otel-collector.kagenti-system.svc.cluster.local:8335
      - name: KEYCLOAK_URL
        value: http://keycloak.keycloak.svc.cluster.local:8080
      - name: UV_CACHE_DIR
        value: /app/.cache/uv
      - name: OPENAI_API_KEY
        valueFrom:
          secretKeyRef:
            name: openai-secret
            key: apikey
      - name: LLM_API_KEY
        valueFrom:
          secretKeyRef:
            name: openai-secret
            key: apikey
      - name: LLM_API_BASE
        value: https://api.openai.com/v1
      - name: LLM_MODEL
        value: gpt-4o-mini-2024-07-18
      - name: GITHUB_SECRET_NAME
        value: github-token-secret

    # Kubernetes deployment spec
    kubernetes:
      imageSpec:
        image: weather-service
        imageTag: v0.0.1
        imageRegistry: registry.cr-system.svc.cluster.local:5000
        imagePullPolicy: Always

      containerPorts:
        - name: http
          containerPort: 8000
          protocol: TCP

      servicePorts:
        - name: http
          port: 8000
          targetPort: 8000
          protocol: TCP

      resources:
        limits:
          cpu: "500m"
          memory: "1Gi"
        requests:
          cpu: "100m"
          memory: "256Mi"

      # Optional: Volumes for caching
      volumes:
        - name: cache
          emptyDir: {}
        - name: marvin
          emptyDir: {}

      volumeMounts:
        - name: cache
          mountPath: /app/.cache
        - name: marvin
          mountPath: /.marvin
```

**Deploy:**

```bash
kubectl apply -f weather-agent.yaml
```

**Monitor build:**

```bash
# Watch PipelineRuns
kubectl get pipelinerun -n team1 -w

# View build logs
kubectl logs -n team1 -l tekton.dev/pipelineRun=<run-name> -f

# Check Component status
kubectl get component weather-service -n team1 -o yaml
```

**Verify deployment:**

```bash
kubectl get deployment weather-service -n team1
kubectl get pods -n team1 -l app=weather-service
kubectl logs -n team1 deployment/weather-service
```

### Deploy Agent (kubectl - Pre-built Image)

**Create Component YAML (minimal, no build):**

```yaml
apiVersion: kagenti.operator.dev/v1alpha1
kind: Component
metadata:
  name: prebuilt-agent
  namespace: team1
  labels:
    kagenti.io/type: agent
    kagenti.io/protocol: a2a
    kagenti.io/framework: LangGraph
spec:
  description: "Pre-built agent from Docker Hub"
  suspend: false

  deployer:
    name: prebuilt-agent
    namespace: team1
    deployAfterBuild: false  # No build step

    env:
      - name: PORT
        value: "8000"
      - name: HOST
        value: "0.0.0.0"
      - name: OTEL_EXPORTER_OTLP_ENDPOINT
        value: http://otel-collector.kagenti-system.svc.cluster.local:8335
      - name: OPENAI_API_KEY
        valueFrom:
          secretKeyRef:
            name: openai-secret
            key: apikey

    kubernetes:
      imageSpec:
        image: myorg/my-agent  # Image name without registry
        imageTag: latest
        imageRegistry: docker.io  # or leave empty for Docker Hub
        imagePullPolicy: Always
        # Optional: for private registries
        imagePullSecrets:
          - name: my-registry-secret

      containerPorts:
        - name: http
          containerPort: 8000
          protocol: TCP

      servicePorts:
        - name: http
          port: 8000
          targetPort: 8000
          protocol: TCP

      resources:
        limits:
          cpu: "500m"
          memory: "1Gi"
        requests:
          cpu: "100m"
          memory: "256Mi"
```

**Deploy:**

```bash
kubectl apply -f prebuilt-agent.yaml
```

**Verify:**

```bash
kubectl get component prebuilt-agent -n team1
kubectl get deployment prebuilt-agent -n team1
kubectl get pods -n team1 -l app=prebuilt-agent
```

### Deploy MCP Tool (kubectl - With Build)

**Create Component YAML:**

```yaml
apiVersion: kagenti.operator.dev/v1alpha1
kind: Component
metadata:
  name: weather-tool
  namespace: team1
  labels:
    kagenti.io/type: tool
    kagenti.io/protocol: streamable_http
    kagenti.io/framework: Python
    app.kubernetes.io/created-by: kubectl
    app.kubernetes.io/name: kagenti-operator
spec:
  description: "Weather MCP tool built from source"
  suspend: false

  # Tool-specific build configuration
  tool:
    toolType: MCP
    build:
      mode: custom
      cleanupAfterBuild: true
      pipeline:
        namespace: team1
        parameters:
          - name: SOURCE_REPO_SECRET
            value: github-token-secret
          - name: repo-url
            value: github.com/kagenti/agent-examples
          - name: revision
            value: main
          - name: subfolder-path
            value: mcp/weather_tool
          - name: image
            value: registry.cr-system.svc.cluster.local:5000/weather-tool:v0.0.1
        steps:
          - name: github-clone
            configMap: github-clone-step
            enabled: true
          - name: folder-verification
            configMap: check-subfolder-step
            enabled: true
          - name: kaniko-build
            configMap: kaniko-docker-build-step-local
            enabled: true

  deployer:
    name: weather-tool
    namespace: team1
    deployAfterBuild: true

    env:
      - name: PORT
        value: "8000"
      - name: HOST
        value: "0.0.0.0"
      - name: OTEL_EXPORTER_OTLP_ENDPOINT
        value: http://otel-collector.kagenti-system.svc.cluster.local:8335
      - name: KEYCLOAK_URL
        value: http://keycloak.keycloak.svc.cluster.local:8080
      - name: UV_CACHE_DIR
        value: /app/.cache/uv
      - name: MCP_URL
        value: http://weather-tool:8000/mcp

    kubernetes:
      imageSpec:
        image: weather-tool
        imageTag: v0.0.1
        imageRegistry: registry.cr-system.svc.cluster.local:5000
        imagePullPolicy: Always

      containerPorts:
        - name: http
          containerPort: 8000
          protocol: TCP

      servicePorts:
        - name: http
          port: 8000
          targetPort: 8000
          protocol: TCP

      resources:
        limits:
          cpu: "500m"
          memory: "1Gi"
        requests:
          cpu: "100m"
          memory: "256Mi"

      volumes:
        - name: cache
          emptyDir: {}

      volumeMounts:
        - name: cache
          mountPath: /app/.cache
```

**Deploy:**

```bash
kubectl apply -f weather-tool.yaml
```

**Monitor and verify (same as agent)**

**Next: Register with MCP Gateway** (see next section)

### Deploy MCP Tool (kubectl - Pre-built Image)

**Create Component YAML:**

```yaml
apiVersion: kagenti.operator.dev/v1alpha1
kind: Component
metadata:
  name: prebuilt-tool
  namespace: team1
  labels:
    kagenti.io/type: tool
    kagenti.io/protocol: streamable_http
    kagenti.io/framework: Python
spec:
  description: "Pre-built MCP tool"
  suspend: false

  tool:
    toolType: MCP

  deployer:
    name: prebuilt-tool
    namespace: team1
    deployAfterBuild: false

    env:
      - name: PORT
        value: "8000"
      - name: HOST
        value: "0.0.0.0"
      - name: MCP_URL
        value: http://prebuilt-tool:8000/mcp

    kubernetes:
      imageSpec:
        image: myorg/my-mcp-tool
        imageTag: latest
        imageRegistry: docker.io
        imagePullPolicy: Always

      containerPorts:
        - name: http
          containerPort: 8000
          protocol: TCP

      servicePorts:
        - name: http
          port: 8000
          targetPort: 8000
          protocol: TCP

      resources:
        limits:
          cpu: "500m"
          memory: "1Gi"
        requests:
          cpu: "100m"
          memory: "256Mi"
```

**Deploy:**

```bash
kubectl apply -f prebuilt-tool.yaml
```

---

## MCP Gateway Registration

After deploying an MCP tool, register it with the MCP Gateway to make it discoverable by agents.

### Step 1: Create HTTPRoute

**Create `weather-tool-route.yaml`:**

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: weather-tool-route
  namespace: team1  # Same namespace as your tool
  labels:
    mcp-server: "true"  # Optional label for organization
spec:
  parentRefs:
    - name: mcp-gateway
      namespace: gateway-system

  hostnames:
    # Internal routing hostname (doesn't need to be real DNS)
    - "weather-tool.mcp.test.com"

  rules:
    - matches:
        - path:
            type: PathPrefix
            value: /
      backendRefs:
        - name: weather-tool  # Must match your tool's Service name
          port: 8000  # Must match your tool's Service port
```

**Apply:**

```bash
kubectl apply -f weather-tool-route.yaml
```

**Verify:**

```bash
kubectl get httproute weather-tool-route -n team1
```

### Step 2: Create MCPServer CR

**Create `weather-tool-mcpserver.yaml`:**

```yaml
apiVersion: mcp.kagenti.com/v1alpha1
kind: MCPServer
metadata:
  name: weather-tool-server
  namespace: team1  # Same namespace as HTTPRoute
spec:
  # Prefix to avoid tool name conflicts across multiple servers
  toolPrefix: "weather_"

  # Reference to the HTTPRoute
  targetRef:
    group: gateway.networking.k8s.io
    kind: HTTPRoute
    name: weather-tool-route
    namespace: team1

  # Optional: Custom MCP endpoint path (default: /mcp)
  path: "/mcp"

  # Optional: Authentication credentials
  # credentialRef:
  #   name: weather-tool-credentials
  #   key: token
```

**Apply:**

```bash
kubectl apply -f weather-tool-mcpserver.yaml
```

**Verify registration:**

```bash
# Check MCPServer CR
kubectl get mcpserver weather-tool-server -n team1

# Check MCP Gateway controller logs
kubectl logs -n mcp-system deployment/mcp-controller -f

# Check MCP Broker logs to see tool registration
kubectl logs -n mcp-system deployment/mcp-broker-router -f
```

### Step 3: Configure Agent to Use Gateway

**Option 1: Set MCP_URL environment variable on existing agent:**

```bash
kubectl set env deployment/my-agent \
  -n team1 \
  MCP_URL="http://mcp-gateway-istio.gateway-system.svc.cluster.local:8080/mcp"
```

**Option 2: Include in Component spec when deploying:**

```yaml
deployer:
  env:
    - name: MCP_URL
      value: http://mcp-gateway-istio.gateway-system.svc.cluster.local:8080/mcp
```

### Step 4: Test Tool Access

**Use MCP Inspector to verify tool is registered:**

1. Access MCP Inspector at `http://mcp-inspector.localtest.me:8080`
2. Set Gateway URL: `http://mcp-gateway-istio.gateway-system.svc.cluster.local:8080/mcp`
3. Click "Connect"
4. You should see `weather_<tool-name>` in the tool list

**Or test from agent:**

```bash
# Port forward to agent
kubectl port-forward -n team1 deployment/my-agent 8000:8000

# Test agent endpoint that uses the tool
curl http://localhost:8000/chat -X POST -H "Content-Type: application/json" \
  -d '{"message": "What is the weather in San Francisco?"}'
```

### Authentication (Optional)

If your MCP tool requires authentication:

**1. Create access token secret:**

```bash
kubectl create secret generic weather-tool-credentials \
  --from-literal=token="Bearer <your-token>" \
  -n team1
```

**2. Reference in MCPServer CR:**

```yaml
spec:
  credentialRef:
    name: weather-tool-credentials
    key: token
```

---

## Common Troubleshooting

### Build Issues

**Check PipelineRun status:**

```bash
kubectl get pipelinerun -n <namespace>
kubectl describe pipelinerun <run-name> -n <namespace>
```

**View build logs:**

```bash
# List all pods for the pipeline run
kubectl get pods -n <namespace> -l tekton.dev/pipelineRun=<run-name>

# View logs for specific step
kubectl logs -n <namespace> <pod-name> -c step-<step-name>

# Or view all logs
kubectl logs -n <namespace> -l tekton.dev/pipelineRun=<run-name> --all-containers -f
```

**Common build errors:**

- **GitHub clone fails**: Check `github-token-secret` exists and has correct credentials
- **Image push fails**: Verify registry is accessible and credentials are correct
- **Dockerfile not found**: Check `subfolder-path` points to correct directory
- **Out of memory**: Increase resources in kaniko build step ConfigMap

### Deployment Issues

**Component stuck in pending:**

```bash
kubectl get component <name> -n <namespace> -o yaml
kubectl describe component <name> -n <namespace>
```

**Check if deployment was created:**

```bash
kubectl get deployment <name> -n <namespace>
kubectl describe deployment <name> -n <namespace>
```

**Pod not starting:**

```bash
kubectl get pods -n <namespace> -l app=<name>
kubectl describe pod <pod-name> -n <namespace>
kubectl logs -n <namespace> <pod-name>
```

**Common deployment errors:**

- **ImagePullBackOff**: Image not found or pull secret missing
- **CrashLoopBackOff**: Container failing to start, check logs
- **Secret not found**: Create required secrets (API keys, registry credentials)
- **Insufficient resources**: Adjust resource limits or add more cluster capacity

### MCP Gateway Registration Issues

**Tool not appearing in gateway:**

```bash
# Check HTTPRoute exists
kubectl get httproute -n <namespace>

# Check MCPServer CR
kubectl get mcpserver -n <namespace>
kubectl describe mcpserver <name> -n <namespace>

# Check gateway controller logs
kubectl logs -n mcp-system deployment/mcp-controller -f

# Check broker logs
kubectl logs -n mcp-system deployment/mcp-broker-router -f
```

**Agent can't connect to gateway:**

```bash
# Verify MCP_URL is set
kubectl get deployment <agent-name> -n <namespace> -o yaml | grep MCP_URL

# Test gateway connectivity from agent pod
kubectl exec -n <namespace> <agent-pod> -- curl -v http://mcp-gateway-istio.gateway-system.svc.cluster.local:8080/mcp

# Check Envoy proxy logs
kubectl logs -n gateway-system deployment/mcp-gateway-istio -f
```

**Tool prefix conflicts:**

- Ensure each MCPServer has a unique `toolPrefix`
- Tools from the same server will all have the same prefix
- Example: `weather_get_forecast`, `weather_get_alerts`

### Namespace Not Showing in UI

```bash
# Label namespace for Kagenti
kubectl label namespace <namespace> kagenti-enabled=true

# Verify label
kubectl get namespace <namespace> --show-labels
```

### View Component Status

```bash
# Get Component with full status
kubectl get component <name> -n <namespace> -o yaml

# Watch Component status changes
kubectl get component -n <namespace> -w

# Check operator logs for errors
kubectl logs -n kagenti-system deployment/kagenti-platform-operator -f
```

### Delete and Redeploy

```bash
# Delete Component (will delete deployment, service, etc.)
kubectl delete component <name> -n <namespace>

# Delete PipelineRun if build is stuck
kubectl delete pipelinerun <run-name> -n <namespace>

# Clean up and redeploy
kubectl apply -f <component-yaml>
```

---

## Quick Reference

### Component CR Structure

```yaml
apiVersion: kagenti.operator.dev/v1alpha1
kind: Component
metadata:
  name: <name>
  namespace: <namespace>
  labels:
    kagenti.io/type: agent|tool
    kagenti.io/protocol: a2a|streamable_http|sse
    kagenti.io/framework: <framework>
spec:
  description: "<description>"
  suspend: false|true
  agent: {}  # For agents with build config
  tool:      # For tools with build config
    toolType: MCP
  deployer:
    name: <name>
    namespace: <namespace>
    deployAfterBuild: true|false
    env: []
    kubernetes:
      imageSpec: {}
      containerPorts: []
      servicePorts: []
      resources: {}
```

### Key Namespaces

| Namespace | Purpose |
|-----------|---------|
| `kagenti-system` | Kagenti platform components, OTEL collector, Phoenix |
| `mcp-system` | MCP Gateway controller, broker, router |
| `gateway-system` | MCP Gateway Envoy proxy |
| `keycloak` | Keycloak authentication |
| `istio-system` | Istio service mesh, Kiali, Prometheus |
| `team1`, `team2`, etc. | User namespaces for agents/tools |

### Important Environment Variables

| Variable | Default | Purpose |
|----------|---------|---------|
| `PORT` | `8000` | Container port |
| `HOST` | `0.0.0.0` | Bind address |
| `OTEL_EXPORTER_OTLP_ENDPOINT` | `http://otel-collector.kagenti-system.svc.cluster.local:8335` | Telemetry endpoint |
| `KEYCLOAK_URL` | `http://keycloak.keycloak.svc.cluster.local:8080` | Auth server |
| `MCP_URL` | N/A | MCP Gateway endpoint for agents |
| `UV_CACHE_DIR` | `/app/.cache/uv` | Python package cache |

### Registry Options

| Registry Type | Image Registry Format | Example |
|---------------|----------------------|---------|
| Local (in-cluster) | `registry.cr-system.svc.cluster.local:5000` | `registry.cr-system.svc.cluster.local:5000/my-agent:v1` |
| Docker Hub | `docker.io` or empty | `docker.io/myorg/my-agent:latest` |
| Quay.io | `quay.io` | `quay.io/myorg/my-agent:latest` |
| GitHub Container Registry | `ghcr.io` | `ghcr.io/myorg/my-agent:latest` |

### Useful kubectl Commands

```bash
# List all Components
kubectl get component -A

# List all MCPServers
kubectl get mcpserver -A

# List all HTTPRoutes
kubectl get httproute -A

# Watch Component status
kubectl get component -n <namespace> -w

# Get Component YAML
kubectl get component <name> -n <namespace> -o yaml

# Edit Component
kubectl edit component <name> -n <namespace>

# Delete Component (cascading delete)
kubectl delete component <name> -n <namespace>

# Port forward to agent
kubectl port-forward -n <namespace> deployment/<agent-name> 8000:8000

# View logs
kubectl logs -n <namespace> deployment/<name> -f

# Exec into pod
kubectl exec -it -n <namespace> <pod-name> -- /bin/sh
```

---

## Additional Resources

- **UI Pages**:
  - Agent Import: `kagenti/ui/pages/04_Import_New_Agent.py`
  - Tool Import: `kagenti/ui/pages/05_Import_New_Tool.py`

- **Example Components**:
  - Weather Agent: `kagenti/examples/components/weather_agent.yaml`
  - Weather Tool: `kagenti/examples/components/weather_mcp.yaml`

- **MCP Gateway Docs**:
  - Gateway Instructions: `kagenti/docs/gateway.md`
  - Architecture: `mcp-gateway/docs/dev/understanding-mcp-gateway-architecture.md`

- **Platform Operator**:
  - Design Doc: `kagenti-operator/platform-operator/docs/DESIGN.md`
  - Component Controller: `kagenti-operator/platform-operator/internal/controller/component_controller.go`
