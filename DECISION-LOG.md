# ChatApp DevOps Decision Log

**Purpose:** Preserve important dated architecture decisions and verified milestones without making the current-state documents carry the full project history. This is a concise decision record, not a command transcript.

## 2026-12-24 — Public ChatApp routing verified

- ChatApp was exposed through F5 NGINX Ingress using the public Dynu hostname and worker NodePort TCP 30080.
- F5 Mergeable Ingress routes `/` to the frontend, and `/api` plus `/socket.io` to the backend.
- Controller access logs showed successful API responses and Socket.IO WebSocket upgrades. The user also confirmed browser access and real-time chat.
- The frontend, backend, and MongoDB Services remain ClusterIP. MongoDB uses worker-local persistent storage.

## 2026-12-25 — Argo CD access and platform direction

- Argo CD was installed in namespace `argocd`; Metrics Server was installed and verified separately.
- A dedicated Argo CD NodePort Service was selected so Argo CD access would not depend on the ChatApp public Ingress.
- Administrative access is security-sensitive: Jenkins has Docker socket access and Argo CD has Kubernetes permissions. Do not assume admin ports are private or source-restricted without inspecting the actual Docker bindings and AWS Security Group rules.
- The user previously preferred direct browser access because the mobile-hotspot public IP changes. SSH tunnelling remains a security option to evaluate, not an implemented change.

## 2026-12-26 — ChatApp-only F5 Ingress architecture confirmed

- A temporary proposal to remove F5 and expose the frontend directly through NodePort was superseded.
- Final selected architecture keeps F5 NGINX Ingress for ChatApp only. The controller watches namespace `chatapp`.
- ChatApp master/minion Ingress resources route frontend, API, and Socket.IO traffic. The F5 HTTP listener is exposed through NodePort TCP 30080.
- Argo CD remains independent of F5 and is exposed through `argocd-server-nodeport`, NodePort TCP 30444, under the `/argocd/` base path.
- ChatApp's public demo remains HTTP-only. Argo CD's browser certificate was not verified as trusted; do not describe it as trusted HTTPS.
- The worker-side Dynu updater follows the worker's changing public IPv4 address.
- The live F5 configuration and Argo CD NodePort were verified after the correction. Historical direct-NodePort plans are superseded.

## 2026-12-26 — Argo CD Application created and reconciled

- Argo CD Application `chatapp` was created in namespace `argocd`, sourcing `Abusufiyan01/chatapp-gitops`, branch `main`, path `.`.
- Directory recursion is enabled with an explicit allow-list for backend YAML, frontend YAML, MongoDB Deployment/Service, and ChatApp Ingress manifests.
- The Application intentionally does not own Secrets, namespace creation, MongoDB PV/PVC/StorageClass, Argo CD platform configuration, or F5 Helm values.
- A custom Lua health assessment was added manually to live ConfigMap `argocd-cm` so expected F5 Mergeable Ingress resources can be reported Healthy. It checks class/annotation metadata; it does not independently prove F5 runtime routing. F5 `AddedOrUpdated` events were separately observed.
- The Lua customization is not yet managed declaratively. A backup was saved on the control-plane at `~/chatapp-gitops/argocd-cm-backup.yaml`; it was not confirmed as committed.

## 2026-12-26 — Auto-Sync and Self-Heal verified; Prune deliberately disabled

- Automated sync and `selfHeal: true` were enabled for the `chatapp` Application.
- Auto-Sync passed: a Git-managed ConfigMap label `gitops-test=autosync-demo` was committed, and Argo CD applied it without a manual sync.
- Self-Heal passed: the live value of that existing Git-managed label was changed; controller logs recorded `Synced -> OutOfSync`, automated sync, resource application, and `OutOfSync -> Synced`. The Git-defined value was restored.
- A temporary live-only label was removed after testing. The demonstration label `gitops-test=autosync-demo` remains intentionally in Git and live state.
- Pruning remains disabled (`prune: false`, `Prune=false`) and was not tested, at the user's request.

## 2026-12-27 — Documentation and continuity

