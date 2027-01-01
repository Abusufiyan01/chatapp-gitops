# ChatApp DevOps Project — Current Handoff

**Last updated and verified:** 2026-12-28  
**Project status:** Active / in progress — not complete  
**GitOps repository:** `Abusufiyan01/chatapp-gitops`  
**Application repository:** `Abusufiyan01/full-stack_chatApp`

## Instructions for the next assistant

- Continue from this handoff; do not ask the user to repeat known project context.
- The user is learning hands-on. Give one small step at a time, explain each command the first time introduced, identify where it runs, and wait for the user's output.
- Do not make GitHub, repository, documentation, AWS, Jenkins, or Kubernetes changes unless the user explicitly asks. When asked, verify the result.
- Do not provide complete ready-to-copy Jenkinsfiles/YAML by default. Help the user write and understand the relevant parts.
- Never request or expose secret values, tokens, kubeconfig data, private keys, certificates, or live join credentials.
- Distinguish verified state from assumptions. Check live state before operational changes.
- Keep the project explainable and appropriate for a fresher portfolio. Do not claim production-grade HA or project completion.
- Do not include any excluded or out-of-scope work in project summaries, documentation, or interview descriptions.

## Project goal and scope

Build a portfolio-quality, low-additional-cost DevOps delivery platform around an existing React/Vite + Express/Socket.IO + MongoDB ChatApp. The focus is DevOps engineering, not developing the application itself.

Current scope includes Docker, Jenkins CI, SonarQube, Trivy, Docker Hub, Kubernetes on AWS EC2, F5 NGINX Ingress, Argo CD GitOps, and operational validation. Terraform, full monitoring, rollback demonstration, further reliability/security work, and final documentation/interview preparation remain in progress.

Repositories:
- Application and Jenkins pipeline: https://github.com/Abusufiyan01/full-stack_chatApp
- Kubernetes manifests and GitOps: https://github.com/Abusufiyan01/chatapp-gitops

## Current architecture

- AWS region: `ap-south-1`.
- kubeadm cluster on two EC2 instances: control plane `k8s-control-plane` (private IP `172.31.41.228`) and worker `k8s-worker-1` (private IP `172.31.34.18`).
- Kubernetes `v1.37.4`, containerd `2.2.2`, Calico `v3.33.1`; both nodes were last reported Ready in prior checks. Recheck live node state before changes.
- Namespace: `chatapp`.
- MongoDB: Service `mongo:27017`; authenticated; 5Gi local PV/PVC on `k8s-worker-1`. Local storage is not HA and is not a backup.
- Backend: `chatapp-backend:5001`, one replica. Readiness checks database connectivity. Socket.IO state is in memory; do not scale without a shared adapter/session design.
- Frontend: `chatapp-frontend:80`, two replicas.
- F5 NGINX Ingress Controller: Helm release `nginx-ingress`, namespace `nginx-ingress`, chart `2.9.2`, controller `5.8.2`, watches only `chatapp`.
- F5 Mergeable Ingress routes `/` to frontend and `/api`, `/socket.io` to backend. WebSocket support and long proxy timeouts are configured.
- Public demo: `http://mychatapp.mywire.org:30080` (HTTP-only; use only non-sensitive demo credentials).
- Argo CD `v3.6.7`, namespace `argocd`; Application `chatapp` watches GitOps `main`, path `.`, recursive rendering with explicit include allow-list.

## Jenkins CI and GitOps delivery — verified 2026-12-28

Jenkins Pipeline `ChatApp-Pipeline` now contains an `Update GitOps Repository` stage after successful image pushes.

