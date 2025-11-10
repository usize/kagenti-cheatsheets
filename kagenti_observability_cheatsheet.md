# Kagenti Observability Cheatsheet

Quick reference guide for accessing observability tools in Kagenti deployments.

## Observability Stack

| Tool | Purpose | Default URL | Port |
|------|---------|-------------|------|
| **Phoenix** | OpenTelemetry traces & performance monitoring | `http://phoenix.localtest.me:8080` | 6006 |
| **Kiali** | Istio service mesh visualization & network traffic | `http://kiali.localtest.me:8080` | 20001 |
| **Prometheus** | Metrics collection & monitoring | N/A (backend) | 9090 |
| **OTEL Collector** | Telemetry aggregation | `http://otel-collector.kagenti-system.svc.cluster.local:8335` | 8335 |

## Accessing Observability on Remote Clusters

### Option 1: Port Forwarding (Quickest for Debugging)

```bash
# Phoenix (Traces)
kubectl port-forward -n kagenti-system svc/phoenix 6006:6006

# Kiali (Service Mesh)
kubectl port-forward -n istio-system svc/kiali 20001:20001

# Prometheus (Metrics)
kubectl port-forward -n istio-system svc/prometheus 9090:9090
```

**Access dashboards at:**
- Phoenix: http://localhost:6006
- Kiali: http://localhost:20001
- Prometheus: http://localhost:9090

**Configure Kagenti UI to use these URLs:**
```bash
export TRACES_DASHBOARD_URL="http://localhost:6006"
export NETWORK_TRAFFIC_DASHBOARD_URL="http://localhost:20001"

# Then restart the UI
cd kagenti/ui
uv run streamlit run Home.py
```

### Option 2: Configure Ingress/LoadBalancer (Production)

**1. Update HTTPRoute hostnames for your domain:**

Edit Phoenix HTTPRoute:
```bash
kubectl edit httproute phoenix -n kagenti-system
```

Change:
```yaml
spec:
  hostnames:
    - "phoenix.your-domain.com"  # Update this
```

Edit Kiali HTTPRoute:
```bash
kubectl edit httproute kiali -n istio-system
```

Change:
```yaml
spec:
  hostnames:
    - "kiali.your-domain.com"  # Update this
```

**2. Configure DNS to point to your cluster's ingress gateway**

**3. Set environment variables for Kagenti UI:**
```bash
export TRACES_DASHBOARD_URL="https://phoenix.your-domain.com"
export NETWORK_TRAFFIC_DASHBOARD_URL="https://kiali.your-domain.com"

# Restart UI with new config
```

### Option 3: kubectl proxy (Alternative)

```bash
# Start proxy
kubectl proxy --port=8001

# Access via proxy URLs:
# Phoenix: http://localhost:8001/api/v1/namespaces/kagenti-system/services/phoenix:6006/proxy/
# Kiali: http://localhost:8001/api/v1/namespaces/istio-system/services/kiali:20001/proxy/
```

## Environment Variables for Kagenti UI

The Observability page (`kagenti/ui/pages/03_Observability.py`) reads these environment variables:

| Variable | Purpose | Default |
|----------|---------|---------|
| `TRACES_DASHBOARD_URL` | Phoenix dashboard URL | `http://phoenix.localtest.me:8080` |
| `NETWORK_TRAFFIC_DASHBOARD_URL` | Kiali dashboard URL | `http://kiali.localtest.me:8080` |
| `MCP_INSPECTOR_URL` | MCP Inspector URL | `http://mcp-inspector.localtest.me:8080` |
| `MCP_PROXY_FULL_ADDRESS` | MCP Proxy address | `http://mcp-proxy.localtest.me:8080` |

## How Agents Send Telemetry

All agents/tools automatically get this environment variable (see `kagenti/ui/lib/constants.py`):

```yaml
env:
  - name: OTEL_EXPORTER_OTLP_ENDPOINT
    value: "http://otel-collector.kagenti-system.svc.cluster.local:8335"
```

**Telemetry Flow:**
```
Agent/Tool → OTEL Collector → Phoenix (storage + visualization)
                          ↓
                      Prometheus (metrics)
```

## Quick Troubleshooting

### Check if observability services are running:
```bash
# Phoenix
kubectl get statefulset phoenix -n kagenti-system
kubectl logs -n kagenti-system statefulset/phoenix

# Kiali
kubectl get deployment kiali -n istio-system
kubectl logs -n istio-system deployment/kiali

# OTEL Collector
kubectl get deployment otel-collector -n kagenti-system
kubectl logs -n kagenti-system deployment/otel-collector
```

### Verify HTTPRoutes are configured:
```bash
kubectl get httproute phoenix -n kagenti-system -o yaml
kubectl get httproute kiali -n istio-system -o yaml
```

### Check if traces are being received:
```bash
# View OTEL Collector logs for incoming traces
kubectl logs -n kagenti-system deployment/otel-collector --tail=100 -f
```

### Access Phoenix database directly:
```bash
# Port forward to PostgreSQL
kubectl port-forward -n kagenti-system svc/postgres 5432:5432

# Connect with:
# Host: localhost
# Port: 5432
# Database: postgres
# User: postgres
# Password: postgres123
```

## Configuration Files

| Component | File Path |
|-----------|-----------|
| Phoenix Deployment | `kagenti/installer/app/resources/phoenix.yaml` |
| Kiali HTTPRoute | `kagenti/installer/app/resources/kiali-route.yaml` |
| OTEL Collector | `kagenti/installer/app/resources/otel-collector.yaml` |
| Observability UI | `kagenti/ui/pages/03_Observability.py` |
| URL Constants | `kagenti/ui/lib/constants.py` |
| Installer | `kagenti/installer/app/components/addons.py` |

## Recommended Setup by Environment

| Environment | Recommended Option | Notes |
|-------------|-------------------|-------|
| Local Development | Default (`localtest.me`) | Works out of the box with local DNS |
| Remote Dev/Staging | Option 1 (Port Forward) | Quick setup, no DNS needed |
| Production | Option 2 (Ingress) | Persistent access, proper DNS, TLS support |

## Next Steps

1. Choose your access method based on deployment type
2. Configure environment variables for the Kagenti UI
3. Access the Observability page in the UI to verify dashboard links work
4. Deploy agents and verify traces appear in Phoenix
5. Use Kiali to visualize service mesh traffic between agents/tools
