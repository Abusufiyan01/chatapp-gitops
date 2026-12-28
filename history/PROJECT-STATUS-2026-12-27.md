# ChatApp DevOps Project — Current Status

**Last updated:** 2026-12-28  
**Meaning of status:** “Verified” refers to evidence from the latest recorded checks in this project. Recheck live infrastructure before operational changes.

## Objective

Demonstrate a practical DevOps workflow around an existing React/Vite + Express/Socket.IO + MongoDB application. Scope: Docker, Jenkins, SonarQube, Trivy, Kubernetes on AWS EC2, F5 NGINX Ingress, Argo CD GitOps, Terraform, and monitoring. The project prioritizes low additional cost and is not intended to claim production-grade HA.

## Current status at a glance

| Area | Current recorded state |
|---|---|
| Application repositories | Separate application and GitOps repositories |
| Docker images | Built and published to Docker Hub |
| Jenkins CI | Existing `ChatApp-Pipeline`; source checkout, SonarQube, Quality Gate, Trivy, build/push stages previously verified |
| SonarQube | Quality Gate passed in previously recorded Build #43 |
| Trivy | Critical OS vulnerability gate configured; other findings are reported according to pipeline policy |
| AWS / Kubernetes | Two-node kubeadm cluster; both nodes last reported Ready on 2026-12-26 |
| MongoDB | Deployed with authentication and 5Gi worker-local PV/PVC |
| Backend / frontend | Deployed; backend one replica, frontend two replicas |
| Public ChatApp | F5 NGINX Ingress through NodePort 30080 and Dynu hostname; HTTP-only |
| Argo CD | v3.6.7; dedicated NodePort 30444 and `/argocd/` base path |
| GitOps reconciliation | Application `chatapp` Synced/Healthy in last recorded checks; Auto-Sync and Self-Heal verified |
| Pruning | Disabled and not tested, intentionally |
| Terraform | Pending |
| Prometheus / Grafana | Pending; Metrics Server is installed but is not a replacement |
| Jenkins → GitOps automation | Next major implementation phase |

## Current architecture

- AWS region: `ap-south-1`.
- Control plane: `k8s-control-plane`, private IP `172.31.41.228`.
- Worker: `k8s-worker-1`, private IP `172.31.34.18`.
- Kubernetes v1.37.4, containerd 2.2.2, Calico v3.33.1.
- Namespace `chatapp`.
- MongoDB Service `mongo:27017`; 5Gi local PV/PVC pinned to the worker.
- Backend Service `chatapp-backend:5001`, one replica.
- Frontend Service `chatapp-frontend:80`, two replicas.
- F5 NGINX Ingress Controller watches only `chatapp`. The ChatApp master/minion Ingress pair routes frontend, API and Socket.IO traffic.
- Public demo: `http://mychatapp.mywire.org:30080` (HTTP-only).
- Argo CD is not exposed through the ChatApp Ingress. It uses NodePort 30444 and the `/argocd/` base path. Do not assume a trusted TLS certificate or a currently valid worker public IP.

## CI and image references

The existing Jenkins pipeline has previously completed source checkout, SonarQube analysis/Quality Gate, image build, Trivy scanning, and Docker Hub publishing. Build #43's SonarQube Quality Gate passed. The project does not have evidence of an enforced 80% coverage result; do not claim that it does.

Last documented image tags (recheck manifests before use):
- `abusufiyan70/chatapp-backend:070dfff`
- `abusufiyan70/chatapp-frontend:cf77b5f`

The tags differ. The intended Jenkins integration should publish images tagged from the source commit (prefer a 12-character SHA), then update both corresponding GitOps Deployment image references. Do not overwrite an existing commit tag.

## Argo CD verification

Application `chatapp` watches `main` in this repository and uses recursive directory rendering with an explicit resource include allow-list. It does not own Secrets, namespace creation, MongoDB PV/PVC/StorageClass, Argo CD platform configuration, or F5 Helm values.

- Auto-Sync passed: a Git-managed ConfigMap label change was committed and applied automatically.
- Self-Heal passed: a live change to the existing Git-managed label was detected and reverted to the Git value. Controller logs recorded `Synced -> OutOfSync`, automated sync/application, and `OutOfSync -> Synced`.
- The harmless label `gitops-test=autosync-demo` remains in Git and live state.
- Prune remains disabled and was not tested.

The live Argo CD ConfigMap also contains a custom Lua health assessment for ChatApp F5 Ingress resources. It is currently a manual live-cluster change and must be made declarative in a separate platform/configuration ownership scope; do not add the full `argocd-cm` to the ChatApp Application.

## Known limitations and cautions

- MongoDB uses node-local storage; worker/disk loss can cause data loss. PV reclaim policy Retain is not a backup.
- Backend has one replica. Socket.IO state is in memory; do not scale without a shared adapter/session design.
- Cloudinary image upload requires separately configured credentials; none are stored in Git.
- Kubernetes Secrets are not encrypted merely because their values are base64-encoded.
- Jenkins has Docker socket access and Argo CD has significant cluster permissions. Inspect actual host bindings and AWS Security Group source CIDRs before making exposure claims.
- SSH tunnelling is a security option to evaluate for administrative UIs, not a verified current setup.
- Metrics Server provides resource metrics, not full Prometheus/Grafana monitoring.

## Remaining roadmap

1. Store the Argo CD Lua health customization declaratively, separately from the ChatApp Application.
2. Ignore and document the local F5 Helm chart archive on the control-plane.
3. Integrate Jenkins → GitOps image promotion → Argo CD auto-deployment, without Kubernetes credentials or `kubectl` in Jenkins.
4. Run and verify an end-to-end deployment; demonstrate rollback with `git revert`.
5. Add Prometheus/Grafana monitoring.
6. Implement Terraform for reproducible infrastructure.
7. Complete final security, reliability, backup/restore, and interview-demo verification.

Historical decisions and superseded plans are in [DECISION-LOG.md](DECISION-LOG.md). User workflow rules and detailed current handoff are in [CLAUDE-PROJECT-HANDOFF.md](CLAUDE-PROJECT-HANDOFF.md).