Pipeline flow:
1. Checkout application source.
2. Verify required tools.
3. Run SonarQube analysis and wait for Quality Gate.
4. Build backend and frontend Docker images.
5. Run Trivy scanning. The configured critical OS vulnerability gate is enforced; library findings are reported with non-blocking policy (do not claim every vulnerability class blocks the build).
6. Push both images to Docker Hub.
7. Check out `Abusufiyan01/chatapp-gitops` using Jenkins credential ID `github-chatapp-gitops`.
8. Update both backend and frontend Deployment image tags to the short source commit SHA.
9. Commit and push the manifest changes to GitOps `main`.
10. Argo CD detects the Git revision and reconciles the included Kubernetes resources.

**Verified successful run on 2026-12-28:**
- Pipeline result: `Finished: SUCCESS`.
- SonarQube Quality Gate: `OK`.
- Trivy critical OS gate: passed; library scan is not a blocking gate.
- Published images:
  - `abusufiyan70/chatapp-backend:8aa4631`
  - `abusufiyan70/chatapp-frontend:8aa4631`
- GitOps commit: `bb6cc7c Update ChatApp images to 8aa4631`.
- Push to GitOps `main`: successful.
- Argo CD Application `chatapp`: `Synced`, `Healthy` at the verification check.
- Kubernetes Deployments: backend `1/1`, frontend `2/2`, MongoDB `1/1` available.
- Pods: backend and both frontend replicas `1/1 Running`, zero restarts at the final check. MongoDB `1/1 Running`; it showed 12 historical restarts, so investigate separately rather than presenting it as restart-free.
- Both live Deployment image references were verified as the `8aa4631` images.
- User confirmed browser application access, login, and chat functionality were working.

This proves Jenkins image publication → GitOps commit → Argo CD reconciliation → updated Kubernetes workloads → working application. It does **not** yet prove that a source-code push automatically triggers Jenkins; webhook/trigger behaviour remains to be tested.

## Argo CD policy and boundaries

- Automated sync and `selfHeal: true` are enabled and have been tested.
- Pruning is disabled (`prune: false`, `Prune=false`) and the prune demonstration was intentionally skipped.
- The Application's include allow-list manages selected backend/frontend YAML, MongoDB Deployment/Service, and ChatApp Ingress manifests.
- Secrets, namespace creation, MongoDB PV/PVC/StorageClass, Argo CD platform configuration, and F5 Helm values remain outside the Application's ownership.
- The harmless Git-managed label `gitops-test=autosync-demo` remains intentionally in the backend ConfigMap.
- A custom Ingress Lua health assessment exists in live `argocd-cm` and is documented under `platform/argocd`; it checks expected class/annotation metadata, not F5 runtime routing.

## Security and reliability cautions

- Never commit real `.env` files, Secret values, kubeconfig files, certificates, bootstrap tokens, or live join credentials.
- Kubernetes Secret base64 encoding is not encryption at rest.
- MongoDB local PV is pinned to one worker; Retain is not backup or disaster recovery. Backup/restore remains to be designed and tested.
- Backend is one replica because Socket.IO uses in-memory state.
- Cloudinary image upload requires separately configured credentials; none are stored in Git.
- Jenkins has Docker socket access and Argo CD has significant cluster permissions. Inspect actual host bindings and AWS Security Group source CIDRs before making exposure claims.
- Do not describe the public demo as encrypted; it is HTTP-only.
- Keep AWS cost low and avoid paid resources unless the user agrees.

## Next work — project remains active

1. **Automatic trigger verification:** inspect Jenkins job trigger configuration and GitHub webhook delivery; test whether a safe source push starts Jenkins automatically. Do not assume it does.
2. **End-to-end change test:** make a harmless application change, push it, and verify Jenkins → Docker Hub → GitOps commit → Argo CD → Kubernetes → browser.
3. **Rollback exercise:** use a controlled Git revert of the GitOps image update and verify Argo CD restores the previous desired image. Do not use an untracked manual rollback as the GitOps source of truth.
4. **Monitoring:** add a lightweight Prometheus/Grafana or appropriately scoped alternative, mindful of the small EC2 nodes. Metrics Server alone is not full monitoring.
5. **Terraform:** learn and implement infrastructure-as-code carefully. Avoid importing or applying against existing AWS resources until state and replacement risks are understood; agree scope/cost first.
6. **MongoDB backup/restore:** create and test a documented backup/restore approach.
7. **Reliability/security review:** investigate MongoDB's historical restarts, review probes/resources, secrets, RBAC, image pinning, AWS Security Groups, and recovery steps.
8. **Portfolio and interview preparation:** prepare architecture explanation, evidence/screenshots, honest resume bullets, demo flow, and technical Q&A.