- The four existing project documents were updated to record the Auto-Sync and Self-Heal milestone.
- The previous handoff and status documents accumulated repeated historical updates and stale statements. This cleanup separates current operational guidance from dated project history.
- Current intended next implementation phase: Jenkins publishes images, updates image references in the GitOps repository, and Argo CD deploys from Git. Jenkins must not receive Kubernetes credentials or run `kubectl` for deployment.

## Superseded or deferred decisions

- Direct frontend NodePort exposure without F5: superseded by the ChatApp-only F5 Ingress architecture.
- Argo CD through the ChatApp/F5 Ingress: not selected; Argo CD remains on its dedicated NodePort.
- Prune demonstration: explicitly skipped; pruning stays disabled.
- SSH-tunnel-only administration: proposed for security review, but not implemented or confirmed as the current access method.


## Detailed historical snapshots

The full pre-cleanup documents are preserved for reference and troubleshooting detail; they are archival snapshots, not current instructions:

- [Previous complete handoff (2026-12-27)](history/CLAUDE-PROJECT-HANDOFF-2026-12-27.md)
- [Previous project status and engineering audit (2026-12-27)](history/PROJECT-STATUS-2026-12-27.md)

Use the concise root-level documents for current state. Consult the archives only when a historical command, investigation, or detailed explanation is needed.


## 2026-12-28 — Jenkins GitOps image promotion and live deployment verified

- Jenkins `ChatApp-Pipeline` completed successfully with SonarQube Quality Gate `OK` and the configured Trivy critical OS vulnerability gate passing. Trivy library findings remain non-blocking under the current pipeline policy.
- Jenkins built and pushed both Docker images using source commit tag `8aa4631`:
  - `abusufiyan70/chatapp-backend:8aa4631`
  - `abusufiyan70/chatapp-frontend:8aa4631`
- The Jenkins `Update GitOps Repository` stage committed and pushed `bb6cc7c Update ChatApp images to 8aa4631` to GitOps `main`.
- Argo CD Application `chatapp` was observed `Synced` and `Healthy`.
- Kubernetes Deployment image references were queried and confirmed to use both `8aa4631` images. Final Deployment availability was backend 1/1, frontend 2/2, MongoDB 1/1.
- Backend and both frontend Pods were Running and Ready with zero restarts at the final check. MongoDB was Ready but had 12 historical restarts; no root cause has been established.
- The user confirmed the browser application worked, including login and chat.
- This verifies Jenkins image publishing → GitOps commit/push → Argo CD reconciliation → Kubernetes rollout → functional application. It does not yet verify that a source repository push automatically triggers Jenkins.

## 2026-12-28 — Project remains active; next milestones agreed

- Documentation is being maintained as an interviewer-facing record of verified progress, not as a project completion report.
- The project remains in progress while the user prepares a resume and continues development.
- Next milestones: verify automatic Jenkins triggering from GitHub, complete a source-change end-to-end test, demonstrate Git-based rollback, add monitoring, implement Terraform carefully, investigate MongoDB historical restarts, test backup/restore, and complete reliability/security and interview preparation.
- Do not describe the project as finished until the remaining work is completed and verified.


## 2026-12-30 — Monitoring and Telegram alert delivery

- **Decision:** Use the Prometheus Operator stack installed through Helm for cluster/workload metrics, Grafana dashboards, and Alertmanager notifications.
- **Implementation:** Helm chart `prometheus-community/kube-prometheus-stack` version `96.13.1`, namespace `monitoring`; Prometheus and Grafana use ephemeral storage for this learning environment. Alertmanager runs one replica.
- **Alert coverage:** six Prometheus rules for ChatApp replica mismatch, container restarts, CrashLoopBackOff, node CPU, node memory, and low root filesystem space.
- **Notification channel:** Telegram. Bot token is stored in Kubernetes Secret `telegram-bot-token`; never place token or private chat details in Git.
- **Configuration issue resolved:** defined the `null` receiver referenced by the chart's Watchdog route. Alertmanager then reported `READY=1`, `RECONCILED=True`, and `AVAILABLE=True`.
- **Verification:** a temporary `TelegramNotificationTest` alert fired and the user confirmed receipt of the Telegram message.
- **Trade-off:** Prometheus uses `emptyDir` with 2-day retention/2GB cap; Grafana persistence is disabled; Alertmanager is single-replica. This is not durable or HA monitoring.
