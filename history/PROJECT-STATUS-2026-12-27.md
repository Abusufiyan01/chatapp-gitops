# ChatApp DevOps Project Status and Engineering Audit

**Last updated:** 2026-12-26  
**Purpose:** Record the project roadmap, implemented work, verified outcomes, troubleshooting history, deliberate scope exclusions, and remaining work.

This status reflects repository and live-cluster evidence available through 2026-12-24. “Complete” means implemented and verified for this learning environment; it does not imply production-grade resilience or high availability.

## 1. Project objective and scope

The project uses an existing full-stack ChatApp to demonstrate an end-to-end DevOps workflow. The focus is CI/CD, containerization, Kubernetes operations, GitOps, infrastructure automation, and observability—not application feature development.

Repositories:
- Application source and CI pipeline: [full-stack_chatApp](https://github.com/Abusufiyan01/full-stack_chatApp)
- Kubernetes manifests and deployment operations: [chatapp-gitops](https://github.com/Abusufiyan01/chatapp-gitops)

The design prioritizes zero/additional-low-cost infrastructure. It avoids EKS, a paid AWS Load Balancer, NAT Gateway, and Route 53.

## 2. Roadmap status

| Phase | Scope | Status at 2026-12-24 |
|---|---|---|
| 1 | Application and repository preparation | Complete |
| 2 | Docker containerization and image publishing | Complete |
| 3 | Jenkins installation and CI pipeline | Complete |
| 4 | SonarQube analysis, Quality Gate, and Trivy scanning | Complete, with documented test-coverage limitation |
| 5 | AWS EC2 infrastructure and kubeadm Kubernetes cluster | Complete for the current manually provisioned cluster |
| 6 | MongoDB Kubernetes deployment and persistent storage | Deployed and verified; backup/restore remains outstanding |
| 7 | Backend and frontend Kubernetes deployment | Deployed; application API and user workflows tested |
| 8 | F5 NGINX Ingress for ChatApp, Dynu DNS/DDNS, and external application access | F5 live; post-upgrade ChatApp regression test still pending |
| 9 | Argo CD installation and separate NodePort access | Installed; NodePort 30444 and public login-page access verified; GitOps Application not yet created |
| 10 | Jenkins-to-GitOps image promotion and automated deployment flow | Pending; implement after initial Argo CD reconciliation |
| 11 | Prometheus and Grafana monitoring | Pending (Metrics Server is installed; it is not a replacement) |
| 12 | Kubernetes feature demonstrations and operational exercises | Pending |
| 13 | Security/reliability hardening | Pending |
| 14 | Terraform infrastructure as code | Pending |
| 15 | Final end-to-end verification and documentation | Pending |

## 3. Implemented work and evidence

### 3.1 Application and repositories

The existing application is a React/Vite frontend, Node.js/Express backend with Socket.IO, and MongoDB. The project deliberately focuses on delivery and operations around this application. Application source and Kubernetes deployment configuration are maintained in separate repositories.

### 3.2 Docker and CI

The frontend and backend are containerized and published to Docker Hub. The GitOps manifests currently reference:
- `abusufiyan70/chatapp-frontend:cf77b5f`
- `abusufiyan70/chatapp-backend:070dfff`

The Jenkins pipeline includes source checkout, tool checks, SonarQube analysis and Quality Gate, image build, Trivy scan, and image publishing. A previously verified milestone was Jenkins Build #43, where the SonarQube Quality Gate passed. Trivy 0.77.0 was used with a critical OS vulnerability gate; library findings were reported rather than all being configured as blocking failures.

**Known limitation:** an 80% code-coverage condition was not enforced because the application did not have a suitable automated test suite producing coverage. This is not evidence that coverage is 80%.

### 3.3 AWS and Kubernetes cluster

The cluster was provisioned manually on AWS EC2 in `ap-south-1`:
- VPC: `chatapp-vpc`, CIDR `172.31.0.0/16`
- Subnet: `chatapp-subnet-1`, `172.31.32.0/20`, `ap-south-1a`
- Security group: `k8s-nodes-sg`
- Control plane: `k8s-control-plane`, private IP `172.31.41.228`
- Worker: `k8s-worker-1`, private IP `172.31.34.18`
- Kubernetes: v1.37.4; containerd 2.2.2; Calico v3.33.1

Both nodes were Ready in the latest supplied cluster checks. The cluster was initialized with kubeadm and Pod CIDR `192.168.0.0/16`. Calico VXLAN mode is `Always`.

### 3.4 Kubernetes application

The `chatapp` namespace contains MongoDB, backend, and frontend Deployments and Services, along with application configuration and Secrets. MongoDB uses a 5Gi local PV on `k8s-worker-1`; its PVC is Bound. The frontend has two replicas; the backend has one replica.

Current manifest image tags:
- Backend: `abusufiyan70/chatapp-backend:070dfff`
- Frontend: `abusufiyan70/chatapp-frontend:cf77b5f`

The backend connects to MongoDB through Service DNS `mongo:27017`. The frontend's Nginx configuration routes API and Socket.IO requests to the backend Service. The backend readiness probe checks that the database is connected.

### 3.5 Previous Ingress architecture — historical (verified 2026-12-24)

F5 NGINX Ingress Controller is installed using Helm (release `nginx-ingress`, namespace `nginx-ingress`, chart `oci://ghcr.io/nginx/charts/nginx-ingress`, chart version `2.9.2`, controller version `5.8.2`). The application workloads remain native Kubernetes YAML; Helm is used for this third-party controller.

The controller Service is NodePort:
- HTTP: TCP 30080
- HTTPS: TCP 30443 (Service port configured; application TLS is not enabled)

The `chatapp-nginx` IngressClass is controlled by `nginx.org/ingress-controller`. Ingress `chatapp-ingress` in namespace `chatapp` uses host `mychatapp.mywire.org` and routes:
- `/` to `chatapp-frontend:80`
- `/api` to `chatapp-backend:5001`
- `/socket.io` to `chatapp-backend:5001`

Dynu provides the hostname and a worker-side systemd updater follows changes to the worker's public IPv4. The public demo URL is `http://mychatapp.mywire.org:30080`.

**Verification evidence supplied on 2026-12-24:**
- `kubectl get ingressclass` showed `chatapp-nginx` with controller `nginx.org/ingress-controller`.
- `kubectl describe ingress chatapp-ingress -n chatapp` showed the expected hostname, paths, and live frontend/backend Pod endpoints.
- `kubectl get svc -n nginx-ingress` showed the controller NodePort Service exposing 80:30080 and 443:30443.
- Controller access logs showed successful API requests (HTTP 200/201) and Socket.IO WebSocket upgrade requests returning **HTTP 101 Switching Protocols**.
- The user also confirmed that the public application and real-time chat work in the browser.

An earlier Warning event saying the Ingress host was required refers to a previous invalid configuration. Later `AddedOrUpdated` events and the current Ingress description confirm the corrected host-based configuration was accepted.

### 3.6 Secrets and repository hygiene

Real `.env` files are ignored by Git; example templates are tracked. The backend Kubernetes Secret contains `JWT_SECRET` and `MONGODB_URI`; MongoDB root credentials are held in a separate Secret. Never commit Secret values, kubeconfig files, certificates, bootstrap tokens, or live kubeadm join commands.

Kubernetes Secret data being base64-encoded does not itself provide encryption. Production hardening should address encryption at rest and access control.

## 4. Troubleshooting history

| Problem | Investigation / resolution | Outcome / caveat |
|---|---|---|
| Calico cross-node networking and CoreDNS timeouts | Changed Calico IPPool VXLAN mode from `CrossSubnet` to `Always`. | Cross-node Pod networking and Service DNS subsequently worked. |
| MongoDB authentication failure | Corrected backend URI authentication database using `authSource=chatApp`; kept root and application credentials separate. | Backend connected using the application database user. |
| MongoDB persistence | Created no-provisioner StorageClass with WaitForFirstConsumer, 5Gi local PV, and PVC. | PVC Bound; storage remains tied to the worker and is not a backup/HA solution. |
| Backend readiness could be green while DB was unavailable | Readiness now checks that health response reports database connected. | Readiness reflects DB connectivity; liveness remains an HTTP health check. |
| Pod/container restarts and SandboxChanged | Both EC2 nodes report the same boot time, 2026-12-24 08:23:52 UTC; worker containerd started at 08:23:58 UTC. Several system and application Pods had restart counts around this infrastructure restart. | Evidence strongly correlates the restart wave with a simultaneous node reboot. The historical SandboxChanged event is no longer available in current events, and the reboot initiator/root cause is unknown. Do not claim a definitive cause. |
| Git push rejected because remote had new commits | Fetched remote changes and integrated them before pushing. | Current Windows working tree reports clean and synchronized with `origin/main` at `d33ad41`. |
| External API and WebSocket routing | F5 NGINX Ingress routes API and Socket.IO paths to the backend Service. | Access logs on 2026-12-24 show API 200/201 and WebSocket 101. |

## 5. Deliberate exclusions and deferred features

| Item | Decision | Reason |
|---|---|---|
| AWS EKS | Excluded | Additional managed-service cost; kubeadm on EC2 is the learning target. |
| Paid AWS Load Balancer | Avoided | Cost; NodePort on the worker is used for this demo. |
| NAT Gateway | Excluded | Cost. |
| Route 53 | Excluded | Dynu provides the demo hostname. |
| Helm | Used for third-party components, including F5 NGINX Ingress Controller. | ChatApp application resources remain native Kubernetes YAML. |
| Kustomize | Not currently used | Keep manifests straightforward; revisit if environment overlays become necessary. |
| Gitleaks | Deferred from current scope | Can be added later as a security enhancement. |
| cert-manager | Excluded for now | Initial external-access milestone uses HTTP; TLS can be revisited. |
| Cloudinary profile-picture upload | Skipped | Requires Cloudinary credentials; not necessary for the DevOps demonstration. |
| SonarQube 80% coverage condition | Not enforced | No suitable automated test suite/coverage report was available. |

## 6. Current design limitations and follow-up improvements

1. **MongoDB local PV:** data is tied to `k8s-worker-1` and its disk. Reclaim policy `Retain` is not a backup. Add and test backup/restore.
2. **Single backend replica:** keep one replica because Socket.IO state is in memory and no shared adapter/sticky-session design is configured. Scaling requires an explicit cross-replica plan.
3. **SSH security:** infrastructure notes record SSH temporarily allowed from `0.0.0.0/0`. Restrict to trusted source IPs or a controlled access path.
4. **Public HTTP:** the demo is not HTTPS. Do not use real or sensitive credentials on this endpoint.
5. **NodePort exposure:** the AWS security group currently permits TCP 30080 broadly because the administrator's client IP changes. Narrow this when practical.
6. **Kubernetes Secrets:** restrict RBAC/API access and configure encryption at rest for a stronger security baseline.
7. **Restart root cause:** simultaneous node reboot is strongly supported by timestamps, but the initiator remains unknown. Inspect EC2/CloudTrail history if root-cause attribution is needed.
8. **CI tests:** add automated tests and coverage reporting before enforcing a meaningful coverage threshold.
9. **Image update flow:** Jenkins builds and pushes images; automated GitOps manifest update and Argo CD reconciliation are still pending. Use immutable commit-based tags.
10. **Resource/availability posture:** this is a small two-node learning cluster, not a highly available production cluster. The control plane and local MongoDB storage are single points of failure.

## 7. Remaining implementation plan

1. **Argo CD:** install Argo CD and configure it to reconcile this GitOps repository.
2. **CI-to-GitOps automation:** have Jenkins publish a new immutable image tag and update the corresponding manifest in Git; let Argo CD perform deployment reconciliation.
3. **Monitoring:** deploy Prometheus and Grafana, add cluster/node/Pod metrics, and create useful dashboards and basic alerts within the EC2 resource budget.
4. **Kubernetes feature demonstrations:** practice rollouts/rollback, scaling, ConfigMaps/Secrets, probes, scheduling, storage, and troubleshooting, documenting each exercise.
5. **Hardening:** tighten security-group access, review RBAC and Secrets, add backup/restore, and assess TLS and resource policies.
6. **Terraform:** codify AWS networking, security groups, and EC2 provisioning. Include worker storage-directory preparation and Kubernetes bootstrap prerequisites. Protect Terraform state and secrets.
7. **Final verification and documentation:** test clean deployment/reconciliation, application routes, rollback, backup/restore, security boundaries, and cleanup/cost-control steps.

## 8. Definition of project completion

The project should only be called complete after:
- Ingress provides external access without an unexpected paid Load Balancer. **Complete for the current HTTP demo.**
- Argo CD reconciles the GitOps repository.
- Jenkins-to-GitOps image promotion is demonstrated.
- Prometheus and Grafana collect and display meaningful metrics.
- Terraform can reproducibly provision the agreed AWS infrastructure.
- Backup/restore and security boundaries are tested.
- Documentation includes setup, deployment, troubleshooting, limitations, and cleanup/cost-control steps.

**Current summary:** CI foundation, Kubernetes application deployment, and externally accessible F5 NGINX Ingress are working and have verification evidence. Argo CD, CI-to-GitOps automation, observability, Kubernetes feature demonstrations, hardening, and Terraform remain.


## 9. Progress update — 2026-12-25: Argo CD installed; public exposure marked for removal

### Argo CD installation and routing milestone
- Argo CD v3.6.7 is installed in namespace `argocd`; the core application-controller, Redis, repo-server, and server components were observed Ready.
- Metrics Server v0.9.2 is installed and `kubectl top nodes` works. A lab-only `--kubelet-insecure-tls` workaround is configured because Kubelet serving certificates lack node-IP SANs; this is not a production TLS posture.
- Argo CD was temporarily exposed through the F5 NGINX Ingress at `http://mychatapp.mywire.org:30080/argocd/`.
- On 2026-12-25 the user verified:
  - ChatApp root `/`: HTTP 200.
  - Argo CD `/argocd/`: HTTP 200.
  - Argo CD `/argocd`: HTTP 307 redirect to `/argocd/`.
- This proves the temporary public route worked; it does not make it a recommended security design.

### Security decision
- **Chosen design: private Argo CD administration through a control-plane loopback port-forward and an SSH local tunnel from Windows.**
- Reason: Argo CD has powerful cluster deployment permissions, while the current public NodePort 30080 is broadly reachable and external HTTP does not protect browser-to-Ingress credentials.
- The F5 upstream connection to Argo CD Service port 443 is HTTPS, but that does not encrypt the external browser-to-Ingress HTTP connection.
- The ChatApp public demo remains on TCP 30080. Removing Argo CD's Ingress does not mean closing that NodePort.
- The public Argo CD Ingress manifest `argocd/argocd-ingress.yaml` is still present at the time this decision was documented. Its deletion and live verification are pending; do not state that public access has already been disabled.
- See `MANUAL-CHANGES.md` section 17 for the chosen access architecture and implementation checklist.

### Claude handoff accuracy notes
- The claim that Jenkins and SonarQube were already configured for private SSH-tunnel access is not independently established by the current GitOps documentation/context. Inspect their actual access setup before recording this as a verified project fact.
- The Argo CD Application manifest does not yet exist. `argocd/application.yaml` was not found in the GitHub repository at this update.
- Do not create an Application that recursively syncs the repository root. That would encounter non-manifest material such as `nginx-ingress/values.yaml` and Argo CD's own configuration/Ingress files.
- Initial Application design should explicitly select only the intended workload manifest directories/files. Keep manually provisioned credentials out of Git. Begin with manual sync, `prune: false`, and no self-heal; inspect the diff before syncing.
- Keep the MongoDB local-storage infrastructure resources (static PV and StorageClass) outside the first Argo CD sync. They are cluster-scoped and the PV uses `Retain`; review PVC ownership separately before deciding whether Argo CD should manage it.
- Do not enable automated prune or self-heal until resource ownership, storage lifecycle, and Secret handling are verified.

### Current roadmap state
1. Argo CD installed and temporary path routing verified.
2. Private Argo CD access implementation is the immediate security task.
3. Create a narrowly scoped Argo CD Application with safe manual sync settings and inspect the diff.
4. Then implement Jenkins-to-GitOps image promotion and Argo CD reconciliation.
5. Monitoring, Kubernetes feature demonstrations, hardening, Terraform, and final audit follow the agreed roadmap.


## 9. Architecture decision — remove F5 NGINX and use direct NodePort Services (2026-12-26)

The user selected a simpler direct-NodePort architecture instead of retaining F5 NGINX Ingress. This supersedes the earlier plan to keep F5 as the public entry point. The prior F5 deployment and Ingress routing are historical project work and are not the target architecture.

### Target architecture

| Component | Kubernetes Service | Exposure |
|---|---|---|
| ChatApp frontend | `chatapp-frontend` | NodePort TCP `30080` |
| ChatApp backend | `chatapp-backend` | ClusterIP TCP `5001` |
| MongoDB | `mongo` | ClusterIP TCP `27017` |
| Argo CD | `argocd-server-nodeport` | NodePort TCP `30444`, AWS Security Group source restricted to administrator's current public IP `/32` |

- ChatApp public demo URL remains `http://mychatapp.mywire.org:30080`; Dynu continues to point the hostname to the worker's current public IPv4 address.
- The frontend container's own Nginx configuration continues to proxy `/api` and `/socket.io` internally to `chatapp-backend:5001`. This is application-level reverse proxying inside the frontend container, not a Kubernetes Ingress controller.
- Argo CD retains its separate NodePort Service and existing `/argocd` base path configuration. Its NodePort must not be opened to `0.0.0.0/0`.
- The AWS security group must continue to allow TCP `30080` for the public ChatApp demo. TCP `30444` is to be allowed only from the administrator's current public IP `/32`.

### GitHub changes completed directly

- Updated `frontend/service.yaml`: Service type is now `NodePort`, with `nodePort: 30080`.
- Deleted `ingress/chatapp-master.yaml` and `ingress/chatapp-ingress.yaml`.
- Deleted `nginx-ingress/values.yaml`; no F5 Helm values are needed in the target design.
- Kept `argocd/argocd-nodeport.yaml` exposing Argo CD at NodePort `30444`.
- Updated the GitOps README to describe direct NodePort access.

### Live-cluster cutover — not yet performed or verified

The GitHub manifest changes do not themselves alter the running cluster. The F5 controller currently owns NodePort `30080`; it must be removed before the frontend NodePort Service can claim that same port.

Required controlled sequence on the control-plane after the user pulls the latest `main`:
1. Confirm the frontend Service is still ClusterIP and the F5 controller currently owns TCP `30080`; record current app health and endpoints.
2. Apply the updated `frontend/service.yaml` only after freeing NodePort `30080` (the exact order must avoid a NodePort collision; uninstalling F5 releases its Service port).
3. Remove the live ChatApp Ingress resources and uninstall the F5 Helm release `nginx-ingress` from namespace `nginx-ingress`; verify the namespace/controller resources are gone.
4. Verify `chatapp-frontend` Service is NodePort `80:30080`, endpoints include both frontend Pods, and the app responds at the public hostname.
5. Verify API and Socket.IO still work through the frontend container's Nginx proxy.
6. Apply/verify the existing Argo CD NodePort Service `argocd-server-nodeport` on TCP `30444`; remove any live Argo CD Ingress left from the former shared-port design.
7. Restrict AWS Security Group TCP `30444` to the administrator's current public IP `/32`, while retaining public TCP `30080` for ChatApp.
8. Test Argo CD direct access, confirm its TLS/certificate behavior, and verify the old shared path on TCP `30080` no longer exposes Argo CD.

Do not claim the direct NodePort architecture is live until the cutover and browser/API/WebSocket checks succeed. No Kubernetes resources have been changed by these GitHub-only edits.


## 9. Architecture decision update — ChatApp-only F5 NGINX Ingress (2026-12-26)

This decision supersedes the direct-NodePort architecture described in earlier historical sections above.

### Selected target

- Retain the F5 NGINX Ingress Controller (Helm release `nginx-ingress`, namespace `nginx-ingress`, chart version `2.9.2`, controller version `5.8.2`).
- Use the controller's HTTP NodePort TCP `30080` as the single public entry point for ChatApp.
- Keep the ChatApp frontend and backend Services as ClusterIP.
- Use the ChatApp master/minion Ingress pair for path-based routing on host `mychatapp.mywire.org`:
  - `/` → `chatapp-frontend:80`
  - `/api` → `chatapp-backend:5001`
  - `/socket.io` → `chatapp-backend:5001`
- Preserve F5 NGINX WebSocket support and 3600-second proxy read/send timeouts for Socket.IO.
- Argo CD is not routed through Ingress. It remains exposed by `argocd-server-nodeport` on NodePort TCP `30444`, with the AWS Security Group rule intended to be restricted to the administrator's current public IPv4 `/32`.
- The F5 controller's `watchNamespace` is narrowed to `chatapp`; it does not need to watch `argocd`.

### GitOps repository changes pushed

- Restored `ingress/chatapp-master.yaml`.
- Restored `ingress/chatapp-ingress.yaml` with the three requested routes and WebSocket/time-out annotations.
- Restored `nginx-ingress/values.yaml` with HTTP NodePort `30080`, HTTPS NodePort `30443`, `externalTrafficPolicy: Local`, and `watchNamespace: "chatapp"`.
- Changed `frontend/service.yaml` back to ClusterIP.
- Kept `argocd/argocd-nodeport.yaml` on NodePort `30444`; no Argo CD Ingress manifest was restored.
- Updated the README to describe this selected architecture.

### Live-cluster status

These are GitHub manifest/document changes only. They do not install/upgrade the Helm release, apply Ingress resources, or alter AWS Security Groups. The live cluster must be inspected before applying changes. In particular, check whether the F5 release/controller still exists and whether the frontend Service is currently NodePort or ClusterIP. Apply the Helm values and ChatApp Ingress resources as needed, then verify all three paths and Socket.IO WebSocket upgrade. Verify Argo CD direct NodePort separately; do not route it through the ChatApp Ingress.


## 9. Verified architecture and live changes — 2026-12-26

This section is the current source of truth and supersedes earlier status statements describing direct frontend NodePort access or private SSH-tunnel-only Argo CD access.

### Current exposure architecture

| Component | Current access | Verified state |
|---|---|---|
| ChatApp | F5 NGINX Ingress HTTP NodePort 30080; `http://mychatapp.mywire.org:30080` | F5 controller and ChatApp Ingress resources are live; perform a fresh post-upgrade public regression test |
| F5 NGINX HTTPS listener | NodePort 30443 | Service port exists; no trusted app certificate is established |
| Argo CD | Dedicated Service `argocd-server-nodeport`, NodePort 30444, path `/argocd/` | Internal HTTP 200 and public browser login page confirmed |
| Backend | ClusterIP `chatapp-backend:5001` | Remains internal |
| Frontend | ClusterIP `chatapp-frontend:80` | Remains internal |
| MongoDB | ClusterIP `mongo:27017` | Remains internal |

### F5 NGINX configuration now live

- Product: F5 NGINX Ingress Controller (not community ingress-nginx).
- Helm release `nginx-ingress`, namespace `nginx-ingress`, chart 2.9.2, controller 5.8.2.
- Helm revision 4, status `deployed`.
- Controller rollout completed; new Pod observed `1/1 Running`.
- Live `watchNamespace: chatapp`.
- Controller Service NodePorts: HTTP 30080 and HTTPS 30443; `externalTrafficPolicy: Local`.
- IngressClass: `chatapp-nginx`.
- Mergeable Ingress master `chatapp-master` and minion `chatapp-ingress` in namespace `chatapp`.
- Routes: `/` → `chatapp-frontend:80`; `/api` and `/socket.io` → `chatapp-backend:5001`.
- Minion retains WebSocket service annotation and 3600-second proxy read/send timeouts.

### Argo CD NodePort now live

- Applied `argocd/argocd-nodeport.yaml`; Service `argocd-server-nodeport` was created in namespace `argocd`.
- Service type NodePort, Service port 443 → targetPort 8080, NodePort TCP 30444.
- Endpoint observed: `192.168.230.31:8080`.
- Deleted live `argocd-ingress`; subsequent `kubectl get ingress -A` showed only the two ChatApp Ingress resources.
- Internal test `curl -k -I --connect-timeout 5 https://172.31.34.18:30444/argocd/` returned `HTTP/1.1 200 OK`.
- Public browser later displayed the Argo CD login page at `https://13.233.165.112:30444/argocd/`. Successful login has not yet been demonstrated.
- Browser showed “Not secure”; TLS responds, but a publicly trusted certificate matching the IP/hostname is not configured/verified.
- Initial public curl to `13.233.165.112:30444` timed out. The user subsequently changed AWS network access and the browser loaded the login page. Exact Security Group source CIDR was not captured; inspect the actual inbound rule before documenting its security scope.

### Commands executed for the live change

On Kubernetes control-plane EC2:
```bash
kubectl apply -f argocd/argocd-nodeport.yaml
kubectl delete ingress argocd-ingress -n argocd

helm upgrade nginx-ingress ./ingress-nginx/nginx-ingress-2.9.2.tgz \
  --namespace nginx-ingress \
  --values nginx-ingress/values.yaml

kubectl rollout status deployment/nginx-ingress-controller -n nginx-ingress
helm get values nginx-ingress -n nginx-ingress
```

The Helm upgrade was in-place; no reinstall was performed. It changed the live controller watch namespace from `chatapp,argocd` to `chatapp` while preserving the controller NodePorts and other values.

### Remaining verification and work

1. Re-test public ChatApp after the F5 upgrade: homepage, API, and Socket.IO WebSocket HTTP 101. The user had confirmed ChatApp worked before; this latest post-upgrade regression test is outstanding.
2. Inspect AWS Security Group `k8s-nodes-sg` rules for TCP 30080, 30443, and 30444. ChatApp remains public for demos. Admin UI access policy: broad access during short normal work sessions if needed due changing hotspot IP; restrict Jenkins, SonarQube, and Argo CD admin ports to current PC public IPv4 `/32` before interviews/demos. Keep strong authentication. Do not assume port 30444's source rule from browser reachability.
3. Verify successful Argo CD login. Login-page display alone is not proof of authentication.
4. TLS certificate is not publicly trusted; HTTPS should not be described as fully secured until certificate identity/trust is addressed.
5. Argo CD Application and GitOps reconciliation are still pending. Create a narrowly scoped Application; do not recursively sync the repository root. Begin with manual sync, `prune: false`, no self-heal; exclude local PV/StorageClass and manually managed Secrets initially until ownership/lifecycle are reviewed.
6. Continue Jenkins-to-GitOps image promotion, Prometheus/Grafana, Kubernetes feature exercises, security/reliability hardening, Terraform, MongoDB backup/restore, final end-to-end audit and cost-control documentation.

### Local repository note

On control-plane, `git status` showed branch `main` up to date with `origin/main`, with one untracked directory `ingress-nginx/`. It contained only the downloaded chart archive `nginx-ingress-2.9.2.tgz` (368,178 bytes), used for the Helm upgrade. It is not another controller installation. Do not delete it without checking whether it is still needed. After these documentation commits, pull latest `main` on Windows and control-plane before continuing.


## 2026-12-26 — Argo CD Application manifest prepared (not yet applied)

- User authenticated successfully to Argo CD v3.6.7 UI; the empty Applications page was expected because no Application CR existed.
- User re-tested public ChatApp and supplied a screenshot showing the chat interface and existing conversation; frontend reachability verified, full API/WebSocket regression still pending.
- Added `argocd/chatapp-application.yaml` to GitHub main (commit `85cbd5d41b333c4f9f00eb212ae25cb31dc0a25c`; blob `040ffb26f517bfb974f3c669aab23a414825a0f7`).
- App source is repository root with recursive directory rendering and explicit include allow-list for backend/*.yaml, frontend/*.yaml, mongodb/deployment.yaml, mongodb/service.yaml, and ingress/*.yaml.
- Included resources: backend ConfigMap/Deployment/Service; frontend Deployment/Service; MongoDB Deployment/Service; ChatApp master/minion Ingress.
- Excluded: Secrets, namespace, MongoDB PV/PVC/StorageClass, Argo CD resources, F5 Helm values/chart, and unrelated files.
- Destination is in-cluster Kubernetes API, namespace chatapp. Sync is manual; Prune=false; no automated sync/self-heal.
- **Not yet live:** manifest has not been pulled to control-plane or applied. No Argo CD reconciliation has occurred.
- Next: pull latest main on Windows/control-plane, inspect manifest, server-side dry-run, apply Application CR, inspect resource list/diff, and wait for review before manual Sync.


---

## Latest verified milestone — Argo CD GitOps Application Synced and Healthy (2026-12-26)

### Application

- Argo CD `v3.6.7`, namespace `argocd`.
- Application `chatapp` was created from `argocd/chatapp-application.yaml` after a successful server-side dry run.
- Source: GitOps repository `Abusufiyan01/chatapp-gitops`, branch `main`, path `.`.
- Directory renderer is recursive but uses an explicit allow-list for backend, frontend, MongoDB Deployment/Service, and ChatApp Ingress manifests.
- Secrets, namespace, MongoDB PV/PVC/StorageClass, Argo CD resources, and F5 Helm configuration are excluded.
- Sync remains manual, automated sync/self-heal are disabled, and `Prune=false`.
- User reviewed the diffs and manually synced the resources. Reviewed differences were Argo CD tracking annotations; resource specs were confirmed to match live state.

### F5 Ingress health investigation

- `kubectl describe ingress chatapp-master -n chatapp` and `kubectl describe ingress chatapp-ingress -n chatapp` showed normal F5 `AddedOrUpdated` events for both resources.
- F5 controller Pod `nginx-ingress-controller-8447f6cc77-bhbj6` was `1/1 Running`.
- Both Ingress objects have an empty `status.loadBalancer` field. This explains the default Argo CD Ingress health assessment reporting Progressing; it does not by itself indicate that F5 routing is broken.
- Master/minion use IngressClass `chatapp-nginx` and annotations `nginx.org/mergeable-ingress-type: master|minion`. Minion routes `/` to `chatapp-frontend:80`, and `/api` plus `/socket.io` to `chatapp-backend:5001`.

### Custom Argo CD health assessment

The user backed up the live ConfigMap to `~/chatapp-gitops/argocd-cm-backup.yaml`, then added a `resource.customizations` Lua health check to the live `argocd-cm` ConfigMap. It reports Healthy only when an Ingress has class `chatapp-nginx` and the F5 mergeable-ingress annotation is either `master` or `minion`; other Ingress resources report Progressing.

**Important limitation:** This Lua check validates expected class/annotation values. It does not query F5 runtime acceptance. F5 acceptance was separately verified from the normal `AddedOrUpdated` Kubernetes Events. The ConfigMap customization is currently a manual live-cluster change and has not yet been added to GitOps/declarative configuration.

After a hard refresh of the Application, the user verified:

```text
NAME      SYNC STATUS   HEALTH STATUS
chatapp   Synced        Healthy
```

### Current state

- Argo CD Application: **Synced**.
- Argo CD Application health: **Healthy** (according to the configured custom health assessment).
- F5 controller: **Running**, with normal acceptance events for master and minion Ingresses.
- No ChatApp workload, Service, MongoDB, or F5 routing changes were made as part of this health-check fix.
- The backup file is local on the control-plane and is not confirmed as tracked in Git.
- Continue to treat the custom health check as an assessment of expected configuration, not a complete end-to-end health test. Public ChatApp, API, and Socket.IO checks remain separate verification tasks.

### Next work

- Decide whether and how to manage the Argo CD `argocd-cm` customization declaratively; avoid adding the whole ConfigMap to the ChatApp Application.
- Continue remaining roadmap: Jenkins-to-GitOps image promotion, monitoring, operational exercises, security/reliability hardening, Terraform, MongoDB backup/restore, and final audit.


## Argo CD automated sync and self-heal verification — 2026-12-26

### Configuration verified

- Argo CD v3.6.7 Application: `chatapp` in namespace `argocd`.
- Application source: GitOps repository `main`, path `.`, with the existing explicit include allow-list.
- Automated sync is enabled with `selfHeal: true`.
- Pruning remains deliberately disabled: `prune: false` and sync option `Prune=false`.
- The Application was observed `Synced` and `Healthy` after the tests.
- The live `argocd-cm` configuration was inspected. Its ConfigMap `ignoreResourceUpdates` rules concern selected annotations/status; no ConfigMap label-difference ignore rule was found. The Application has no `spec.ignoreDifferences` configured.

### Auto-Sync test — passed

- A Git-managed label `gitops-test: "autosync-demo"` was added to `backend/configmap.yaml` and pushed in commit `4c9da0b` (after the automated-sync configuration commit `4e49771`).
- After pulling the repository on the control-plane, Argo CD automatically applied the label to live ConfigMap `chatapp-backend-config` without a manual sync.
- This verified Git revision change → Argo CD automated reconciliation → live Kubernetes update.

### Self-Heal test — passed

- An initial test added a new live-only label `manual-change=test`. It remained present during that test, while Argo CD continued to report the ConfigMap as Synced. Do not claim that this first test proved Self-Heal or assign a definitive root cause to that behavior.
- A controlled follow-up changed an existing Git-managed label using:
  `kubectl label configmap chatapp-backend-config -n chatapp gitops-test=manual-test --overwrite`.
- The command reported the label update, and the immediate subsequent read showed the Git value `autosync-demo` again.
- Application Controller logs at **2026-12-26 11:55:18 UTC** explicitly recorded:
  - sync status transition `Synced -> OutOfSync`;
  - initiation of automated sync to revision `4c9da0b85520bbd5f4686afb4aaf1544d46ef5c0`;
  - application of `ConfigMap/chatapp-backend-config` by `argocd-controller`;
  - successful partial sync.
- At **11:55:19 UTC**, logs recorded the status transition `OutOfSync -> Synced`.
- This is direct evidence that Self-Heal detected drift in an existing Git-managed field and restored the desired value.

### Cleanup and current test state

- The temporary live-only label was removed with:
  `kubectl label configmap chatapp-backend-config -n chatapp manual-change-`.
- The final live label output was:
  `{"gitops-test":"autosync-demo"}`.
- Keep `gitops-test: "autosync-demo"` in Git and live state as the harmless Auto-Sync demonstration label unless the user later asks to remove it from both.
- Do not remove or change project resources as part of documentation updates.

### Current interpretation and remaining work

- **Auto-Sync: verified. Self-Heal: verified. Prune: disabled and not tested.**
- The user explicitly chose to skip a Prune demonstration.
- Automated sync and self-heal only apply to resources included in the Application's desired manifests; they do not mean every cluster resource is managed by this Application.
- Continue to keep Secrets, MongoDB local storage resources, namespace setup, Argo CD platform configuration, and F5 Helm configuration outside this Application's existing include allow-list unless ownership is deliberately redesigned.
- Do not describe the first added-only `manual-change` label test as a successful Self-Heal test. The successful evidence is the later modification of the Git-managed `gitops-test` label.