Do not mark the project complete. Keep status and documentation updated as milestones are verified.

## Latest session update — 2026-12-30 (documentation refreshed 2027-01-01)

### Monitoring implementation verified

- Installed `prometheus-community/kube-prometheus-stack` chart version `96.13.1` as Helm release `monitoring` in namespace `monitoring`.
- Prometheus, Grafana, Alertmanager, Prometheus Operator, kube-state-metrics, and node-exporter were running and Ready at the final checks. Grafana resource limits were increased to 768Mi after the initial memory-related readiness/restart issue.
- Grafana dashboards and Prometheus metric queries were checked. Metrics Server remains a separate component.
- Created and applied `chatapp-alert-rules` with six rules: ChatAppDeploymentReplicasMismatch, ChatAppContainerRestart, ChatAppCrashLooping, NodeHighCPU, NodeHighMemory, and NodeDiskSpaceLow. Prometheus Operator accepted the rules.
- Configured Alertmanager Telegram receiver using Kubernetes Secret `telegram-bot-token`. Never print, request, or commit the token. A missing `null` receiver for the chart's Watchdog route was corrected by defining a receiver named `null`.
- Final Alertmanager status was `READY=1`, `RECONCILED=True`, `AVAILABLE=True`.
- Temporary `TelegramNotificationTest` alert using `vector(1)` fired, and the user confirmed receiving its Telegram notification. The temporary test rule should be removed if it has not already been deleted.

### Monitoring configuration and limitations

- Prometheus: one replica, 2-day retention, 2GB retention-size limit, `emptyDir` storage (not persistent).
- Grafana: persistence disabled; resource limits increased to CPU 500m / memory 768Mi.
- Alertmanager: one replica; Telegram route sends normal alerts to Telegram and suppresses Watchdog through the `null` receiver.
- Secret `telegram-bot-token` exists in namespace `monitoring`; token contents are not documented.
- The six custom rules cover ChatApp replica mismatch, container restarts, CrashLoopBackOff, node CPU, node memory, and low root filesystem space.
- Prometheus/Grafana were accessed through local port-forwards and an SSH tunnel. Stop port-forwards when finished. EC2 stop/start and public-IP/Dynu effects must be checked rather than assumed.
- Several control-plane component scrape targets (controller-manager, etcd, scheduler) and kube-proxy targets were previously DOWN due to connection refusal; this was not addressed during the Telegram integration. Revisit only with careful kubeadm configuration inspection.

### Next session

1. Confirm the temporary test rule is absent: `kubectl get prometheusrules -n monitoring`.
2. On cluster restart, verify both nodes, ChatApp workloads, Argo CD, Jenkins/SonarQube, and monitoring pods before resuming work.
3. Verify current public IP/Dynu resolution if the demo hostname does not resolve to the worker.
4. Perform a controlled ChatApp workload failure test and observe Prometheus alert state and Telegram delivery; clean up the test and restore healthy replicas.
5. Continue with the existing roadmap: automatic Jenkins source-push trigger, Git-based rollback, Terraform, MongoDB backup/restore, and reliability/security review.

Do not claim the project is complete. Do not include TLS/certificate or ExternalSecret work in the portfolio/interview narrative. Do not claim Cloudinary is configured in Kubernetes. Keep user-led learning: explain commands and wait for outputs; do not make further repo or infrastructure changes unless explicitly requested.
