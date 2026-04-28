# CloudWatch Logging Architecture

All logs are collected by Fluent Bit and routed to CloudWatch Logs based on namespace and pod patterns.

## Log Group Structure

Each pool has a log group for pool manager logs ie [/workspaces/workspace-cluster/pools/cmdx1snwz0001l204jdb1ah1n](https://us-east-1.console.aws.amazon.com/cloudwatch/home?region=us-east-1#logsV2:log-groups/log-group/$252Fworkspaces$252Fworkspace-cluster$252Fpools$252Fcmdx1snwz0001l204jdb1ah1n)

Each pool has a log group for pods logs ie [/workspaces/workspace-cluster/pools/cmdx1snwz0001l204jdb1ah1n/workspaces](https://us-east-1.console.aws.amazon.com/cloudwatch/home?region=us-east-1#logsV2:log-groups/log-group/$252Fworkspaces$252Fworkspace-cluster$252Fpools$252Fcmdx1snwz0001l204jdb1ah1n$252Fworkspaces)

The system node has a specific log group in [/workspaces/workspace-cluster/system](https://us-east-1.console.aws.amazon.com/cloudwatch/home?region=us-east-1#logsV2:log-groups/log-group/$252Fworkspaces$252Fworkspace-cluster$252Fsystem)

The system events have a specific log group in [/workspaces/workspace-cluster/system/events](https://us-east-1.console.aws.amazon.com/cloudwatch/home?region=us-east-1#logsV2:log-groups/log-group/$252Fworkspaces$252Fworkspace-cluster$252Fsystem$252Fevents)

```
/workspaces/{cluster-name}/
├── pools/
│   └── {pool-id}/
│       ├── pool-manager          # Pool scaling controller logs
│       ├── cleanup               # Workspace cleanup job logs
│       └── workspaces/
│           └── {workspace-id}/
│               ├── code-server        # Main workspace container
│               ├── port-detector      # Port detection sidecar
│               ├── build-base-image   # Init: base image builder
│               ├── build-wrapper-image # Init: wrapper image builder
│               ├── init-workspace     # Init: workspace setup
│               └── docker-auth        # Init: registry auth
├── system/
│   ├── workspace-system/workspace-controller  # Workspace API
│   ├── karpenter/controller                   # EC2 autoscaler
│   ├── kube-system/*                          # Core K8s components
│   ├── cert-manager/*                         # TLS certificates
│   ├── external-dns/*                         # DNS management
│   └── logging/*                              # Fluent Bit itself
└── other/
    └── {namespace}/{container}                # Catch-all
```

## Pool Logs

### `/workspaces/workspace-cluster/pools/{POOL_ID}`

Pool infrastructure and management logs.

| Stream | Description |
|--------|-------------|
| `pool-manager` | Pool controller - handles workspace scaling, health checks, and lifecycle management |
| `cleanup` | Cleanup CronJob - removes stale workspaces and resources |

### `/workspaces/workspace-cluster/pools/{POOL_ID}/workspaces`

Individual workspace container logs.

| Stream | Description |
|--------|-------------|
| `{workspace-id}/code-server` | Main IDE container - VS Code server, terminal, extensions |
| `{workspace-id}/port-detector` | Sidecar that detects and exposes running services |
| `{workspace-id}/build-base-image` | Init container - builds base Docker image from Dockerfile |
| `{workspace-id}/build-wrapper-image` | Init container - builds wrapper image with code-server |
| `{workspace-id}/init-workspace` | Init container - clones repo, sets up environment |
| `{workspace-id}/docker-auth` | Init container - authenticates with container registries |

## System Logs

### `/workspaces/workspace-cluster/system`

Kubernetes cluster infrastructure logs.

| Stream | Description |
|--------|-------------|
| `workspace-system/workspace-controller` | Workspace API - handles create/delete requests, UI backend |
| `karpenter/controller` | Karpenter - EC2 node autoscaling based on pending pods |
| `kube-system/eks-node-monitoring-agent` | EKS node health monitoring |
| `kube-system/cluster-autoscaler` | Cluster autoscaler (if enabled) |
| `cert-manager/cert-manager` | TLS certificate issuance and renewal |
| `external-dns/external-dns` | Route53 DNS record management |

## Configuration

Fluent Bit is deployed as a DaemonSet on all nodes (system and workspace) with:

- **Image**: `fluent/fluent-bit:4.0`
- **Log retention**: 30 days
- **Region**: `us-east-1`

### Key Files

| File | Purpose |
|------|---------|
| `kubernetes/logging/fluent-bit-configmap.yaml` | Lua routing logic and Fluent Bit config |
| `kubernetes/logging/fluent-bit-daemonset.yaml` | DaemonSet with node tolerations |
| `kubernetes/logging/fluent-bit-serviceaccount.yaml` | IRSA role for CloudWatch access |
| `terraform/cloudwatch-logging.tf` | IAM roles and policies |

## Troubleshooting

### Logs not appearing for a workspace

1. Check if Fluent Bit is running on the same node:
   ```bash
   kubectl get pod -n <workspace-namespace> -o wide
   kubectl get pods -n logging -o wide | grep <node-name>
   ```

2. Check Fluent Bit logs for errors:
   ```bash
   kubectl logs -n logging -l app=fluent-bit --tail=50 | grep -i error
   ```

3. Verify the pod has the `pool` label:
   ```bash
   kubectl get pod -n <workspace-namespace> -o jsonpath='{.items[0].metadata.labels}'
   ```

### Check log routing

```bash
# See what streams are being created
kubectl logs -n logging -l app=fluent-bit --tail=100 | grep -i "creating log stream"
```