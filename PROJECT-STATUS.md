# ChatApp DevOps Project — Current Status

**Last updated:** 2027-01-01  
**Overall status:** Active / in progress — not complete  
**Evidence standard:** “Verified” means the user supplied successful command output or confirmed the functional test. Recheck live infrastructure before operational changes.

## Objective

Demonstrate practical DevOps engineering around an existing React/Vite + Express/Socket.IO + MongoDB application. The portfolio scope includes Docker, Jenkins, SonarQube, Trivy, Docker Hub, Kubernetes on AWS EC2, F5 NGINX Ingress, Argo CD GitOps, and planned Terraform/monitoring. The project prioritizes low additional cost and does not claim production-grade high availability.

## Current status at a glance

| Area | Current recorded state |
|---|---|
| Application and GitOps repositories | Separate repositories |
| Containerization | Backend and frontend Docker images built and published to Docker Hub |
| Jenkins CI | Pipeline includes checkout, tool verification, SonarQube analysis/Quality Gate, Trivy scan, image build and push |
| SonarQube | Quality Gate returned `OK` in the successful 2026-12-28 pipeline run |
| Trivy | Critical OS vulnerability gate passed; library findings are reported under a non-blocking policy |
| Jenkins → GitOps | Verified: Jenkins updated both image tags, committed and pushed GitOps changes |
| Argo CD | Detected the GitOps revision; Application reported Synced and Healthy |
| Kubernetes rollout | Backend 1/1, frontend 2/2, MongoDB 1/1 available at final check |
| Runtime image verification | Backend and frontend Deployment image references both ended in `8aa4631` |
| Functional test | User confirmed browser access, login, and chat were working |
| Automatic source-push trigger | Not yet verified |
| Rollback demonstration | Pending |
| Monitoring | Prometheus, Grafana, Alertmanager and six custom Prometheus alert rules deployed; Telegram notification test received (2026-12-30) |
| Terraform | Pending |
| MongoDB backup/restore test | Pending |
| Project completion | Not complete; further milestones planned |

## Verified milestone — 2026-12-28: Jenkins to GitOps to Kubernetes

The Jenkins `ChatApp-Pipeline` includes an `Update GitOps Repository` stage after successful Docker Hub image pushes.

Verified pipeline outcome:
- Jenkins result: `Finished: SUCCESS`.
- SonarQube Quality Gate: `OK`.
- Trivy critical OS vulnerability gate: passed. The library scan is configured with a non-blocking exit policy; do not claim all vulnerability findings are build-blocking.
- Images pushed:
  - `abusufiyan70/chatapp-backend:8aa4631`
  - `abusufiyan70/chatapp-frontend:8aa4631`
- GitOps commit created and pushed: `bb6cc7c Update ChatApp images to 8aa4631`.
- Argo CD Application `chatapp`: `Synced`, `Healthy`.
- Kubernetes Deployments: `chatapp-backend 1/1`, `chatapp-frontend 2/2`, `mongo 1/1` available.
- Live image references were queried and confirmed as the `8aa4631` backend and frontend images.
- Final pod check: backend and both frontend replicas were `1/1 Running` with zero restarts. MongoDB was `1/1 Running`, with 12 historical restarts; investigate those separately.
- User confirmed the public application worked, including login and chat.

This is evidence of a working image publication and GitOps deployment path. It is not yet evidence that a GitHub source push automatically starts Jenkins; webhook/trigger behaviour is a separate pending test.

## Current architecture

- AWS region: `ap-south-1`.
- Control plane: `k8s-control-plane`, private IP `172.31.41.228`.
- Worker: `k8s-worker-1`, private IP `172.31.34.18`.
- Kubernetes `v1.37.4`, containerd `2.2.2`, Calico `v3.33.1`.
- Namespace `chatapp`.
- MongoDB Service `mongo:27017`; 5Gi local PV/PVC pinned to the worker.
- Backend Service `chatapp-backend:5001`, one replica.
- Frontend Service `chatapp-frontend:80`, two replicas.
- F5 NGINX Ingress Controller watches only `chatapp`; master/minion Ingress routes frontend, API, and Socket.IO traffic.
- Public demo: `http://mychatapp.mywire.org:30080` (HTTP-only).
- Argo CD `v3.6.7`, Application `chatapp` watches GitOps `main`, path `.`, recursive rendering with an explicit include allow-list.

