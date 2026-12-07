# Private AKS Deployment Guide — Option A (Central Orca Bot)

This guide covers deploying **Option A: Central Orca Bot** (`orcad`) on a **Private Azure Kubernetes Service (AKS)** cluster using either the Helm chart (`deploy/aks/helm/orca-bot/`) or Kustomize overlays (`deploy/aks/kustomize/`).

## Architecture Overview

In Option A, a central headless `orcad` instance runs inside a private AKS cluster as a single-replica `StatefulSet` backed by an Azure Disk (`ReadWriteOnce`) persistent volume.

### Separation of CI/CD (GitHub Actions ARC Runners) from Orca Bot

Option A intentionally separates **CI/CD execution** from the **Central Orca Bot runtime**:

| Concern                   | GitHub Actions ARC Runners                   | Central Orca Bot (`orcad`)                                                                                                 |
| ------------------------- | -------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| **Workload type**         | Ephemeral `Pod` / `RunnerScaleSet` jobs      | Stateful `StatefulSet` (`replicas: 1`)                                                                                     |
| **Namespace & Node Pool** | Dedicated CI/CD namespace & runner node pool | Dedicated `orca-bot` namespace & app node pool                                                                             |
| **Identity & Secrets**    | Scoped to build/test/ACR push                | Azure Workload Identity scoped to Key Vault runtime secrets (`LLM_API_KEY`, `GITHUB_APP_PRIVATE_KEY`)                      |
| **Storage**               | Ephemeral scratch workspace                  | Persistent Azure Disk RWO PVC (`ORCA_USER_DATA=/var/lib/orca`)                                                             |
| **Network Exposure**      | Egress to GitHub Actions & ACR               | Default-deny `NetworkPolicy`; ingress only from internal gateway; egress only to CoreDNS, Private LLM endpoint, and GitHub |
| **Lifecycle**             | Created/destroyed per workflow run           | Long-lived daemon managed by Kubernetes probes                                                                             |

By keeping ARC Runners separate from `orcad`:

- CI/CD build jobs (container builds, untrusted PR checks, test runners) cannot read `orcad`'s persistent state, pairing identity, or Key Vault secrets.
- `orcad` does not need Docker-in-Docker, privileged containers, or cluster-wide Kubernetes API access (`automountServiceAccountToken: false`).

## Security & Runtime Hardening

The manifests enforce the following defaults:

- **Headless runtime**: `ORCA_SERVE_RUNTIME=orcad` without `--supervise` (Kubernetes `livenessProbe` and `readinessProbe` handle container health and restarts).
- **Network & pairing lock-down**: `--refuse-public` and `--no-pairing` are enabled by default; `Service` is `ClusterIP` only.
- **Stable instance identity**: `ORCA_INSTANCE_ID` is injected from `metadata.name` (`orca-bot-0`), keeping the identity unique per replica and stable across pod restarts.
- **Pod & container security**: `runAsNonRoot: true`, `allowPrivilegeEscalation: false`, `capabilities.drop: ["ALL"]`, `seccompProfile.type: RuntimeDefault`, and `automountServiceAccountToken: false`.
- **Optional internal Ingress**: Disabled by default (`ingress.enabled: false`). When enabled, configure an internal-only ingress controller (e.g., private Application Gateway or internal `ingress-nginx` + `oauth2-proxy`) with Entra ID / OIDC authentication.
- **Default-deny NetworkPolicy**: Blocks all ingress and egress by default, allowing only:
  - Ingress from the internal gateway namespace on port `6768`.
  - Egress to `kube-system` CoreDNS (`UDP/TCP 53`).
  - Egress to configured private LLM endpoint CIDRs (`TCP 443`).
  - Egress to GitHub API / Git HTTPS CIDRs (`TCP 443`).
- **Secrets management**: Uses the Azure Key Vault CSI Driver (`SecretProviderClass`) with Azure Workload Identity (`usePodIdentity: "false"`).
- **Optional Chromium `/dev/shm`**: Mounts an in-memory `emptyDir` (`medium: Memory`) at `/dev/shm` when headless browser sidecars are used.

## Prerequisites

1. **Private AKS cluster** with:
   - Azure CNI + NetworkPolicy (Calico or Cilium) enabled.
   - OIDC Issuer and **Azure Workload Identity** enabled.
   - **Azure Key Vault Provider for Secrets Store CSI Driver** add-on enabled.
   - **Azure Disk CSI Driver** (`managed-csi` / `managed-csi-premium`).
2. **Private Azure Container Registry (ACR)** attached to AKS (`az aks update --attach-acr ...`) containing your `orcad` image.
3. **Azure Key Vault** with secrets (example names):
   - `orca-llm-api-key`
   - `orca-github-app-private-key`
4. **User-Assigned Managed Identity** with:
   - `Key Vault Secrets User` role on the Key Vault.
   - Federated identity credential bound to `system:serviceaccount:<namespace>:<service-account-name>`.

## Option 1: Deploy with Helm

1. Create a local `values-prod.yaml` (do **not** commit real tenant IDs, client IDs, or internal URLs to public repositories):

```yaml
image:
  repository: myprivateacr.azurecr.io/orca/orcad
  tag: '0.1.0'

serviceAccount:
  annotations:
    azure.workload.identity/client-id: '<MANAGED_IDENTITY_CLIENT_ID>'

secretProviderClass:
  clientId: '<MANAGED_IDENTITY_CLIENT_ID>'
  tenantId: '<AZURE_TENANT_ID>'
  keyvaultName: '<KEY_VAULT_NAME>'

networkPolicy:
  privateLlmCidrs:
    - '<PRIVATE_LLM_ENDPOINT_CIDR>'
```

2. Lint, render, and install:

```bash
helm lint deploy/aks/helm/orca-bot -f values-prod.yaml
helm template orca-bot deploy/aks/helm/orca-bot -n orca-bot -f values-prod.yaml

helm upgrade --install orca-bot deploy/aks/helm/orca-bot \
  --namespace orca-bot \
  --create-namespace \
  -f values-prod.yaml
```

## Option 2: Deploy with Kustomize

A base package (`deploy/aks/kustomize/base/`) and a dev overlay (`deploy/aks/kustomize/overlays/dev/`) are provided.

1. Update the placeholder image, Key Vault name, client ID, tenant ID, and `NetworkPolicy` CIDRs in a private overlay or local patch.
2. Preview and apply:

```bash
kubectl kustomize deploy/aks/kustomize/overlays/dev
kubectl apply -k deploy/aks/kustomize/overlays/dev
```

## Verification

```bash
# Check StatefulSet and Pod readiness
kubectl -n orca-bot get statefulset,pods,pvc,svc,networkpolicy,secretproviderclass

# Verify orcad startup flags and runtime logs
kubectl -n orca-bot logs statefulset/orca-bot

# Verify ClusterIP-only exposure (no external IP)
kubectl -n orca-bot get svc orca-bot
```