## Argo CD policy and verification

- Automated sync and `selfHeal: true` are enabled and were verified.
- Pruning remains disabled (`prune: false`, `Prune=false`) and was intentionally not tested.
- Application ownership excludes Secrets, namespace creation, MongoDB PV/PVC/StorageClass, Argo CD platform configuration, and F5 Helm values.
- Harmless Git-managed label `gitops-test=autosync-demo` remains in the backend ConfigMap.
- Custom Lua Ingress health assessment checks expected Ingress class/annotation metadata. It does not independently verify F5 runtime acceptance.

## Known limitations and cautions

- MongoDB uses worker-local storage; worker/disk loss can cause data loss. Retain is not backup.
- MongoDB had 12 historical restarts at the 2026-12-28 final pod check; current Pod was Ready. Root cause is not established.
- Backend has one replica. Socket.IO state is in memory; do not scale without shared state/session design.
- Cloudinary image upload requires separately configured credentials; none are stored in Git.
- Kubernetes Secrets are not encrypted merely because values are base64-encoded.
- Jenkins has Docker socket access and Argo CD has significant cluster permissions. Inspect actual host bindings and AWS Security Group source CIDRs before making exposure claims.
- The public demo is HTTP-only; avoid sensitive credentials.
- Metrics Server provides resource metrics, not full monitoring.

## Remaining roadmap

1. Inspect Jenkins trigger configuration and GitHub webhook delivery; verify automatic build on source push.
2. Perform a harmless source-code change and verify the complete automated path from source push through browser.
3. Demonstrate rollback using a controlled Git revert of a GitOps image commit and verify Argo CD reconciliation.
4. Add lightweight Prometheus/Grafana monitoring and useful resource/workload dashboards, considering EC2 capacity.
5. Implement Terraform with careful review of existing AWS resource state, import/replacement risk, and cost.
6. Investigate MongoDB historical restarts and implement/test backup and restore.
7. Complete security/reliability checks: secrets, RBAC, probes, resource requests/limits, image references, AWS Security Groups, and recovery procedures.
8. Prepare portfolio evidence, architecture explanation, resume bullets, demo script, and interview questions.

The project is intentionally ongoing. Do not label it completed until the remaining work is implemented and verified.

## Monitoring and Telegram alerting — verified 2026-12-30

The cluster monitoring stack was deployed with the `prometheus-community/kube-prometheus-stack` Helm chart (chart version `96.13.1`) in namespace `monitoring`.

- Prometheus and Grafana are deployed; Grafana's resource limit was increased to 768Mi after the initial pod exceeded its earlier memory limit. The Grafana pod subsequently became Ready.
- Prometheus scrapes Kubernetes/node metrics, including kube-state-metrics and node-exporter on both cluster nodes. Metrics Server remains installed separately for Kubernetes resource metrics/HPA.
- Grafana's provisioned Kubernetes and Node Exporter dashboards are available. Prometheus queries for `up`, `kube_node_info`, available node memory, and node CPU utilization were tested.
- Six custom alert rules were accepted by Prometheus: ChatApp deployment replica mismatch, ChatApp container restart, ChatApp CrashLoopBackOff, node high CPU, node high memory, and low root-filesystem space.
- Alertmanager Telegram delivery was configured using Kubernetes Secret `telegram-bot-token`; the token value is not stored in Git or this document. The Alertmanager route suppresses the `Watchdog` alert through a defined `null` receiver and sends other routed alerts to Telegram.
- Alertmanager was verified with `READY=1`, `RECONCILED=True`, and `AVAILABLE=True`. A temporary `TelegramNotificationTest` alert fired and its Telegram notification was received.

**Storage and operational limits:** Prometheus uses `emptyDir` storage with 2-day retention and a 2GB retention-size cap; data is ephemeral across pod replacement/recreation. Grafana persistence is disabled. Alertmanager is configured with one replica. This is a learning/portfolio monitoring setup, not durable or highly available monitoring. No notification token or private chat details belong in Git.
