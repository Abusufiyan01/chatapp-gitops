# ChatApp DevOps Project — Complete Handoff for Claude

**Document purpose:** Give Claude a durable, detailed understanding of the ChatApp DevOps capstone, the work completed over the project journey, the reasoning behind decisions, the problems encountered and their fixes, the current verified state, and the remaining roadmap. Read this before proposing or executing the next project step.

**Snapshot date:** 2026-12-24  
**Repository:** `Abusufiyan01/chatapp-gitops`  
**Application repository:** `Abusufiyan01/full-stack_chatApp`  
**Audience:** Claude continuing the user's step-by-step DevOps learning journey.

> Accuracy rule: distinguish (1) confirmed implementation, (2) user-confirmed browser behavior, (3) evidence from command output, and (4) inference. Do not turn a likely explanation into a confirmed root cause. Some older details below are reconstructed from prior project conversations and the repository's engineering notes; where exact historical output or command is not preserved, that is stated.

---

# 0. Instructions for Claude — read first

1. This is the user's **first serious DevOps portfolio project** and is intended to become a resume-worthy capstone. The user is a BCA graduate and an intermediate DevOps learner who has mostly studied theory with some practical experience. They want hands-on practice and understanding, not just a finished result.
2. The application already exists. The project focus is **DevOps around the application**: source control, CI, code quality/security scanning, Docker, Kubernetes, GitOps, monitoring, infrastructure as code, security, reliability, and documentation. Do not divert into adding application features unless they are necessary to verify delivery/operations.
3. The user and Claude decide the project phases and steps together. Preserve that agreed roadmap and discuss a proposed change before changing its order or scope. This document records the state; it is not permission to perform every pending phase immediately.
4. Teach incrementally:
   - Give one manageable step or checkpoint at a time.
   - Say exactly where commands run: Windows PowerShell, Jenkins EC2, Kubernetes control-plane EC2, or Kubernetes worker EC2.
   - Explain each command the first time it appears: what it does, why it is needed, and what output to expect.
   - Ask the user to run the step and share output before moving on.
   - When a step is complete, explain what was accomplished and how the components work together.
   - Troubleshoot from actual output. Do not assume a command succeeded.
5. The user prefers to write Dockerfiles, YAML, Jenkinsfiles, and configuration themselves and have them reviewed. Do not dump complete ready-to-copy files as the default teaching style. Provide a complete block when the user explicitly asks for one or when a small exact correction is needed.
6. User edits the GitOps repository on Windows at:
   `C:\Devops Main project\chatapp-gitops`
   Then pushes to GitHub and pulls on the Kubernetes control-plane EC2. The user does **not** have Kubernetes installed locally on Windows. Do not ask them to run kubectl locally.
7. The user wants Markdown documentation in the repositories kept current. When documentation needs an update, use the connected GitHub integration if available: fetch the latest file and blob SHA first, then update; confirm the commit result. Never claim a push/update happened without tool confirmation. After a direct GitHub edit, remind the user to pull on Windows.
8. Prefer zero-additional-cost or minimal-cost designs. Avoid proposing paid EKS, AWS Load Balancers, NAT Gateway, or Route 53 as default solutions. Discuss possible AWS costs before recommending infrastructure resizing or adding always-on services.
9. Never ask the user to reveal passwords, tokens, private keys, Dynu update password, Secret values, kubeconfig, or live join tokens. Do not put secrets into Git, chat, screenshots, or documentation.
10. Do not blindly reapply old values. Check the live cluster and latest repository state first. In particular, the GitOps manifests and actual cluster state can differ until Argo CD is installed.
11. Do not claim the whole project is finished. At this snapshot, CI and Kubernetes application delivery plus external Ingress are working; Argo CD, CI-to-GitOps automation, monitoring, feature demonstrations, hardening, Terraform, and final audit remain.
12. The user wants an explanation of each command on first introduction and wants to understand the reason for every decision. Treat this as a learning partnership, not an unattended deployment task.

---

# 1. Project purpose and architecture overview

## 1.1 Application

The existing ChatApp is a three-part application:

- **Frontend:** React 18.3.1, Vite, browser application; uses Axios, Socket.IO client, and Zustand.
- **Backend:** Node.js / Express API with Socket.IO real-time communication. Main server source noted as `src/index.js`.
- **Database:** MongoDB.
- The production backend serves the built frontend from `../frontend/dist` in the source architecture, although the Kubernetes deployment currently uses separate frontend and backend containers/services.

Relevant backend routes/features observed in the source and project testing:
- `/health`
- `/api/auth` (including authentication check)
- `/api/messages`
- Socket.IO endpoint `/socket.io`
- User list, conversation history, send-message operations, and real-time messaging/presence.

The project is **not** primarily about building this application. It is a delivery and operations capstone using this application as the workload.

## 1.2 Two-repository model

1. Application source and CI pipeline:
   `https://github.com/Abusufiyan01/full-stack_chatApp`
2. Kubernetes manifests and operations / GitOps repository:
   `https://github.com/Abusufiyan01/chatapp-gitops`

Keep application source and deployment manifests separate. Jenkins builds application images from the application repository. The GitOps repository is the desired-state source for Kubernetes.

## 1.3 Target delivery architecture

Expected end-to-end flow:

1. Developer changes application source in `full-stack_chatApp`.
2. GitHub stores source.
3. Jenkins checks out source and runs pipeline stages.
4. SonarQube performs static analysis and Quality Gate evaluation.
5. Trivy scans the built container image.
6. Jenkins builds and publishes frontend/backend images to Docker Hub with immutable commit-based tags.
7. Later phase: Jenkins updates the image tags in `chatapp-gitops` and commits the change.
8. Argo CD (not installed yet at this snapshot) watches the GitOps repository and reconciles the Kubernetes cluster.
9. Kubernetes schedules frontend/backend Pods and MongoDB.
10. F5 NGINX Ingress Controller accepts external traffic and routes it to frontend/API/Socket.IO Services.
11. Later phase: Prometheus/Grafana provide monitoring and dashboards.
12. Later phase: Terraform codifies AWS infrastructure.

At present, steps 1–6 are implemented in the CI foundation; Kubernetes application deployment and Ingress are manually applied/operated; Argo CD and automated CI-to-GitOps reconciliation are still pending.

---

# 2. User's workflow, learning preferences, and operational boundaries

## 2.1 Where the user works

- Windows PowerShell:
  - Application repo: `C:\Devops Main project\full-stack_chatApp`
  - GitOps repo: `C:\Devops Main project\chatapp-gitops`
  - Edits YAML/Markdown and pushes commits.
- Jenkins EC2: Jenkins and CI services.
- Kubernetes control-plane EC2: kubectl, Helm, cluster administration, GitOps repo pull.
- Kubernetes worker EC2: worker-specific tasks such as local MongoDB data directory and Dynu DDNS updater.

Do not assume Windows has kubectl, kubeadm, containerd, or Helm installed.

## 2.2 Git workflow

The user's established workflow is:
1. Edit in Windows PowerShell / editor.
2. Inspect changes with `git diff`.
3. Commit and push to GitHub.
4. SSH to control-plane and pull the GitOps repo.
5. Apply or inspect Kubernetes resources from the control-plane.

When Git reports a non-fast-forward rejection:
- Do not use `git push --force` as a shortcut.
- Fetch remote commits and inspect divergence.
- Integrate remote work safely (fast-forward or rebase when appropriate).
- Resolve conflicts deliberately and verify the final history.
- The user has previously encountered rejected pushes because remote README/infrastructure documentation commits were ahead of the local branch.

## 2.3 Documentation and continuity

- Keep `PROJECT-STATUS.md`, `MANUAL-CHANGES.md`, and this handoff document consistent.
- `PROJECT-STATUS.md` is the concise status/roadmap.
- `MANUAL-CHANGES.md` records manual infrastructure state that Terraform must eventually reproduce.
- This file is the detailed historical/context handoff for Claude.
- Update documentation only from evidence; do not state unverified work as complete.
- If directly editing GitHub, fetch latest content and SHA first. Then confirm commit SHA. The local Windows copy must be pulled.

---

# 3. Infrastructure inventory

## 3.1 AWS

- AWS Region: `ap-south-1` (Mumbai)
- VPC: `chatapp-vpc`
- VPC CIDR: `172.31.0.0/16`
- Subnet: `chatapp-subnet-1`
- Subnet CIDR: `172.31.32.0/20`
- Availability Zone: `ap-south-1a`
- Security Group: `k8s-nodes-sg`
- Control-plane EC2 name: `k8s-control-plane`
- Worker EC2 name: `k8s-worker-1`
- Control-plane private IP recorded: `172.31.41.228`
- Worker private IP recorded: `172.31.34.18`
- Both nodes: 2 vCPU and approximately 4 GiB RAM; instance type documented as `t3.medium`.
- Ubuntu: `26.04.1`
- Root volumes in infrastructure notes: 30 GiB gp3 (verify current EC2 console before relying on this during rebuild).
- Both nodes in `ap-south-1a`.

**Important dynamic address detail:** EC2 public IPv4 can change after Stop/Start. The worker public IP last recorded on 2026-12-24 was `13.127.252.37`, but it is not a permanent address. Dynu updates the hostname. Always re-check the current public IP and DNS before debugging connectivity.

## 3.2 Security-group exposure

The documented security-group rules include:
- SSH TCP 22 was temporarily allowed from `0.0.0.0/0` because the user's public client IP changes. This is not a secure production baseline; restrict it when practical.
- Kubernetes API TCP 6443 is allowed from the existing Jenkins security group.
- Node-to-node traffic is allowed between instances in the same Kubernetes security group.
- Outbound traffic allowed.
- Worker NodePort TCP 30080 has been opened broadly for public HTTP demo access because the user's client IP changes.
- NodePort 30443 is configured at Kubernetes Service level, but TLS is not enabled for the app.

Never present broad SSH/HTTP ingress rules as ideal security practice. The public demo uses HTTP; do not use real/sensitive credentials on it.

## 3.3 Kubernetes

- Installation: kubeadm on EC2 (not EKS).
- Kubernetes version: `v1.37.4` (kubeadm, kubelet, kubectl).
- Container runtime: containerd `2.2.2`.
- Containerd cgroup driver: systemd (`SystemdCgroup = true`).
- Swap disabled on both nodes and in persistent swap configuration.
- CNI: Calico `v3.33.1`, installed with Tigera Operator.
- Pod CIDR: `192.168.0.0/16`.
- Calico IPPool encapsulation: VXLAN.
- Effective Calico mode: `vxlanMode: Always`.
- Nodes were both shown Ready in latest checks.
- Control-plane kubectl may need:
  `--kubeconfig=/etc/kubernetes/admin.conf`
  if the ubuntu user's kubeconfig is not set correctly.

The user has not installed Kubernetes locally on Windows. All cluster operations happen from the control-plane EC2.

---

# 4. Journey / phase-by-phase implementation history

This section preserves the sequence and key small decisions from the project conversations. It is not a claim that every historical shell command is available verbatim.

## Phase 1 — Application and repositories

### What was done
- Chose the existing full-stack ChatApp as the workload for the DevOps capstone.
- Kept the original app source repository separate from the new GitOps repository.
- Application repository: `Abusufiyan01/full-stack_chatApp`.
- GitOps repository: `Abusufiyan01/chatapp-gitops`.
- The application was copied/forked from the upstream project `iemafzalhassan/full-stack_chatApp` into the user's repository.
- Established that the learning objective is DevOps implementation rather than application feature development.
- Inspected application technology and backend configuration requirements.

### Application configuration discovered
Backend environment names present in source:
- `MONGODB_URI`
- `MONGO_INITDB_ROOT_USERNAME`
- `MONGO_INITDB_ROOT_PASSWORD`
- `JWT_SECRET`
- `PORT`
- `NODE_ENV`
- Cloudinary variables in application source:
  - `CLOUDINARY_CLOUD_NAME`
  - `CLOUDINARY_API_KEY`
  - `CLOUDINARY_API_SECRET`

Cloudinary profile-picture upload was deliberately skipped because it requires credentials and is not needed to demonstrate DevOps. Do not invent Cloudinary values or put credentials in Git.

## Phase 2 — Docker containerization and image publishing

### What was done
- Containerized frontend and backend separately.
- Built and published images to Docker Hub under:
  - `abusufiyan70/chatapp-frontend`
  - `abusufiyan70/chatapp-backend`
- Used commit-derived tags rather than relying on mutable `latest`.
- Kubernetes manifests reference the frontend tag `cf77b5f`.
- Backend tag has changed during the journey: an earlier deployment used `cf77b5f`; current repository manifest references `070dfff`. The exact historical transition is not reconstructed here; use current manifest as source of truth.
- Avoid overwriting existing image tags. Jenkins-to-GitOps automation should promote new immutable commit tags.

### Current image references in repository at snapshot
- Frontend: `abusufiyan70/chatapp-frontend:cf77b5f`
- Backend: `abusufiyan70/chatapp-backend:070dfff`

## Phase 3 — Jenkins CI server setup

### Jenkins environment recorded
- Jenkins version: `2.580.3`.
- Custom Jenkins image: `custom-jenkins:test`.
- Base image: `jenkins/jenkins:2.580.3-lts-jdk21`.
- Java: JDK 21.
- Jenkins Docker container name: `jenkins-jenkins-1`.
- Jenkins Docker network: `ci-network`.
- Jenkins container network alias: `jenkins`.
- Restart policy checked as `unless-stopped`.
- Jenkins EC2 root EBS was expanded from 20 GiB to 50 GiB; root filesystem observed about 48 GiB.
- Jenkins host had about 3.7 GiB RAM and 2 GiB swap in earlier checks.
- Docker version observed: `29.10.1`.
- Git version observed on CI host: `2.47.3`.

### CI stack
- Jenkins.
- SonarQube.
- PostgreSQL for SonarQube.
- Trivy.
- Docker build/push.
- SonarQube and PostgreSQL containers had restart policy `unless-stopped` in the checks.

### Pipeline stages and outcomes
The pipeline includes the source checkout, tool checks, SonarQube analysis, Quality Gate, Docker image build, Trivy scan, and Docker Hub publishing. The exact Jenkinsfile has evolved; fetch the latest Jenkinsfile from the application repo before changing it.

Previously verified milestone:
- Jenkins Job: `ChatApp-Pipeline`.
- Build #43.
- SonarQube Quality Gate passed.
- Trivy version: `0.77.0`.
- Critical OS vulnerability gate used.
- Library findings were reported but were not all configured as blocking failures.

### Known quality limitation
- An 80% code-coverage requirement was not enforced because the app did not have an appropriate automated test suite producing coverage.
- Do not describe the project as having 80% coverage.
- Add tests/coverage reporting before enforcing a meaningful coverage threshold.

### Troubleshooting / operations lessons
- SonarQube webhook connectivity to Jenkins was investigated using container logs.
- Jenkins/SonarQube connectivity depends on correct Docker network aliases and current host/container addresses.
- A Jenkins/SonarQube connection issue was traced to the Jenkins EC2 private IP changing after the instance was restarted. The private IP was updated where needed.
- When an EC2 instance is restarted, check its current private/public IP and any integrations configured with the old IP before assuming the application/service itself is broken.
- Avoid installing tools just for convenience when existing tools provide the needed evidence.

## Phase 4 — SonarQube and Trivy quality/security scanning

### What was done
- Integrated SonarQube analysis with Jenkins.
- Configured a Quality Gate and pipeline wait/decision.
- Verified a passing Quality Gate in Jenkins Build #43.
- Integrated Trivy image scanning.
- Added a critical OS vulnerability gate.
- Documented that library vulnerabilities and OS package findings are not identical; the gate's exact scope matters.
- Deferred coverage enforcement until coverage reports exist.

### Learning notes
- SonarQube static analysis is not a substitute for runtime tests.
- A passing Quality Gate only means the configured conditions passed.
- Trivy output must be interpreted against the configured policy and image contents.
- Never claim zero vulnerabilities if only a critical OS gate is enforced.

## Phase 5 — AWS networking and kubeadm cluster

### AWS network setup
- Created/used VPC `chatapp-vpc`.
- Created/used subnet `chatapp-subnet-1` in `ap-south-1a`.
- Configured security group `k8s-nodes-sg`.
- Launched control-plane and worker EC2 instances.
- Configured connectivity between nodes and control-plane API.
- Kubernetes API access from Jenkins was allowed via security-group relationship as documented.

### Node preparation
Both nodes were prepared for kubeadm:
- Ubuntu hosts.
- Swap disabled.
- containerd installed/configured.
- systemd cgroup driver enabled.
- Kubernetes components installed at the same version and package upgrades held.

### Control-plane initialization
The recorded initialization command was:

```bash
sudo kubeadm init \
  --apiserver-advertise-address=172.31.41.228 \
  --pod-network-cidr=192.168.0.0/16
```

After init:
- Configured kubectl access for the ubuntu user using `/etc/kubernetes/admin.conf`.
- Generated a worker join command on control plane.
- Joined worker using the generated kubeadm command.
- The actual bootstrap token and discovery hash are intentionally not stored in this document.

### Calico installation
- Installed Calico `v3.33.1` using Tigera Operator.
- Initial IPPool mode used `VXLANCrossSubnet`.
- Cross-node networking / CoreDNS service DNS timeouts were encountered.
- Changed Calico IPPool configuration to VXLAN mode `Always`.
- After this, cross-node Pod networking and Kubernetes Service DNS began working.
- CoreDNS and application Service DNS checks subsequently succeeded.
- Both nodes reached Ready.

### Important troubleshooting lesson
If Pod-to-Service DNS or cross-node Pod traffic fails:
- Check node readiness and Calico Pod health.
- Check IPPool encapsulation configuration.
- Test service DNS from a Pod.
- Do not immediately blame the application or MongoDB if DNS/networking is failing underneath it.

## Phase 6 — GitOps repository foundation and MongoDB

### Repository structure established
The GitOps repository grew to include:
- `.gitignore`
- `MANUAL-CHANGES.md`
- `namespace/chatapp.yaml`
- `mongodb/`
- `backend/`
- `frontend/`
- `ingress/`
- `nginx-ingress/`
- Other project README/status documentation.

The exact current tree should be checked with GitHub or `git ls-tree`; the list above is a functional overview.

### Secret hygiene
- Real environment files are excluded using `.gitignore`.
- `*.env` ignored.
- `*.env.example` allowed/tracked.
- `secrets/` ignored.
- Real MongoDB/backend secret files were created locally on the control-plane during manual setup but were not meant to be committed.
- Examples are placeholders only.
- The user checked that `backend/backend-secret.env` and `mongodb/mongo-secret.env` were ignored/untracked.
- Never ask for or print their contents.

### MongoDB namespace and credentials
- Namespace: `chatapp`.
- Secret: `mongo-root-credentials`.
- MongoDB root username/password supplied from a protected local environment file at setup time.
- Backend uses an application DB user with read/write permissions on database `chatApp`.
- Root and application credentials were kept separate.
- Backend connection uses `authSource=chatApp` (important fix below).

### MongoDB persistent storage design
- Local storage directory on worker: `/mnt/chatapp-mongodb`.
- Directory owner UID/GID: `999:999`.
- Permissions: `700`.
- StorageClass: `chatapp-local`.
- Provisioner: `kubernetes.io/no-provisioner`.
- Volume binding mode: `WaitForFirstConsumer`.
- PersistentVolume: `chatapp-pv`.
- Capacity: `5Gi`.
- Access mode: `ReadWriteOnce`.
- Reclaim policy: `Retain`.
- Node affinity pins the PV to `k8s-worker-1`.
- PVC: `mongo-pvc`, observed Bound to the PV.

This is node-local storage. `Retain` does not equal backup or high availability. If the worker or its underlying disk is lost, MongoDB data can be lost. Backup/restore is still pending.

### MongoDB image and security hardening
The MongoDB Deployment was hardened during the journey:
- Image pinned by digest, recorded as `mongo@sha256:34be06c7...695bf236` (fetch current manifest for the complete exact digest).
- Runs as UID/GID 999 (non-root).
- Capabilities dropped.
- RuntimeDefault seccomp profile.
- Resource requests recorded in historical deployment: 100m CPU / 512Mi memory.
- Limits recorded: 500m CPU / 1Gi memory.
- Startup/readiness/liveness probes were added/tuned.
- Recreate strategy used for MongoDB to avoid multiple writers against the local RWO volume.
- Secret name `mongo-root-credentials`.

A prior commit `a3829e2` was named **Harden MongoDB deployment and document storage setup**. It included MongoDB digest pinning/hardening, resource/probe updates, PV/PVC/storage documentation, and Secret ignore/example hygiene. Check Git history for exact file-level changes.

### MongoDB troubleshooting: authentication
- Backend initially failed MongoDB authentication.
- Investigated the URI and database authentication context.
- Corrected URI to include `authSource=chatApp`.
- Recreated/updated the backend Secret with the corrected URI.
- Backend then connected successfully.
- Do not paste actual URI or password into Git or chat.

## Phase 7 — Backend and frontend Kubernetes deployments

### Namespace
- All application workloads are in namespace `chatapp`.
- Namespace manifest: `namespace/chatapp.yaml`.

### Backend ConfigMap
- ConfigMap name: `chatapp-backend-config`.
- Values:
  - `PORT=5001`
  - `NODE_ENV=production`

### Backend Secret
- Secret name: `chatapp-backend-secret`.
- Keys:
  - `MONGODB_URI`
  - `JWT_SECRET`
- Values are not documented or committed.
- Cloudinary variables are present in source but are not configured in the Kubernetes Secret; profile-picture upload is deliberately skipped.

### Backend Deployment
- Deployment name: `chatapp-backend`.
- Namespace: `chatapp`.
- Replicas: 1.
- Container port: 5001.
- Current repository image tag at this snapshot: `abusufiyan70/chatapp-backend:070dfff`.
- Image pull policy: `IfNotPresent`.
- Resource requests: 100m CPU / 256Mi memory.
- Resource limits: 500m CPU / 512Mi memory.
- Liveness probe: HTTP GET `/health` on port 5001.
- Readiness probe: exec-based Node script calls `http://127.0.0.1:5001/health` and requires both HTTP success and JSON `database === "connected"`.
- Env values from Secret and ConfigMap.

Why readiness differs from liveness:
- The backend `/health` endpoint can return HTTP 200 even if the database is disconnected.
- Liveness asks whether the process/HTTP server is alive.
- Readiness asks whether the backend is ready to serve application requests, including DB connectivity.
- Therefore readiness checks the database status explicitly.

### Backend Service
- Service name: `chatapp-backend`.
- Type: ClusterIP.
- Port/target port: 5001.
- Selector: `app: chatapp-backend`.
- Earlier verification showed a backend endpoint such as `192.168.230.29:5001`; later endpoint IPs changed as Pods were recreated. Always inspect current EndpointSlices/Endpoints rather than hardcoding Pod IPs.

### Backend verification performed
- Checked Pod status and logs.
- Checked Service and endpoint.
- Tested service DNS and in-cluster HTTP health.
- Earlier response was:
  `{"status":"healthy","database":"connected","environment":"production"}`
  with HTTP 200.
- Confirmed MongoDB connectivity and DB authentication after authSource fix.

### Frontend Deployment
- Deployment name: `chatapp-frontend`.
- Namespace: `chatapp`.
- Replicas: 2.
- Image: `abusufiyan70/chatapp-frontend:cf77b5f`.
- Image pull policy: `IfNotPresent`.
- Container port: 80.
- Resource requests: 50m CPU / 64Mi memory.
- Resource limits: 250m CPU / 128Mi memory.
- Liveness and readiness probes: HTTP GET `/` on port 80.
- Two frontend Pod endpoints were observed on the frontend Service.

### Frontend Service
- Service name: `chatapp-frontend`.
- Type: ClusterIP.
- Service port: 80.
- Selects frontend Pods.

### Nginx reverse proxy
- Frontend Nginx proxies API and Socket.IO paths to `chatapp-backend:5001`.
- Kubernetes Service DNS is used rather than Pod IP.
- This lets frontend Pods reach backend Service independent of backend Pod IP.
- In the later F5 Ingress setup, the Ingress also has direct routes for `/api` and `/socket.io` to the backend, and `/` to the frontend. Preserve consistency with the current Ingress and Nginx config.

### Application testing
The user tested the application in the browser:
- Registration/login.
- User list and conversations.
- Two-user messaging.
- Real-time messaging / presence.
- The app worked through the earlier temporary port-forward/SSH tunnel path.
- After external Ingress was configured, user again confirmed the app and chat worked through the public Dynu URL.

### Socket.IO scaling constraint
- Backend is one replica.
- Socket.IO state is in memory.
- Do not scale backend to multiple replicas without considering sticky sessions and/or a shared Socket.IO adapter such as Redis. Redis was not in the current scope/cluster.
- Frontend has two replicas and can scale independently within resource capacity.

---

# 5. Phase 8 — F5 NGINX Ingress, NodePort, Dynu DNS and external access

This phase is **complete for the current HTTP demo** as of 2026-12-24.

## 5.1 Why Ingress was selected

- A kubeadm cluster on EC2 does not automatically have AWS cloud-controller integration to provision a working Service type LoadBalancer.
- The user wanted to avoid paid AWS Load Balancer cost.
- Chosen architecture: F5 NGINX Ingress Controller exposed using NodePort on the worker, with a Dynu hostname resolving to the worker's current public IPv4.
- No EKS, paid ALB/NLB, Route 53, or NAT Gateway was added.

## 5.2 Important controller distinction

The installed controller is **F5 NGINX Ingress Controller**, not the community `ingress-nginx` controller.

Evidence:
- IngressClass controller string: `nginx.org/ingress-controller`.
- Helm chart OCI reference: `oci://ghcr.io/nginx/charts/nginx-ingress`.
- Chart version: `2.9.2`.
- Controller/application version: `5.8.2`.

Do not substitute community ingress-nginx annotations or chart settings. The current annotations use F5 NGINX syntax.

## 5.3 Helm installation

- Helm version observed: `v4.3.0`.
- Helm release: `nginx-ingress`.
- Namespace: `nginx-ingress`.
- Chart: `oci://ghcr.io/nginx/charts/nginx-ingress`.
- Chart version: `2.9.2`.
- Controller version: `5.8.2`.
- Values file: `nginx-ingress/values.yaml`.

Reproducible installation/upgrade command recorded in `MANUAL-CHANGES.md`:

```bash
helm upgrade --install nginx-ingress oci://ghcr.io/nginx/charts/nginx-ingress \
  --version 2.9.2 \
  --namespace nginx-ingress \
  --create-namespace \
  --values nginx-ingress/values.yaml
```

The exact initial historical shell command is not guaranteed to have used these exact line breaks; this is the documented reproducible equivalent.

## 5.4 Helm values and controller Service

Current values configure:
- `controller.replicaCount: 1`
- IngressClass name `chatapp-nginx`
- IngressClass created by chart.
- Not default IngressClass.
- Watch namespace restricted to `chatapp`.
- Service type `NodePort`.
- `externalTrafficPolicy: Cluster`.
- HTTP service port 80, NodePort 30080, target 80.
- HTTPS service port 443, NodePort 30443, target 443.

Controller Service as observed:
- Name: `nginx-ingress-controller`.
- Namespace: `nginx-ingress`.
- Type: NodePort.
- ClusterIP: `10.109.252.249` (historical observation; may change if recreated).
- Ports: `80:30080/TCP`, `443:30443/TCP`.
- Controller Deployment: `nginx-ingress-controller`.
- Controller replica: 1.

The HTTPS NodePort exists, but no application TLS configuration/certificate is currently enabled. Public URL is HTTP.

## 5.5 IngressClass

Observed command:
`kubectl get ingressclass`

Output:
```
NAME            CONTROLLER
chatapp-nginx   nginx.org/ingress-controller
```

This confirms the class is owned by F5 NGINX controller.

## 5.6 ChatApp Ingress

- Ingress resource: `chatapp-ingress`.
- Namespace: `chatapp`.
- IngressClass: `chatapp-nginx`.
- Host: `mychatapp.mywire.org`.
- Annotations:
  - `nginx.org/proxy-read-timeout: "3600s"`
  - `nginx.org/proxy-send-timeout: "3600s"`
  - `nginx.org/websocket-services: "chatapp-backend"`

Routes:
| Path | Backend Service | Port |
|---|---|---:|
| `/api` | `chatapp-backend` | 5001 |
| `/socket.io` | `chatapp-backend` | 5001 |
| `/` | `chatapp-frontend` | 80 |

The ingress class is explicitly set in the resource. The hostname is explicitly set. The Ingress has no cloud LoadBalancer address; that is expected in this NodePort architecture.

## 5.7 Historical Ingress validation issue

A previous event stated:
`chatapp/chatapp-ingress was rejected: with error: spec.rules[0].host: Required value`

This was a historical event from an earlier invalid/hostless Ingress configuration. The current Ingress has the host `mychatapp.mywire.org`, and subsequent controller events reported `AddedOrUpdated`. Do not mistake the old warning for the current state.

The current `kubectl describe ingress chatapp-ingress -n chatapp` output on 2026-12-24 showed:
- IngressClass `chatapp-nginx`.
- Host `mychatapp.mywire.org`.
- Correct three routes.
- Backend endpoint `192.168.230.59:5001`.
- Frontend endpoints `192.168.230.53:80` and `192.168.230.57:80`.

Pod endpoint IPs are ephemeral and will change on rescheduling.

## 5.8 Dynu DNS and DDNS automation

- DNS provider: Dynu.
- Hostname: `mychatapp.mywire.org`.
- Last confirmed worker public IP: `13.127.252.37` on 2026-12-24.
- DNS lookup from control-plane returned the worker public IP.
- Public application URL: `http://mychatapp.mywire.org:30080`.
- User opened this URL in Windows browser and confirmed it worked.
- Control-plane curl to URL returned HTTP 200.

Why DDNS is needed:
- EC2 auto-assigned public IPv4 can change after Stop/Start.
- Dynu hostname should follow the worker's current public IPv4.
- DDNS does not reserve a static address; it updates the hostname after IP changes.

### Worker-side Dynu updater files

Configured manually on `k8s-worker-1`:
- Credentials/config file: `/etc/dynu-ddns/curl.conf`
  - root-owned
  - mode 0600
  - contains Dynu username and separate IP Update Password (secret; do not request or expose).
- Script: `/usr/local/sbin/dynu-update.sh`
  - root-owned
  - mode 0700.
- systemd service: `/etc/systemd/system/dynu-update.service`.
- systemd timer: `/etc/systemd/system/dynu-update.timer`.

Behavior:
- Script calls Dynu HTTPS IP update endpoint using protected curl config.
- Accepts successful responses beginning with `good` or `nochg`.
- Logs through syslog identifier `dynu-ddns`.
- Timer runs two minutes after boot and every five minutes thereafter.
- Timer was enabled and shown active/waiting.
- Manual API test returned `good 13.127.252.37`.
- Later journal output showed `nochg`, meaning address had not changed.

Useful commands on worker:
```bash
systemctl status dynu-update.timer
systemctl list-timers dynu-update.timer
sudo journalctl -t dynu-ddns -n 20 --no-pager
sudo systemctl status dynu-update.service
```

Security detail:
- An initial script attempt could not read root-protected curl config when run as ubuntu.
- Fixed by executing curl as root.
- The Dynu password must remain in root-only config. Never paste it into chat, terminal screenshots, Git, or Markdown.

## 5.9 External traffic/security

- AWS security group allows TCP 30080 inbound to worker.
- Current demo rule was broad because user's client IP changes.
- Narrow the CIDR when practical.
- Public HTTP only; TLS is not active.
- Do not use real or sensitive credentials on public demo.
- NodePort 30443 exists but is not evidence of TLS being configured.

## 5.10 Final live verification on 2026-12-24

User ran from Kubernetes control-plane:

### IngressClass
```
NAME            CONTROLLER
chatapp-nginx   nginx.org/ingress-controller
```

### Ingress
`kubectl describe ingress chatapp-ingress -n chatapp` showed:
- host `mychatapp.mywire.org`
- `/api -> chatapp-backend:5001`
- `/socket.io -> chatapp-backend:5001`
- `/ -> chatapp-frontend:80`
- live endpoints for backend and both frontend replicas.
- Historical Rejected warning and later AddedOrUpdated event.

### Controller Service
`kubectl get svc -n nginx-ingress` showed:
```
nginx-ingress-controller   NodePort   10.109.252.249   <none>   80:30080/TCP,443:30443/TCP
```

### Controller access logs
`kubectl logs deployment/nginx-ingress-controller -n nginx-ingress --since=10m` showed:
- `GET /` HTTP 304 (normal cache validation).
- `GET /api/auth/check` HTTP 200.
- `GET /api/messages/users` HTTP 200 or 304.
- `GET /api/messages/<id>` HTTP 200.
- `POST /api/messages/send/<id>` HTTP 201.
- Socket.IO polling requests HTTP 200.
- Socket.IO request with `transport=websocket` returned **HTTP 101**.

**Interpretation:** HTTP 101 Switching Protocols is direct access-log evidence that the WebSocket upgrade succeeded through the Ingress controller. This is stronger than simply assuming WebSocket support from a working UI. User also confirmed real-time chat worked in the browser.

Phase 8 is therefore complete for the current HTTP demo.

---

# 6. Resource sizing and cluster capacity observations

The user investigated resource sizing rather than arbitrarily adding controller limits.

## 6.1 Worker node capacity snapshot

From `kubectl describe node k8s-worker-1`:
- CPU capacity: 2 cores.
- Memory capacity: approximately 3,902,812 KiB.
- Allocatable memory: approximately 3,800,412 KiB.
- Allocatable CPU: 2 cores.
- Worker Ready.
- MemoryPressure False.
- DiskPressure False.
- PIDPressure False.

From `free -h`:
- Total RAM about 3.7 GiB.
- Used about 1.1 GiB.
- Free about 347 MiB.
- Buff/cache about 2.6 GiB.
- Available about 2.7 GiB.
- Swap 0.

## 6.2 Allocated Pod resources snapshot

Reported non-terminated worker Pods included:
- Calico node and CSI driver (no resource requests in the snapshot).
- Backend: request 100m CPU / 256Mi memory; limits 500m / 512Mi.
- Two frontend replicas: each request 50m / 64Mi; limits 250m / 128Mi.
- MongoDB: request 100m / 512Mi; limits 500m / 1Gi.
- kube-proxy (no requests in snapshot).
- NGINX controller: request 100m CPU / 128Mi memory; no limits.

Aggregate worker allocation:
- CPU requests 400m (20%).
- CPU limits 1500m (75%).
- Memory requests 1Gi (27%).
- Memory limits 1792Mi (48%).

## 6.3 NGINX controller resource observation

Using `ctr` because `crictl` was not installed:
`sudo ctr -n k8s.io tasks metrics <container-id>`

Observed:
- memory usage 101,392,384 bytes, approximately 96.7 MiB.
- memory usage limit reported UINT64_MAX (unlimited).
- CPU throttling 0.
- pids.current 12.
- Cumulative CPU usage was reported by ctr metrics.

No need to install crictl solely for this check; ctr was available.

## 6.4 Metrics Server

- `kubectl top nodes/pods -A` failed with `Metrics API not available`.
- Metrics Server is not installed/available.
- Do not pretend `kubectl top` works.
- It was not installed just for this one check.

## 6.5 Decision

Keep NGINX controller requests at:
- CPU 100m.
- Memory 128Mi.

Do not add memory/CPU limits from one instantaneous measurement. Controller memory was ~96.7Mi, roughly 76% of its 128Mi request, and worker had about 2.7Gi available at that moment. Reassess with sustained observation and cluster growth before setting limits. Current values file has no explicit resource limits.

---

# 7. Node reboot / SandboxChanged investigation

This is a useful troubleshooting case and must be described carefully.

## 7.1 Observed facts

- Control-plane `uptime -s`: `2026-12-24 08:23:52`.
- Worker `uptime -s`: `2026-12-24 08:23:52`.
- Worker `who -b`: system boot `2026-12-24 08:23`.
- Worker containerd service active since approximately `2026-12-24 08:23:58 UTC`.
- NGINX previous container termination was at approximately `08:23:58`, with current container started `08:24:53`.
- Several Kubernetes system Pods had restart counts around 10–22.
- MongoDB had 6 restarts, frontend replicas had 7 each, backend had 0, NGINX had 3 at the observed time.
- All current Pods were Running/Ready in the supplied snapshot except a completed old mongo auth-check Pod.
- NGINX last state showed Reason Unknown, exit code 255.
- `kubectl get events -A --sort-by=.metadata.creationTimestamp | grep -iE 'SandboxChanged|Killing|Started'` returned no useful output; old event had aged out/not been available.
- Worker containerd service was active; no obvious failure in `systemctl status containerd`.
- Containerd journal query around the reboot was suggested but had not yet been run in the captured context:
  `sudo journalctl -u containerd --since "2026-12-24 08:15:00" --until "2026-12-24 08:35:00" --no-pager`.

## 7.2 Interpretation

Both EC2 nodes having the same boot timestamp and worker containerd starting seconds later strongly supports a coordinated EC2 node reboot as the explanation for the broad Pod/container restart wave.

However:
- The initiating action/root cause is unknown.
- The historical SandboxChanged event was not recovered.
- Do not say conclusively whether a person, AWS action, host event, or another process initiated the restart.
- If root-cause attribution matters, inspect EC2 instance state history, EC2 system logs, and CloudTrail for the time window.

Current status: cluster recovered and Pods were Ready; root cause/initiator remains unknown.

---

# 8. Current GitOps repository map and important files

Check the live GitHub repository or local tree before assuming paths/SHAs. The following are known files and responsibilities.

## 8.1 Root-level documentation/config

- `PROJECT-STATUS.md`: concise roadmap, milestone status, known limitations, next steps.
- `MANUAL-CHANGES.md`: manual AWS/worker/Kubernetes configuration that Terraform must eventually reproduce.
- `CLAUDE-PROJECT-HANDOFF.md`: this detailed Claude context/history handoff.
- `.gitignore`: ignores real environment files and secrets directories while allowing examples.
- `README.md`: project overview / setup notes.

## 8.2 Namespace

- `namespace/chatapp.yaml`: creates namespace `chatapp`.

## 8.3 MongoDB

Known file family:
- `mongodb/deployment.yaml`
- `mongodb/service.yaml`
- `mongodb/pv.yaml`
- `mongodb/pvc.yaml`
- `mongodb/storageclass.yaml`
- `mongodb/mongo-secret.env.example`
- `mongodb/README.md`

Secret object created manually:
- `mongo-root-credentials`

## 8.4 Backend

Known file family:
- `backend/deployment.yaml`
- `backend/service.yaml`
- `backend/configmap.yaml`
- `backend/backend-secret.env.example`

Secret object created manually:
- `chatapp-backend-secret`

## 8.5 Frontend

- `frontend/deployment.yaml`
- `frontend/service.yaml`
- frontend Nginx configuration is part of the frontend image/source build; check the application repository for exact source path and current contents.

## 8.6 Ingress

- `ingress/chatapp-ingress.yaml`

## 8.7 F5 NGINX Helm values

- `nginx-ingress/values.yaml`

Important: path is `nginx-ingress`, not `ingress-nginx`. The old `ingress-nginx/values.yaml` path was checked and returned 404; current file exists under `nginx-ingress/values.yaml`.

## 8.8 Secret handling

- Never commit real `*.env`.
- Never commit `secrets/`.
- Keep `*.env.example` tracked with placeholders only.
- Kubernetes Secret values are created manually/securely.
- The handoff intentionally contains no secret values.

---

# 9. Current state snapshot (2026-12-24)

## 9.1 Git / docs

Immediately before this handoff was created, the user reported from Windows PowerShell:

```
On branch main
Your branch is up to date with 'origin/main'.
nothing to commit, working tree clean
* main d33ad41 [origin/main] Configure Dynu hostname for ChatApp
origin https://github.com/Abusufiyan01/chatapp-gitops.git (fetch)
origin https://github.com/Abusufiyan01/chatapp-gitops.git (push)
```

After that report, the documentation was updated directly on GitHub:
- `PROJECT-STATUS.md` updated with Ingress completion and roadmap corrections; commit `5718d2152d95dc45ecf3c974253053524c0df44c`.
- `MANUAL-CHANGES.md` updated with Helm/controller details, Ingress/WebSocket verification, resource sizing decision, and reboot findings; commit `8ed76e5e43b3f549f21a3f1de0675b9839ea7d2d`.
- This file is being added as a separate commit after those updates.

**Important:** the user's Windows checkout is now behind these direct GitHub commits until they run:
```powershell
git pull --ff-only origin main
git status
```
Run these in Windows PowerShell from `C:\Devops Main project\chatapp-gitops`.

## 9.2 Kubernetes workload snapshot

Known intended/observed state:
- Namespace `chatapp`.
- MongoDB Deployment 1 replica, PVC Bound.
- Backend Deployment 1 replica.
- Frontend Deployment 2 replicas.
- F5 NGINX controller 1 replica in namespace `nginx-ingress`.
- All reported Running/Ready in latest checks, except completed old Mongo auth-check Pod.
- Backend Service `chatapp-backend`, port 5001.
- Frontend Service `chatapp-frontend`, port 80.
- Mongo Service `mongo`, port 27017.
- Ingress `chatapp-ingress`.
- Controller Service NodePort 30080 and 30443.

Do a fresh live check before acting because Pods, endpoints, IPs, restarts, and EC2 public IP can change.

## 9.3 External application

- Public URL: `http://mychatapp.mywire.org:30080`.
- User confirmed application works from browser.
- User confirmed registration/login and real-time chat in prior tests.
- Controller logs on 2026-12-24 show API requests 200/201 and WebSocket upgrade 101.
- HTTP only; no TLS.

## 9.4 Completed phases at this snapshot

| Area | Status |
|---|---|
| Existing app and separate repos | Complete |
| Docker frontend/backend images | Complete |
| Jenkins CI foundation | Complete |
| SonarQube and Quality Gate | Complete with test coverage limitation |
| Trivy scan | Integrated; critical OS gate |
| AWS VPC/EC2/kubeadm cluster | Complete for current manually provisioned setup |
| Calico cross-node networking and DNS | Working after VXLAN Always change |
| MongoDB Deployment and local PV/PVC | Deployed and verified |
| Backend Deployment/Service/health/readiness | Deployed and verified |
| Frontend Deployment/Service, two replicas | Deployed and tested |
| F5 NGINX Ingress controller via Helm | Installed |
| Ingress host and routing | Verified |
| Dynu DDNS updater | Installed, enabled, tested |
| External app access | User-confirmed working |
| API through Ingress | Access-log evidence 200/201 |
| WebSocket through Ingress | Access-log evidence 101 |
| Argo CD | Not installed |
| Jenkins-to-GitOps automation | Not implemented |
| Prometheus/Grafana | Not installed |
| Terraform | Not implemented |
| Backup/restore | Not yet demonstrated |
| TLS | Not configured |
| Full hardening | Pending |
| Full final audit | Pending |

---

# 10. Problems encountered and fixes — consolidated troubleshooting journal

This is the short issue/solution index. See relevant phase sections for details.

| # | Problem | Diagnosis / fix | Result |
|---:|---|---|---|
| 1 | Calico cross-node networking / CoreDNS Service DNS timeouts | Changed Calico IPPool VXLAN mode from CrossSubnet to Always. | Cross-node networking and DNS began working. |
| 2 | MongoDB authentication error from backend | Corrected MongoDB URI auth database with `authSource=chatApp`; recreated backend Secret without exposing values. | Backend connected to MongoDB. |
| 3 | MongoDB data needs persistence | Local PV/PVC on worker with no-provisioner StorageClass and WaitForFirstConsumer; prepared path with UID/GID 999 and mode 700. | PVC Bound; data persists on that worker's local storage, but no HA/backup. |
| 4 | Backend health endpoint returns 200 even if DB down | Separate readiness probe checks JSON database status; liveness remains HTTP. | Pod readiness depends on DB connection. |
| 5 | GitOps secrets could accidentally be committed | Ignore `*.env` and `secrets/`; allow `*.env.example`. | Real env files remain untracked; templates can be versioned. |
| 6 | Git push rejected (remote has commits) | Fetch remote and integrate safely; avoid force push. | User subsequently had clean synchronized main before latest direct documentation commits. |
| 7 | Frontend/Socket.IO backend routing | Nginx reverse proxy uses Service DNS; Ingress routes API/Socket.IO to backend. | Application requests and WebSocket succeed. |
| 8 | F5 Ingress initially rejected hostless rule | Corrected Ingress to include host `mychatapp.mywire.org`; later controller event AddedOrUpdated. | Current Ingress accepted and routes correctly. |
| 9 | External IP changes after EC2 restart | Dynu DDNS updater on worker, protected curl config and systemd timer. | Hostname tracks current worker public IP when updater runs. |
| 10 | Dynu script couldn't read protected config as ubuntu | Run curl/script as root; keep config root-only. | Manual update and timer `nochg` succeeded. |
| 11 | Need evidence that WebSocket works through Ingress | Read F5 NGINX access logs; Socket.IO `transport=websocket` returned 101. | WebSocket upgrade independently verified in logs. |
| 12 | kubectl top unavailable | Metrics API not available; Metrics Server absent. Use node describe/free/ctr for current resource checks. | No unsupported claim of Metrics Server metrics. |
| 13 | NGINX resource sizing uncertain | Measured about 96.7Mi controller memory; worker had ~2.7Gi available, no pressure. Keep 100m/128Mi requests; no arbitrary limits. | Conservative resource request decision. |
| 14 | SandboxChanged/restart wave | Both nodes booted at same time; containerd started immediately after worker boot. | Strong reboot correlation; initiating cause unknown. |
| 15 | Jenkins/SonarQube integration after EC2 restart | Private IP of Jenkins EC2 changed; update dependent integration/config. | Reminder to verify IP after stop/start. |

---

# 11. Pending roadmap — recommended order

This is the current intended order, not a mandate to skip the user's phase-by-phase learning checkpoints.

## Phase 9 — Argo CD and GitOps reconciliation
Goal:
- Install Argo CD in a suitable namespace (commonly `argocd`).
- Configure it to watch `Abusufiyan01/chatapp-gitops`.
- Decide the exact path(s) to sync (application manifests, and whether third-party Helm chart config is managed separately).
- Create an Application resource.
- Understand automated vs manual sync, self-heal, prune, health status, drift, and rollback.
- First prove Argo CD can reconcile the current manifests without unintentionally changing the running application.
- Protect initial admin access and credentials.
- Resource budget is tight; inspect control-plane/worker capacity before adding Argo CD components. The user previously considered resizing worker to t3.large before Argo CD/monitoring, but that resize was not confirmed as completed. Check actual EC2 instance types/cost before recommending.

## Phase 10 — Jenkins-to-GitOps automation
Goal:
- Jenkins builds and scans images.
- Jenkins publishes unique immutable commit tags.
- Jenkins updates only the intended image tag(s) in GitOps manifests.
- Jenkins commits/pushes the change with a dedicated least-privilege GitHub credential.
- Argo CD notices the Git commit and deploys.
- Demonstrate a full source commit -> CI -> image -> GitOps commit -> Argo CD sync -> running new version flow.
- Avoid storing a broad personal access token in plaintext or logs.
- Avoid mutating the GitOps repo from an untrusted pull-request context.

## Phase 11 — Monitoring with Prometheus and Grafana
Goal:
- Monitor node, Pod, and cluster health.
- Deploy Prometheus and Grafana with resource budget in mind.
- Decide metrics source (e.g., kube-state-metrics, node exporter, kubelet/cAdvisor scrape) based on supported chart/cluster versions.
- Build useful dashboards and a few meaningful alerts.
- Metrics Server is currently absent; distinguish Metrics Server resource metrics from Prometheus observability.
- Avoid blindly installing a huge default monitoring stack on a 2-node ~4Gi worker without sizing and retention decisions.

## Phase 12 — Kubernetes feature demonstrations
Potential learning demos to agree with the user:
- Rolling update and rollout status/history/undo.
- Safe rollback.
- Replica scaling (frontend; backend only with Socket.IO caveat).
- ConfigMap update behavior.
- Secret handling and RBAC.
- Liveness/readiness/startup probes.
- Pod scheduling and node affinity.
- Taints/tolerations if appropriate.
- PVC lifecycle and storage behavior.
- Resource requests/limits and observing pressure.
- Troubleshooting CrashLoopBackOff, ImagePullBackOff, Pending Pods, DNS, endpoints, events, logs.
- Ingress routing and WebSocket evidence.
Do not add features merely for a checklist; each exercise should teach a real Kubernetes concept and be documented.

## Phase 13 — Hardening
Potential tasks:
- Restrict SSH source CIDR.
- Restrict NodePort source CIDR where possible or use a safer access method.
- TLS/HTTPS for public demo if a domain/certificate route is selected without unwanted cost.
- Review Kubernetes RBAC and Secret access.
- Consider encryption at rest for Kubernetes Secrets.
- Add image provenance/signing or secret scanning only if within agreed scope.
- Add MongoDB backup and test restore.
- Define resource policies based on observations.
- Consider pod security context and security contexts for app workloads.
- Review container image tags/digests and patch process.
- Document firewall and public endpoint risk.
Do not introduce excluded tools without user agreement.

## Phase 14 — Terraform
Goal:
- Codify VPC, subnet, security group, EC2 instances, and relevant network rules.
- Reproduce worker MongoDB directory setup (UID/GID 999, mode 700).
- Reproduce node bootstrap prerequisites and cluster creation workflow.
- Decide how to manage kubeadm join and sensitive data without embedding secrets in Terraform source.
- Protect remote state and credentials.
- Avoid destroying/recreating the current cluster until a safe migration/rebuild plan and backup exist.
- Keep costs controlled.

## Phase 15 — Final end-to-end audit and documentation
- Fresh deployment from documented instructions.
- CI quality/security evidence.
- GitOps sync and drift correction.
- Rollback test.
- External frontend/API/WebSocket tests.
- MongoDB backup/restore test.
- Security-group and Secret hygiene review.
- Monitoring dashboards/alerts.
- Terraform reproducibility.
- Cleanup/cost-control procedure.
- Architecture diagram and interview-ready explanation of design tradeoffs.

---

# 12. Interview-ready design explanations

Claude should help the user understand and explain these choices rather than merely memorize them.

## Why kubeadm on EC2 instead of EKS?
- Lower managed-service cost and more hands-on control-plane/worker learning.
- Tradeoff: user manages control plane, upgrades, CNI, runtime, availability, and operational recovery.

## Why NodePort + Ingress rather than LoadBalancer?
- Avoid automatic paid AWS Load Balancer provisioning.
- F5 NGINX controller receives NodePort traffic on worker.
- Ingress rules route host/path traffic to Services.
- Tradeoff: public NodePort and worker public IP require security and DNS management.

## Why Dynu?
- Free DDNS hostname follows worker public IP changes.
- systemd timer automates update.
- Tradeoff: hostname update delay and dependency on worker being online/outbound connected; not a static IP.

## Why F5 NGINX rather than community ingress-nginx?
- The installed chart is F5's OCI chart `ghcr.io/nginx/charts/nginx-ingress`.
- IngressClass controller string is `nginx.org/ingress-controller`.
- Annotations are F5 NGINX annotations. Do not conflate the two controller projects.

## Why native YAML for ChatApp but Helm for NGINX controller?
- Native manifests keep application Deployments, Services, ConfigMaps, Secrets references, storage, and Ingress transparent and educational.
- Helm is useful for installing and versioning a third-party controller with many interrelated resources.
- This is a deliberate hybrid approach, not a contradiction.

## Why MongoDB local PV?
- Avoid extra paid storage service and learn PV/PVC/StorageClass.
- Tradeoff: tied to worker node and disk; not HA; requires backup/restore.

## Why one backend replica?
- Socket.IO state is in process memory; multi-replica needs sticky sessions and/or shared adapter.
- Avoid scaling until architecture supports it.

## Why separate liveness and readiness?
- Backend HTTP health can remain 200 while DB is disconnected.
- Liveness checks process/server; readiness checks DB availability before routing traffic.

## Why no arbitrary NGINX resource limits yet?
- Measured usage and node capacity first.
- Requests are configured; a one-time snapshot is insufficient to choose safe limits.
- Limits can cause throttling or OOM kills if chosen poorly.

---

# 13. Exact operational commands already used / useful known checks

Commands below are reference checks. Claude must still explain commands when first presenting them to the user and specify the host.

## GitOps repository — Windows PowerShell

```powershell
cd "C:\Devops Main project\chatapp-gitops"
git status
git branch -vv
git remote -v
git pull --ff-only origin main
```

- `git status`: working tree and branch state.
- `git branch -vv`: local branch tracking and commit.
- `git remote -v`: configured remotes.
- `git pull --ff-only`: update only if a fast-forward is possible; avoids an implicit merge commit.

## Kubernetes control-plane

Use kubeconfig explicitly if required:
```bash
kubectl --kubeconfig=/etc/kubernetes/admin.conf get nodes -o wide
```

Common verification:
```bash
kubectl get pods -n chatapp -o wide
kubectl get svc -n chatapp
kubectl get endpoints -n chatapp
kubectl get ingressclass
kubectl describe ingress chatapp-ingress -n chatapp
kubectl get svc -n nginx-ingress
kubectl logs deployment/nginx-ingress-controller -n nginx-ingress --since=10m
kubectl get events -A --sort-by=.metadata.creationTimestamp
```

Note: `Endpoints` API is deprecated in Kubernetes v1.33+; use EndpointSlices for newer workflows where appropriate.

## Worker

Dynu:
```bash
systemctl status dynu-update.timer
systemctl list-timers dynu-update.timer
sudo journalctl -t dynu-ddns -n 20 --no-pager
```

Containerd metrics (use actual container ID from runtime):
```bash
sudo ctr -n k8s.io tasks metrics <container-id>
```

Node memory:
```bash
free -h
uptime
uptime -s
who -b
```

Containerd service/log inspection:
```bash
sudo systemctl status containerd
sudo journalctl -u containerd --since "2026-12-24 08:15:00" --until "2026-12-24 08:35:00" --no-pager
```

## Helm

Recorded reproducible F5 NGINX controller upgrade/install:
```bash
helm upgrade --install nginx-ingress oci://ghcr.io/nginx/charts/nginx-ingress \
  --version 2.9.2 \
  --namespace nginx-ingress \
  --create-namespace \
  --values nginx-ingress/values.yaml
```

## External connectivity

Public app URL:
`http://mychatapp.mywire.org:30080`

DNS:
```bash
dig +short mychatapp.mywire.org
```

HTTP check:
```bash
curl -I http://mychatapp.mywire.org:30080/
```

Never assume the recorded public IP is still current; resolve DNS and inspect EC2.

---

# 14. Important facts that must not be misrepresented

1. **Ingress controller:** F5 NGINX, not community ingress-nginx.
2. **Ingress class controller:** `nginx.org/ingress-controller`.
3. **Helm:** used for the third-party F5 controller; application workloads use native YAML.
4. **External URL:** HTTP `http://mychatapp.mywire.org:30080`; TLS is not configured.
5. **NodePort:** HTTP 30080, HTTPS service port NodePort 30443 (not proof of active TLS).
6. **WebSocket:** controller access logs explicitly showed HTTP 101 for `transport=websocket`; this is verified.
7. **API:** access logs showed successful API requests 200/201.
8. **Dynu:** updater installed and enabled; password is private and must never be requested.
9. **MongoDB:** local PV on worker, 5Gi, Retain, not a backup/HA design.
10. **Backend replicas:** one because Socket.IO is in memory.
11. **Metrics Server:** not installed; `kubectl top` previously failed with Metrics API unavailable.
12. **Controller resources:** requests 100m CPU / 128Mi memory; no limits selected.
13. **Restart cause:** same boot timestamp on both nodes supports coordinated reboot correlation; initiator/root cause unknown.
14. **Cloudinary:** not configured; profile image upload is deliberately skipped.
15. **Sonar coverage:** 80% coverage is not achieved or enforced.
16. **Current public IP:** dynamic; last known value is historical only.
17. **Project status:** Phase 8 complete; later phases are pending.
18. **Current repo state:** direct GitHub documentation commits were made after the user's last local clean status; local Windows checkout must pull.

---

# 15. Immediate next action

The GitHub documentation commits were made after the user's last Windows status check. First ask the user to synchronize their Windows working copy:

```powershell
cd "C:\Devops Main project\chatapp-gitops"
git pull --ff-only origin main
git status
```

Then continue the user's already agreed next phase: **Argo CD and GitOps reconciliation**.

Before installing Argo CD:
1. Confirm the Windows GitOps repo is synchronized and clean.
2. Pull latest GitOps repo on the control-plane.
3. Inspect current node resource capacity and EC2 instance types.
4. Check whether the user has already resized worker; prior context says a t3.large resize was considered but not confirmed.
5. Discuss resource and AWS cost impact before any resize or monitoring-stack installation.
6. Plan Argo CD installation and first sync carefully so it does not unexpectedly prune or replace working resources.
7. Teach one step at a time, explain each command, and wait for outputs.

---

# 16. How Claude should use this document

At the beginning of a new ChatApp DevOps session:
- Read this file completely.
- Read the current `PROJECT-STATUS.md` and `MANUAL-CHANGES.md`.
- Check the latest repository branch/commit and relevant manifests.
- Ask the user only for genuinely missing information that cannot be retrieved from GitHub or live cluster checks.
- Do not restart the project from Phase 1 or ask the user to repeat the infrastructure/app context.
- Resume from the next agreed step and maintain the user's hands-on learning style.
- When new work is completed, update this handoff and the concise status/manual documentation with verified facts and commit the changes only after inspecting current content.
- Add a dated entry for important new problems, diagnostics, decisions, and fixes. Keep secrets out.


## Progress update — 2026-12-25: Argo CD installation and Metrics Server

### Argo CD installed and trimmed
- Installed the official Argo CD v3.6.7 standard manifest into namespace `argocd` from the control-plane using:
  `kubectl apply -n argocd --server-side --force-conflicts -f https://raw.githubusercontent.com/argoproj/argo-cd/v3.6.7/manifests/install.yaml`
- All standard components initially became Ready. The four retained components are:
  - `argocd-application-controller` StatefulSet: 1/1
  - `argocd-redis` Deployment: 1/1
  - `argocd-repo-server` Deployment: 1/1
  - `argocd-server` Deployment: 1/1
- Scaled these optional deployments to zero (Deployments and Services remain present):
  - `argocd-dex-server`
  - `argocd-notifications-controller`
  - `argocd-applicationset-controller`
- This is a reversible resource-saving choice for the initial single-Application setup. Scale back up if SSO, notifications, or ApplicationSet functionality is needed. Do not imply those components were uninstalled.

### Metrics Server installed and verified
- Installed Metrics Server v0.9.2 from the official release manifest into `kube-system`:
  `kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/download/v0.9.2/components.yaml`
- Initial pod ran but was not Ready. Logs showed Kubelet serving certificate verification errors on both nodes: certificates lacked IP SANs for node InternalIPs `172.31.34.18` (worker) and `172.31.41.228` (control-plane).
- For this non-production lab cluster, appended `--kubelet-insecure-tls` to the Metrics Server Deployment container args using:
  `kubectl patch deployment metrics-server -n kube-system --type='json' -p='[{"op":"add","path":"/spec/template/spec/containers/0/args/-","value":"--kubelet-insecure-tls"}]'`
- This disables Kubelet serving-certificate identity verification for Metrics Server's Kubelet connections. HTTPS remains in use, but the Kubelet identity is not verified. It is a lab workaround, not a production-grade TLS configuration. Production remediation is to issue properly signed Kubelet serving certificates with correct SANs and configure trust.
- Metrics API now works. Verified:
  `kubectl top nodes` returned:
  - control-plane: 150m CPU (7%), 2330Mi memory (62%)
  - worker: 186m CPU (9%), 1216Mi memory (32%)
- `kubectl top pods -A` succeeded. Notable measured usage at that instant:
  - kube-apiserver: 781Mi
  - MongoDB: 130Mi
  - Calico node pods: 114Mi and 117Mi
  - backend: 56Mi
  - Argo CD controller: 25Mi, repo-server: 19Mi, server: 23Mi, Redis: 5Mi
  - Metrics Server: 13Mi
- These are point-in-time measurements, not resource guarantees. Control-plane memory at 62% is a meaningful constraint; monitor before adding Prometheus/Grafana or increasing workload.
- Note the control-plane pod usage is substantial (especially kube-apiserver). Avoid assuming worker memory figures describe the control-plane.

### Current next steps / cautions
- Metrics Server is a resource-metrics API add-on, not a full monitoring stack. Prometheus/Grafana remain separate future work.
- Next, verify Metrics Server rollout/pod health and capture fresh `kubectl top nodes`, then inspect actual Argo CD Service exposure and decide a safe dashboard access method through the existing F5 NGINX Ingress Controller. Do not expose the Argo CD dashboard publicly without authentication/TLS/security consideration.
- Continue with the planned single Argo CD Application for the GitOps repo. Preserve manually created Kubernetes Secrets; do not let Argo CD prune them. Root-path directory exclusions must keep `nginx-ingress/` (Helm values) and future `argocd/` configuration out of the application's recursive manifest scan.
- No EC2 resize decision has been made. Reassess resource headroom before adding monitoring components.


## Progress update — 2026-12-25: F5 NGINX Ingress integration for Argo CD and verified public routing

> This entry supersedes older statements above that Argo CD was not yet installed, that the Ingress work was pending, or that Argo CD exposure had not been decided. The historical notes are retained to preserve the project journey.

### Goal and design decision
- The user wanted Argo CD accessible similarly to Jenkins and SonarQube, without provisioning an AWS Load Balancer or paying for Route 53.
- Chosen design: serve ChatApp and Argo CD on the same hostname and existing F5 NGINX NodePort, using path-based routing:
  - ChatApp: `http://mychatapp.mywire.org:30080/`
  - Argo CD: `http://mychatapp.mywire.org:30080/argocd/`
- This reuses the existing public HTTP NodePort 30080 and avoids another public endpoint.
- Important: external browser-to-Ingress traffic is still HTTP and is NOT production-secure. The fact that Argo CD's upstream Service is accessed over HTTPS does not encrypt the external client connection. TLS, redirect, and access restrictions remain hardening work.

### F5 NGINX controller scope and version
- Controller is F5 NGINX Ingress Controller, not community ingress-nginx.
- Helm release: `nginx-ingress`; namespace: `nginx-ingress`.
- OCI chart: `oci://ghcr.io/nginx/charts/nginx-ingress`; chart version `2.9.2`; controller/app version observed `5.8.2`.
- Helm values file: `nginx-ingress/values.yaml`.
- The controller was originally scoped to the `chatapp` namespace. The values were changed to:
  `controller.watchNamespace: "chatapp,argocd"`
- The user committed and pushed the values change; control-plane pulled it and ran:
  ```bash
  helm upgrade nginx-ingress oci://ghcr.io/nginx/charts/nginx-ingress \
    --version 2.9.2 \
    --namespace nginx-ingress \
    --values ~/chatapp-gitops/nginx-ingress/values.yaml
  ```
- Helm upgrade succeeded (revision 2). Deployment args verified:
  - `-ingress-class=chatapp-nginx`
  - `-watch-namespace=chatapp,argocd`
- Controller Pod was observed Ready (1/1) after the upgrade.
- F5-specific annotations use the `nginx.org/` prefix. Do not substitute community ingress-nginx annotations.

### Argo CD server base path
- Argo CD v3.6.7 was installed in namespace `argocd` using the official install manifest (see preceding progress entry).
- The `argocd-server` Service is ClusterIP; its Service ports 80 and 443 both target container port 8080. Argo CD server TLS is enabled by default; the Ingress uses the Service's HTTPS port 443 for upstream communication.
- Created and applied `argocd/argocd-cmd-params-cm.yaml` with ConfigMap:
  - name: `argocd-cmd-params-cm`
  - namespace: `argocd`
  - `server.basehref: "/argocd"`
  - `server.rootpath: "/argocd"`
  - standard Argo CD labels `app.kubernetes.io/name` and `app.kubernetes.io/part-of`.
- After applying the ConfigMap, explicitly restarted the server:
  `kubectl rollout restart deployment argocd-server -n argocd`
- Verified the new server Pod became Ready and its environment contained:
  - `ARGOCD_SERVER_BASEHREF=/argocd`
  - `ARGOCD_SERVER_ROOTPATH=/argocd`
- No path rewrite is intended: Argo CD itself is configured to serve under `/argocd`.

### F5 NGINX Mergeable Ingress architecture
- F5 NGINX requires a single master Ingress to own a hostname, with minion Ingress resources supplying paths. A second ordinary Ingress using the same hostname was rejected with `All hosts are taken by other resources`.
- Implemented the F5 Mergeable Ingress pattern across namespaces:
  1. Master: `ingress/chatapp-master.yaml`, resource `chatapp/chatapp-master`, annotation `nginx.org/mergeable-ingress-type: "master"`, host `mychatapp.mywire.org`, class `chatapp-nginx`.
  2. ChatApp minion: `ingress/chatapp-ingress.yaml`, resource `chatapp/chatapp-ingress`, annotation `nginx.org/mergeable-ingress-type: "minion"`.
  3. Argo CD minion: `argocd/argocd-ingress.yaml`, resource `argocd/argocd-ingress`, annotation `nginx.org/mergeable-ingress-type: "minion"`.
- Master and both minions use host `mychatapp.mywire.org` and IngressClass `chatapp-nginx`.
- The master has the hostname and no application paths. Minions contain the path routing. Cross-namespace master/minion composition is supported by the installed F5 controller configuration and its watched namespaces.
- ChatApp minion retains these routes:
  - `/api` -> Service `chatapp-backend`, port 5001.
  - `/socket.io` -> Service `chatapp-backend`, port 5001.
  - `/` -> Service `chatapp-frontend`, port 80.
- ChatApp minion retains F5 annotations:
  - `nginx.org/proxy-read-timeout: "3600s"`
  - `nginx.org/proxy-send-timeout: "3600s"`
  - `nginx.org/websocket-services: "chatapp-backend"`
- Argo CD minion routes:
  - `/argocd` (Prefix) -> Service `argocd-server`, port 443.
  - annotation `nginx.org/ssl-services: "argocd-server"` to use HTTPS to the Argo CD upstream.
- Earlier warning events included `NoIngressMasterFound` while the master had not yet been accepted and `All hosts are taken by other resources` from the initial non-mergeable attempts. Later controller logs/events showed `AddedOrUpdated` for the master and both minions. Treat earlier warning events as historical; inspect current events/logs if routing regresses.
- The user committed and pushed the three Ingress manifests and pulled/applied them on the control-plane.

### Verified public routing — user supplied actual command output
On 2026-12-25, from Kubernetes control-plane EC2, the user ran:

```bash
curl -I http://mychatapp.mywire.org:30080/
```
Result: `HTTP/1.1 200 OK`, Server `nginx/1.31.11`, `Content-Type: text/html`. This confirms the ChatApp frontend root path is served through the public Ingress route.

```bash
curl -I http://mychatapp.mywire.org:30080/argocd/
```
Result: `HTTP/1.1 200 OK`, `Content-Type: text/html; charset=utf-8`, with Argo CD response headers including `X-Frame-Options: sameorigin`, `X-Robots-Tag: noindex, nofollow`, and `Content-Security-Policy: frame-ancestors 'self'`. This confirms the Argo CD subpath responds successfully through the same hostname and NodePort.

```bash
curl -I http://mychatapp.mywire.org:30080/argocd
```
Result: `HTTP/1.1 307 Temporary Redirect`, `Location: /argocd/`. This is expected canonicalization to the trailing-slash base path, not a failure.

**Verified URLs:**
- ChatApp: `http://mychatapp.mywire.org:30080/`
- Argo CD: `http://mychatapp.mywire.org:30080/argocd/`

These are verified from curl HEAD responses on the control-plane. The Argo CD page response is confirmed; do not overstate that an authenticated browser login/session has been independently tested unless the user confirms it.

### Important security and operational caveats
- Public traffic is currently plain HTTP on TCP NodePort 30080. Do not use real/sensitive credentials over this endpoint until TLS is configured.
- NodePort 30443 existing in the controller Service does not itself mean a valid external TLS certificate or HTTPS Ingress listener is configured.
- Argo CD upstream uses Service port 443 with F5 `nginx.org/ssl-services`; this is upstream encryption only.
- Argo CD initial admin Secret exists from installation. Never ask the user to paste its password. Retrieve it locally only when needed and advise changing it after initial login.
- Restrict dashboard exposure and admin access as part of hardening. Do not assume the dashboard should remain open to the whole Internet.
- Do not create an AWS Load Balancer, Route 53 record, or paid DNS/certificate service without discussing cost and alternatives first.

### Current confirmed Argo CD components and resource-saving settings
- Namespace: `argocd`.
- Argo CD version: `v3.6.7`.
- Retained active components: application-controller StatefulSet 1/1, Redis Deployment 1/1, repo-server Deployment 1/1, server Deployment 1/1.
- Optional Deployments `argocd-dex-server`, `argocd-notifications-controller`, and `argocd-applicationset-controller` are scaled to zero (not uninstalled).
- Current server Pod after base-path restart was observed Ready 1/1.
- Metrics Server v0.9.2 is installed and working (see preceding progress entry); the old general statement in the historical section that Metrics Server was absent is superseded.
- Control-plane memory usage previously measured 62% at a point in time. Continue checking live node/pod metrics before adding resource-heavy services.

### Next project steps — current state
1. Synchronize the user's Windows GitOps checkout after the latest GitHub commit(s):
   ```powershell
   cd "C:\\Devops Main project\\chatapp-gitops"
   git pull --ff-only origin main
   git status
   ```
   Also pull on control-plane before the next manifest deployment if its checkout is behind.
2. Confirm the latest repository files and cluster resources. Do not assume local copies or cluster state have synchronized just because GitHub was updated.
3. Continue the agreed Argo CD GitOps phase:
   - Connect Argo CD to `Abusufiyan01/chatapp-gitops`.
   - Define the correct Application source path(s) and destination namespace/cluster.
   - Avoid recursively applying third-party Helm values directories as Kubernetes manifests.
   - Keep manually created Secrets out of Git and ensure Argo CD does not prune them.
   - Begin with safe/manual sync and inspect diff/resource ownership before enabling automated sync, prune, or self-heal.
   - Demonstrate a harmless Git change, Argo CD detects it, and the cluster converges.
4. Later configure external TLS, HTTP-to-HTTPS redirect, and access restrictions before calling public dashboard access production-ready.
5. Continue one step at a time; explain each command the first time and wait for the user's output.


## Progress update — 2026-12-25: Security review of Argo CD exposure and Application design decisions

> This section supersedes the earlier 2026-12-25 entry's temporary public-access design as the intended long-term design. The public route was successfully tested, but the user has now selected private-only Argo CD administration. The route-removal steps below are pending and must not be described as complete until verified.

### Review of Claude's recommendations — confirmed and corrected details

**Correct: public Argo CD over HTTP is an unacceptable default for this lab.**
- The public Argo CD route currently uses `http://mychatapp.mywire.org:30080/argocd/`.
- The AWS security-group documentation records TCP 30080 as broadly open for the public ChatApp demo. Thus the Argo CD path shares a public listener.
- Browser-to-Ingress traffic is plain HTTP. The F5 annotation `nginx.org/ssl-services: "argocd-server"` only configures HTTPS from NGINX to the Argo CD Service; it does not encrypt the browser-to-Ingress leg.
- Argo CD has powerful deployment permissions. The chosen design is private UI access, not restricted-public access.

**Chosen private access pattern:**
- On the Kubernetes control-plane, run a port-forward bound only to loopback:
  `kubectl port-forward -n argocd --address 127.0.0.1 svc/argocd-server 8080:443`
- From Windows, establish an SSH local tunnel to the control-plane, forwarding a local port to the control-plane's `127.0.0.1:8080`.
- Browse locally through the tunnel using HTTPS at `https://127.0.0.1:8080/argocd/` while the current `/argocd` basehref/rootpath settings remain in place. If those settings are later reset to the default root path, use `/` instead. Confirm the actual SSH username, host/IP, key path, local port availability, and certificate behavior at implementation time; never request or record private-key contents.
- Keep the ChatApp public HTTP route on NodePort 30080. Removing Argo CD Ingress does not require closing 30080 because ChatApp still uses it.
- The Argo CD Ingress resource `argocd/argocd-ingress.yaml` and live `argocd/argocd-ingress` were still present at the time this decision was documented. Remove the manifest from Git, apply the deletion, and verify both the Kubernetes resource and public URL before claiming Argo CD is private.
- After route removal, consider changing F5 `controller.watchNamespace` from `chatapp,argocd` back to `chatapp`. This is cleanup, not necessary for port-forward access.
- SSH TCP 22 is documented as temporarily open to `0.0.0.0/0`; restrict it to trusted source IPs or a controlled access path when practical.

**Correct: log in once and rotate the initial admin password.**
- Retrieve the initial password locally from Secret `argocd-initial-admin-secret` in namespace `argocd`; do not paste it into chat, Git, screenshots, or documentation.
- Use the private tunnel for the first login, then change the admin password immediately.
- Never ask the user to reveal the password.

**Correct: Application source selection must be narrow.**
- Do not point a recursive Argo CD directory Application at the GitOps repository root. The root contains non-workload material including `nginx-ingress/values.yaml`, Argo CD's own configuration, and the Argo CD Ingress manifest. A root scan risks trying to apply non-manifest content or having Argo CD manage its own access configuration.
- The file `argocd/application.yaml` did not exist in the GitHub repository when checked on 2026-12-25.
- The first Application should include only deliberately selected ChatApp workload manifest paths/files. Validate the exact include/exclude patterns against the current tree before writing the Application.
- Keep Secrets manually created in the cluster and their values out of Git. With `prune: false`, Argo CD should not delete resources simply because they are absent from Git; still inspect resource tracking and ensure the Application does not claim ownership of the existing Secrets.
- Keep the static MongoDB PV and StorageClass outside the first Application: they are cluster-scoped infrastructure, and the PV has `Retain` semantics and node-local data dependency. Decide separately whether the namespaced PVC should remain manually managed or be included; do not assume it is safe to prune.
- The destination namespace field is a default for namespaced manifests that omit `metadata.namespace`; it does not override explicit namespaces in the existing manifests. Cluster-scoped resources have no destination namespace and require project permission if included.
- Start with manual sync, no prune, and no self-heal. Inspect the complete diff before the first sync. Do not turn on automated sync until resource ownership, storage, and Secret behavior are understood.

### Jenkins/SonarQube private-access claim — correction
- Claude's message states that Jenkins and SonarQube were given private access through SSH tunnels. That specific fact is not confirmed by the current GitOps documentation and the retrieved project context. Do not record it as established until their actual access configuration is checked.
- This does not weaken the Argo CD decision: its own risk assessment independently supports private-only access.

### Immediate execution order
1. Pull the latest GitOps main branch on Windows and control-plane; inspect working-tree status before changes.
2. Delete `argocd/argocd-ingress.yaml` from Git and apply the deletion on the control-plane; verify the live Ingress is gone and the public `/argocd/` route no longer serves Argo CD.
3. Set up and test control-plane loopback port-forward plus Windows SSH local tunnel.
4. Retrieve the initial admin password locally, log in privately, and rotate it.
5. Write `argocd/application.yaml` with narrow source selection, correct destination, manual sync, `prune: false`, and no self-heal.
6. Apply the Application and inspect its diff/OutOfSync causes before any sync. Explain API defaults and server-populated fields only when supported by the actual diff.
7. Keep documentation current after each verified step; never mark pending tasks complete prematurely.

---

# Authoritative update — 2026-12-26: Documentation boundaries and administrative access policy

This section records the user's latest explicit decisions. Where older sections in this handoff describe private-only Argo CD access, SSH tunnels, or a different administrative access plan, **this 2026-12-26 decision supersedes those earlier plans**. Preserve the historical record, but use this section as the current intended policy.

## A. Confirmed administrative access policy

The user has made a final project decision for the current learning/demo environment:

| Service | Normal project work (about 3–4 hours/day while EC2 is running) | Interview/demo |
|---|---|---|
| ChatApp | Publicly accessible | Publicly accessible |
| Jenkins | Open to everyone at the network/security-group level | Restrict inbound web access to the user's current public IP with a `/32` source |
| SonarQube | Open to everyone at the network/security-group level | Restrict inbound web access to the user's current public IP with a `/32` source |
| Argo CD | Open to everyone at the network/security-group level | Restrict inbound web access to the user's current public IP with a `/32` source |

Additional context and constraints:
- The user connects through a mobile hotspot and their public IP changes frequently. A permanent IP allowlist is therefore inconvenient during normal learning sessions.
- The user expects to update AWS Security Group inbound source CIDRs when preparing for an interview. They believe the change can be made quickly; do not promise an exact one-minute completion time.
- The relevant EC2 instances are normally started for approximately 3–4 hours of project work per day and stopped for the remaining time to control cost. This reduces the period of exposure but does **not** make a publicly reachable administrative service safe while the instance is running.
- The user explicitly accepts the risk trade-off for this temporary learning environment and has chosen this policy. Do not repeatedly reopen the decision or silently replace it with SSH-tunnel-only/private-only access.
- Keep authentication enabled and credentials strong. Do not disable login authentication. Prefer HTTPS for browser access; however, do not claim HTTPS is configured until certificates, listener configuration, and browser access have actually been verified.
- Public access to Jenkins, SonarQube, and Argo CD is the user's chosen temporary lab policy, **not a production security recommendation**. Explain this distinction accurately in interview preparation. For production, recommend private access or tightly controlled identity/network access, TLS, least privilege, and hardened management endpoints.
- Never put passwords, tokens, private keys, certificate private keys, or Kubernetes Secret values in either repository's Markdown files.

## B. Implementation state must be verified separately

This is a policy decision, not evidence that the network configuration has already been changed.

At the time of this update:
- Do not assume Argo CD's public Ingress was removed. Earlier project notes say the public F5 NGINX Mergeable Ingress route `/argocd/` was present and verified over the shared HTTP NodePort. Check the live Kubernetes Ingress, controller configuration, and external route before making changes.
- Do not assume Jenkins or SonarQube public access rules, Docker host bindings, URLs, or TLS configuration. Their access audit was still pending verification in the recorded notes.
- Do not remove the Argo CD Ingress or build an SSH-tunnel-only replacement based on the superseded private-only plan. First inspect the current live and Git state, then implement the user's chosen public-access policy deliberately.
- Keep the public ChatApp route working while adjusting administrative routes. Do not close a shared NodePort if that would also interrupt ChatApp.
- When preparing for an interview, identify the actual current public IP from the user's active connection and apply it as a single-host CIDR (`x.x.x.x/32`) to the relevant administrative web-port rules. Verify each service from the user's browser after the change. Do not record their personal public IP in public documentation.
- After the interview, the user may restore the normal working policy. Recommend limiting public exposure to the actual working window and stopping the EC2 instances when finished, as the user already intends.

## C. Public documentation versus internal Claude/learning notes — keep them distinct

The two GitHub repositories are public portfolio material intended for recruiters and interviewers. Their Markdown files must be accurate, professional, concise, and useful to someone evaluating the project. Do not turn public READMEs into personal learning diaries or Claude prompts.

Maintain these separate responsibilities:

### Application repository — `Abusufiyan01/full-stack_chatApp`
Public-facing documentation should explain the application and the DevOps implementation that belongs to this repository:
- Application purpose, architecture, and technologies.
- Dockerfiles, Docker Compose, Nginx frontend proxy, and local run instructions.
- Jenkins CI pipeline, SonarQube analysis/Quality Gate, Trivy scanning, and image publishing, to the extent verified.
- Configuration examples, safe setup instructions, known application/deployment limitations, and links to the GitOps repository.
- Do not duplicate the full Kubernetes deployment manual or detailed AWS/Kubernetes operational diary here. Link to the GitOps repository for deployment manifests and cluster-specific material.

### GitOps repository — `Abusufiyan01/chatapp-gitops`
Public-facing documentation should explain Kubernetes deployment and operations:
- Kubernetes architecture and workload responsibilities.
- Namespace, Deployments, Services, ConfigMaps, Secret examples (never real values), MongoDB persistence, F5 NGINX Ingress, and Argo CD/GitOps design as they are actually implemented.
- Deployment prerequisites, safe deployment/verification steps, storage and backup limitations, and links back to the application/CI repository.
- Keep the GitOps README focused on using and understanding this repository. Do not duplicate the application repository's full Docker/Compose/Jenkins tutorial.
- Keep `PROJECT-STATUS.md` as a concise, factual milestone/roadmap summary if it remains useful to public readers.
- Treat `MANUAL-CHANGES.md` as an infrastructure/Terraform-reconciliation record. Keep it factual and avoid personal instructions, secrets, personal IP addresses, or unnecessary private operational details. Review whether it should remain public or be retired after Terraform and the final infrastructure audit.

### Claude-only continuity file
- `CLAUDE-PROJECT-HANDOFF.md` is an internal continuity/working document for Claude and the user's learning process. It is **not intended as a public portfolio document** and should not be linked from public-facing READMEs or presented as project documentation to interviewers.
- It may contain detailed learning preferences, chronological troubleshooting context, temporary decisions, and pending work that do not belong in the public project narrative.
- Keep it updated while the project is in progress so future Claude sessions can continue without making the user repeat context.
- Once the project is genuinely complete and the final public documentation has been reviewed, the user intends to remove the internal Markdown files created primarily for their own/Claude's understanding. At final cleanup, review and propose removal of `CLAUDE-PROJECT-HANDOFF.md` and other clearly internal-only learning/working notes. Do not delete them early.
- Do **not** indiscriminately delete every Markdown file. Preserve useful public documentation such as the application `README.md`, GitOps `README.md`, and any concise public project overview/status document that adds genuine portfolio value. Decide the fate of `MANUAL-CHANGES.md` at the final audit based on whether its infrastructure record is still needed.
- Before final cleanup, move any durable, verified architecture facts and useful operational instructions into the appropriate public README/runbook, remove private/personal details, verify links, and only then remove internal-only files with the user's agreed final cleanup step.

## D. Documentation workflow for future changes

1. Decide which repository owns the information before editing a Markdown file.
2. Update the application repository only for application/CI/containerization topics; update the GitOps repository only for Kubernetes/GitOps/infrastructure deployment topics.
3. Keep cross-repository descriptions consistent, but use concise summaries and links rather than copying the same long explanation into both repositories.
4. Keep Claude-only continuity notes separate from public documentation. Never copy personal learning preferences or internal prompts into public README files.
5. Clearly label a design as planned, selected, implemented, or verified. A selected policy is not proof of implementation.
6. Fetch the latest file content and blob SHA before using the GitHub integration to update a file. Confirm the resulting commit, then remind the user to synchronize their Windows checkout. Never force-push or overwrite unrelated changes.



## Progress update — 2026-12-26: Dedicated Argo CD NodePort selected for Security Group IP restriction

The user clarified that Argo CD should be restricted using an AWS Security Group source-IP rule, independently of the public ChatApp listener. The selected design uses a dedicated Kubernetes NodePort rather than an F5 path-based policy.

### Design
- ChatApp remains on the F5 NGINX NodePort TCP 30080, publicly reachable as before.
- Argo CD receives a separate Service named `argocd-server-nodeport` in namespace `argocd`.
- The new Service selects the existing Argo CD server Pods and maps Service port TCP 443 to targetPort 8080, with fixed NodePort TCP 30444.
- Intended Argo CD access is directly through the worker EC2 public IP at `https://<WORKER-PUBLIC-IP>:30444/argocd/`. The existing Argo CD basehref/rootpath values remain `/argocd`.
- AWS Security Group `k8s-nodes-sg` must allow TCP 30444 only from the user's current PC public IP as a single-host `/32`. Do not open 30444 to `0.0.0.0/0`.
- Remove the old Argo CD F5 Ingress route so the public ChatApp listener on TCP 30080 cannot be used to bypass the dedicated Security Group rule.
- Keep the existing ClusterIP Service `argocd-server` unchanged; the new NodePort Service is an additional frontend to the same Pods.
- This is a lab/demo access design, not a production substitute for private networking, trusted TLS certificates, and hardened administrative access.

### GitHub changes made directly
- Added `argocd/argocd-nodeport.yaml` with the Service described above. Creation commit: `e0821d1fff18e16b5f0891fdad70dfef0aceb287`.
- Deleted `argocd/argocd-ingress.yaml` from Git to remove the public /argocd route through shared NodePort 30080. Deletion commit: `c2b516a3db4f03e3041877743f7c8c1f303b94a0`.
- Kept `argocd/argocd-cmd-params-cm.yaml`; it sets Argo CD basehref/rootpath to `/argocd`, which is still needed for the planned direct URL path.
- The existing public F5 master Ingress remains for ChatApp. Do not remove it or close TCP 30080.

### Not yet implemented or verified
- The GitHub manifest changes have not yet been pulled/applied on the control-plane.
- The live Kubernetes Argo CD Ingress may still exist until the deleted manifest is pulled and the live Ingress is explicitly deleted/verified.
- The new NodePort Service has not yet been applied or tested.
- AWS Security Group TCP 30444 has not yet been added. Obtain/confirm the user's current public IP at implementation time and add only that IP `/32`.
- Verify direct HTTPS access, browser certificate behavior, and that public `http://mychatapp.mywire.org:30080/argocd/` no longer serves Argo CD.
- Do not claim Argo CD is IP-restricted until the AWS rule and both positive/negative access tests are verified.


## Progress update — 2026-12-26: User selected direct NodePort architecture; GitOps repository updated

The user explicitly chose to remove F5 NGINX Ingress and return to direct Kubernetes NodePort access. The assistant performed the GitHub repository edits directly so the user only needs to pull the updated repository on Windows and then on the control-plane when ready. Do not ask the user to manually edit these files.

### Why this change was selected

ChatApp was initially accessible through a direct NodePort before F5 NGINX was introduced. The F5 master/minion architecture was later added to provide hostname/path-based routing through one shared listener. The user now prefers the simpler direct NodePort architecture. The frontend's own Nginx reverse proxy still handles API and Socket.IO paths internally; Kubernetes Ingress is not needed for that.

### Target architecture

| Component | Service | Type / exposure |
|---|---|---|
| ChatApp frontend | `chatapp-frontend` | NodePort TCP 30080 (Service port 80 → targetPort 80) |
| ChatApp backend | `chatapp-backend` | ClusterIP TCP 5001 |
| MongoDB | `mongo` | ClusterIP TCP 27017 |
| Argo CD | `argocd-server-nodeport` | NodePort TCP 30444 (Service port 443 → targetPort 8080) |

- ChatApp remains public at `http://mychatapp.mywire.org:30080`; Dynu continues to point the hostname at the worker's current public IPv4.
- Frontend Nginx inside the frontend container proxies `/api` and `/socket.io` to `chatapp-backend:5001`.
- Argo CD is accessed independently at `https://<WORKER-PUBLIC-IP>:30444/argocd/`; keep AWS SG TCP 30444 restricted to the administrator's current public IP `/32`.
- Keep AWS SG TCP 30080 open for the public ChatApp demo.
- TLS behavior on the direct Argo CD NodePort is not yet verified; do not claim a browser-trusted certificate.

### GitHub edits completed and confirmed

1. Updated `frontend/service.yaml` to `type: NodePort` and `nodePort: 30080`. Commit: `21af59681ce5966ac8cc6c71de90803fa7b2d035`.
2. Deleted `ingress/chatapp-master.yaml`. Commit: `2c7c4581d7fdbdc88bffb535e6456983d6fff675`.
3. Deleted `ingress/chatapp-ingress.yaml`. Commit: `b6e1a47fada16932444f38908e0d42f1120ddfe6`.
4. Deleted `nginx-ingress/values.yaml`. Commit: `351c7cc2cc027471ef5a34f6ae333af63d4abe92`.
5. Kept `argocd/argocd-nodeport.yaml` (NodePort 30444). No changes were made to the Argo CD basehref/rootpath ConfigMap.
6. Updated `README.md`, `PROJECT-STATUS.md`, and `MANUAL-CHANGES.md` to document the direct NodePort target and distinguish historical F5 work from the pending live cutover.
7. This handoff update is being appended to preserve the decision and exact pending work.

### Critical live-cluster sequencing — NOT YET DONE

The GitHub changes above do not change Kubernetes resources. F5 currently owns NodePort TCP 30080 through its controller Service. A frontend Service cannot claim the same NodePort until F5's Service releases it.

After the user pulls the latest changes:
1. On control-plane, inspect and record live state: frontend Service, frontend Endpoints, all Ingresses in `chatapp` and `argocd`, F5 Service/Pods, Helm release list, and app health.
2. Delete live ChatApp Ingress resources and any remaining Argo CD Ingress (the old Argo CD manifest had already been removed from Git in an earlier commit, but live state must still be inspected).
3. Uninstall the F5 Helm release `nginx-ingress` from namespace `nginx-ingress`, which removes its NodePort Service and releases TCP 30080. Verify release/controller resources are gone. Do not delete unrelated namespaces or cluster networking components.
4. Apply the updated `frontend/service.yaml` to claim NodePort 30080. Verify Service type/port, endpoints, and that frontend Pods remain Ready.
5. Test ChatApp externally at `http://mychatapp.mywire.org:30080`, then test login/API and real-time Socket.IO. The frontend container's Nginx handles API and WebSocket proxying.
6. Apply `argocd/argocd-nodeport.yaml` if it is not already live. Verify its endpoints and NodePort 30444.
7. In AWS Console, allow TCP 30444 only from the user's current public IPv4 `/32`; retain TCP 30080 broad for ChatApp. Never assume an earlier client IP is still current.
8. Test Argo CD direct URL, TLS/certificate behavior, and ensure the old `:30080/argocd/` route no longer serves Argo CD.
9. Update GitHub documentation again with verified live cutover results, fetching the latest file and SHA before each update.

### Teaching / workflow note

The user objected to being asked to perform routine repository preparation steps that the assistant can do directly. For GitHub-backed edits, perform the work through the connected GitHub integration and ask the user only for the actual local pull or actions requiring their AWS console / live machine access. Avoid asking them to manually edit YAML or repeat repository work already completed by the assistant.


## Authoritative architecture correction — 2026-12-26: ChatApp-only Ingress; Argo CD remains NodePort

This is the user's latest explicit decision and supersedes the direct-NodePort architecture section immediately above. Preserve that previous section as historical decision context, but use this correction as the current target.

### User's required final routing

The user wants Kubernetes Ingress **only for ChatApp**, with path-based routing:

| Host/path | Destination Service |
|---|---|
| `mychatapp.mywire.org/` | `chatapp-frontend:80` |
| `mychatapp.mywire.org/api` | `chatapp-backend:5001` |
| `mychatapp.mywire.org/socket.io` | `chatapp-backend:5001` |

- Keep F5 NGINX Ingress Controller (not community ingress-nginx).
- Keep the F5 Mergeable Ingress master and ChatApp minion in namespace `chatapp`.
- Master owns hostname `mychatapp.mywire.org`; minion declares the three paths.
- Preserve annotations `nginx.org/proxy-read-timeout: "3600s"`, `nginx.org/proxy-send-timeout: "3600s"`, and `nginx.org/websocket-services: "chatapp-backend"`.
- The controller's HTTP NodePort is TCP `30080`; public ChatApp URL remains `http://mychatapp.mywire.org:30080`.
- Frontend and backend Services are ClusterIP; frontend container NGINX continues its own proxy role as previously configured, but external Kubernetes path routing is handled by F5 NGINX Ingress.
- Narrow controller `watchNamespace` to `chatapp`; Argo CD is not watched or routed by this controller.

### Argo CD exposure remains separate

- Keep `argocd/argocd-nodeport.yaml`, Service `argocd-server-nodeport`, NodePort TCP `30444`.
- Do not restore `argocd/argocd-ingress.yaml`.
- Intended direct URL remains `https://<WORKER-PUBLIC-IP>:30444/argocd/`; TLS/certificate behavior still requires live verification.
- AWS SG TCP 30080 remains public for ChatApp; TCP 30444 should be restricted to the administrator's current public IPv4 `/32` according to the user's previously confirmed policy.

### GitHub edits made and confirmed on 2026-12-26

1. Changed `frontend/service.yaml` back to ClusterIP. Commit: `7e6d8c8526033817fa2d1cc25ac2f0bb3a06d131`.
2. Restored `ingress/chatapp-master.yaml` with F5 Mergeable master annotation. Commit: `e6cb48527b825535ecbc5239c5eb5aed9bca7eb6`.
3. Restored `ingress/chatapp-ingress.yaml` with `/`, `/api`, `/socket.io` routes plus WebSocket and timeout annotations. Commit: `e03b4b8b0f698649b70f5a4b3b4180a0d0d82394`.
4. Restored `nginx-ingress/values.yaml` with chart controller configuration, NodePort 30080/30443, `externalTrafficPolicy: Local`, and `watchNamespace: "chatapp"`. Commit: `d2d88e05f31b42edb81421b2a79a2ef2f5714d17`.
5. Updated `README.md` to document ChatApp-only path routing and separate Argo CD NodePort. Commit: `de10dcfd7e8d8b9b8abe5f633fcced9a5816e6fa`.
6. Updated `PROJECT-STATUS.md` with this selected target and explicit live-cluster verification requirements. Commit: `44a402873df20df9857326083937260af53b6540`.
7. This handoff correction is being appended now; confirm its commit result before claiming completion.

### Not yet applied to the live cluster

GitHub changes do not alter live Kubernetes resources. After user pulls:
1. Inspect live Helm release, controller Service/Pods, IngressClass, all ChatApp/Argo CD Ingresses, frontend Service type, and current application health.
2. If the F5 release still exists, compare current Helm values with the restored repository values and run a controlled Helm upgrade using `nginx-ingress/values.yaml`; do not blindly uninstall/reinstall.
3. Apply `ingress/chatapp-master.yaml` and `ingress/chatapp-ingress.yaml`.
4. Ensure `chatapp-frontend` is ClusterIP and backend/MongoDB remain ClusterIP.
5. Verify F5 controller reports the Ingress resources accepted, and verify root, API, and Socket.IO paths. For Socket.IO confirm HTTP 101 WebSocket upgrade in controller logs/browser.
6. Ensure no Argo CD Ingress exists; apply/check `argocd-server-nodeport` on 30444 separately.
7. Verify AWS Security Group rules and Argo CD direct access separately. Never claim these live steps are complete from GitHub commits alone.

The user asked the assistant to perform repository edits directly and then let them pull. Do not ask them to manually recreate YAML or do routine GitHub editing.


## Verified live implementation update — 2026-12-26: ChatApp-only F5 Ingress and independent Argo CD NodePort

This section is the latest live-state record and supersedes the earlier “live-cluster status / not yet applied” statements in the preceding architecture correction. The preceding direct-NodePort and private-tunnel sections are retained as historical decision changes; the user's latest explicit architecture is ChatApp-only F5 Ingress plus separate Argo CD NodePort.

### Final architecture selected and now applied

**ChatApp**
- F5 NGINX Ingress Controller remains installed; it is the F5 NGINX Ingress Controller, not community ingress-nginx.
- Helm release: `nginx-ingress`, namespace `nginx-ingress`, chart `nginx-ingress-2.9.2`, controller version `5.8.2`.
- Controller Service is NodePort: HTTP Service port 80 → NodePort TCP `30080`; HTTPS Service port 443 → NodePort TCP `30443`.
- `externalTrafficPolicy: Local` is retained.
- Controller now watches only namespace `chatapp` (`watchNamespace: "chatapp"`).
- F5 Mergeable Ingress resources in namespace `chatapp`:
  - master: `chatapp-master`, host `mychatapp.mywire.org`
  - minion: `chatapp-ingress`
  - `/` → `chatapp-frontend:80`
  - `/api` → `chatapp-backend:5001`
  - `/socket.io` → `chatapp-backend:5001`
  - Minion retains `nginx.org/websocket-services: chatapp-backend` and 3600-second proxy read/send timeouts.
- Frontend and backend Services remain ClusterIP; MongoDB remains ClusterIP.
- Public ChatApp URL remains `http://mychatapp.mywire.org:30080`.

**Argo CD**
- Argo CD is not exposed through F5 Ingress and is not in the controller's watched namespace.
- Live Service `argocd-server-nodeport` in namespace `argocd` is NodePort TCP `30444`, Service port 443 → targetPort 8080.
- Argo CD base path remains `/argocd/`.
- Intended direct URL: `https://<WORKER-PUBLIC-IP>:30444/argocd/`.
- No `argocd-ingress` remains in the live cluster.
- Browser access to the public IP and login page was confirmed by the user on 2026-12-26. Browser displayed “Not secure”; HTTPS is responding, but a publicly trusted certificate matching the IP/hostname has not been configured or verified.
- AWS Security Group TCP 30444 rule/source was not shown in the supplied evidence. Do not claim its source range is confirmed. Check the actual `k8s-nodes-sg` inbound rules. User's agreed operational policy is broad access during normal short project sessions, then restrict admin UI ports (including 30444) to current PC public IPv4 `/32` before interviews/demos. Keep authentication enabled and strong.

### Exact live operations completed on 2026-12-26

All commands below were run on the Kubernetes control-plane EC2 unless otherwise noted.

1. Pulled latest GitOps `main`; `git status` showed branch `main` up to date with `origin/main`. One untracked local directory remained: `ingress-nginx/`.
2. Inspected `nginx-ingress/values.yaml`; it specified `watchNamespace: "chatapp"`, replicaCount 1, ingress class `chatapp-nginx`, NodePort HTTP 30080, HTTPS 30443, and `externalTrafficPolicy: Local`.
3. Inspected live ChatApp Ingress YAML. Master/minion and all three paths were already correct, including WebSocket and timeout annotations.
4. Inspected live Helm values. Before upgrade, live `watchNamespace` was still `chatapp,argocd`, while the repository correctly specified only `chatapp`.
5. Inspected `argocd/argocd-nodeport.yaml`; it defined Service `argocd-server-nodeport`, NodePort 30444, port 443 → targetPort 8080.
6. Inspected live Argo CD Ingress; `argocd-ingress` still existed and routed `/argocd` through the shared F5 host.
7. Applied the Argo CD NodePort manifest:
   ```bash
   kubectl apply -f argocd/argocd-nodeport.yaml
   ```
   Result: `service/argocd-server-nodeport created`.
8. Removed the old Argo CD Ingress:
   ```bash
   kubectl delete ingress argocd-ingress -n argocd
   ```
   Result: Ingress deleted.
9. Verified the Argo CD Service: `NodePort`, ClusterIP `10.102.227.202`, port mapping `443:30444/TCP`.
10. Upgraded the existing F5 Helm release in place (did not reinstall it):
    ```bash
    helm upgrade nginx-ingress ./ingress-nginx/nginx-ingress-2.9.2.tgz \
      --namespace nginx-ingress \
      --values nginx-ingress/values.yaml
    ```
    Result: release `nginx-ingress` upgraded successfully, revision 4, status `deployed`, chart `2.9.2`, app version `5.8.2`.
11. Waited for the rollout:
    ```bash
    kubectl rollout status deployment/nginx-ingress-controller -n nginx-ingress
    ```
    Result: deployment successfully rolled out. During the transition, the old controller Pod was seen Terminating while the new Pod was Running; a later check showed the new controller Pod `1/1 Running`, zero restarts.
12. Verified `helm get values nginx-ingress -n nginx-ingress`: live `watchNamespace: chatapp`; NodePorts 30080 and 30443, `externalTrafficPolicy: Local`, ingress class `chatapp-nginx`, replicaCount 1.
13. Verified cluster resources in supplied terminal output:
    - NGINX controller Pod `nginx-ingress-controller-8447f6cc77-bhbj6`: `1/1 Running`.
    - Controller Service: NodePort, `80:30080/TCP,443:30443/TCP`.
    - Argo CD Service `argocd-server-nodeport`: NodePort `443:30444/TCP`.
    - Only Ingress resources returned by `kubectl get ingress -A` were `chatapp-ingress` and `chatapp-master` in namespace `chatapp`; no Argo CD Ingress.
    - Argo CD NodePort endpoint: `192.168.230.31:8080`.
    - Nodes `k8s-control-plane` (172.31.41.228) and `k8s-worker-1` (172.31.34.18) both `Ready`.
14. Internal NodePort test from control-plane:
    ```bash
    curl -k -I --connect-timeout 5 https://172.31.34.18:30444/argocd/
    ```
    Result: `HTTP/1.1 200 OK`. This proves the Service/NodePort path and Argo CD base path responded over the private node address.
15. Public-IP test initially timed out from control-plane:
    ```bash
    curl -k -I https://13.233.165.112:30444/argocd/
    ```
    The user then adjusted AWS Security Group access (exact rule/source not captured in terminal output). The public browser subsequently loaded the Argo CD login page at `https://13.233.165.112:30444/argocd/`. This is evidence public browser access worked after the network-rule change; do not infer or record the exact SG source CIDR unless verified directly.
16. Browser screenshot showed the Argo CD login screen and “Not secure” in the browser address bar. The login page was visible; successful authentication was not demonstrated in this checkpoint.
17. User's screenshot/browser public address was `13.233.165.112`. Treat it as a point-in-time public IP, not a permanent address.
18. The local untracked `ingress-nginx/` directory contains only `nginx-ingress-2.9.2.tgz` (368,178 bytes, timestamp Dec 23). This is the downloaded chart archive used for the Helm upgrade; it is not evidence of another controller installation. Do not delete it without asking or checking whether it is still useful. Its untracked status is local-only and does not change GitHub.
19. The user's attempt to run a curl command with literal `<WORKER-PRIVATE-IP>` caused Bash “No such file or directory”; this was a placeholder, not a cluster fault. The subsequent test correctly used `172.31.34.18`.

### What is verified versus still outstanding

**Verified from supplied command output / browser evidence**
- F5 Helm revision 4 deployed successfully.
- Controller rollout completed and new controller Pod was Running.
- F5 live watch namespace is `chatapp`.
- F5 NodePorts 30080/30443 remain configured.
- ChatApp master/minion Ingresses remain; their host/path/backend/annotations were inspected and correct.
- Argo CD Ingress was deleted; no Argo CD Ingress appears in `kubectl get ingress -A`.
- Argo CD NodePort Service 30444 exists and has endpoint `192.168.230.31:8080`.
- Both Kubernetes nodes were Ready.
- Argo CD responded HTTP 200 internally at `https://172.31.34.18:30444/argocd/`.
- User's browser loaded the Argo CD login page from public IP `13.233.165.112:30444/argocd/` after the initial public timeout.

**Not yet verified / do not claim complete**
- ChatApp public route was not re-tested after this latest controller upgrade. Earlier project evidence showed ChatApp worked through F5, but perform a fresh browser/curl test after the upgrade.
- API and Socket.IO/WebSocket paths were not freshly tested after this upgrade; verify API response and WebSocket HTTP 101.
- Successful Argo CD login was not shown; only login page loading was confirmed.
- Exact AWS Security Group inbound rule for 30444 is unknown from supplied evidence. Inspect and confirm its current source range; apply the user's agreed policy for normal work versus interview/demo.
- Publicly trusted TLS certificate is not configured/verified. Browser explicitly showed “Not secure”. Do not describe this as trusted HTTPS.
- Argo CD Application resource/reconciliation is still not configured/verified. Installation and UI access do not equal GitOps sync.
- The local untracked chart archive remains in the control-plane checkout.
- No Argo CD Ingress manifest should be restored.

### Next actions for Claude

1. First, fetch current GitHub versions of `CLAUDE-PROJECT-HANDOFF.md` and `PROJECT-STATUS.md` before editing; preserve this history and add future verified milestones rather than rewriting history.
2. Ask the user to pull latest `main` on Windows and on control-plane if their local copies need synchronization.
3. Re-test public ChatApp at `http://mychatapp.mywire.org:30080`; test frontend, API, and Socket.IO WebSocket upgrade. If it fails, inspect F5 controller logs and Ingress events before changing resources.
4. Inspect actual AWS Security Group inbound rules for TCP 30080, 30443, and 30444. Keep ChatApp public per user's demo requirement; for admin ports apply the user's normal-work/interview access policy. Never claim SG policy from NodePort existence alone.
5. Confirm Argo CD login works, then proceed with a carefully scoped Argo CD Application. Do not recursively sync the repository root; exclude cluster-scoped local-storage resources and manually managed Secrets initially. Start with manual sync, `prune: false`, and no self-heal; inspect diff before sync.
6. Continue the roadmap: Jenkins-to-GitOps image promotion, Prometheus/Grafana, Kubernetes operational exercises, security/reliability hardening, Terraform, backup/restore, final audit and cost-control documentation.

### Guidance to Claude about this architecture decision

Do not suggest removing F5 or returning to direct frontend NodePort unless the user explicitly reopens the decision. The user has deliberately chosen F5 Ingress for ChatApp and a separate NodePort for Argo CD after comparing both designs. Avoid redoing the already completed Helm installation/upgrade or asking the user to recreate existing YAML. Continue from the verified state above, one checkpoint at a time, and explain commands when first introduced.


## 2026-12-26 — First Argo CD Application manifest prepared

The user successfully authenticated to the Argo CD v3.6.7 UI at `https://13.233.165.112:30444/argocd/`. The Applications page showed no applications, as no Application CR existed yet. The user also supplied a screenshot of the public ChatApp at `http://mychatapp.mywire.org:30080` showing the chat interface and an existing conversation. This verifies frontend reachability, not a complete API/WebSocket regression test.

### GitHub change

Created `argocd/chatapp-application.yaml` in GitHub main.
- Commit: `85cbd5d41b333c4f9f00eb212ae25cb31dc0a25c`
- Blob SHA verified by re-fetch: `040ffb26f517bfb974f3c669aab23a414825a0f7`
- Application: `chatapp`, namespace `argocd`, project `default`.
- Source: `https://github.com/Abusufiyan01/chatapp-gitops.git`, revision `main`, path `.`.
- Renderer: directory, recursive, explicit include allow-list:
  `{backend/*.yaml,frontend/*.yaml,mongodb/deployment.yaml,mongodb/service.yaml,ingress/*.yaml}`
- Destination: `https://kubernetes.default.svc`, namespace `chatapp`.
- Manual sync only; no automated sync and no self-heal. Sync option `Prune=false`.

The allow-list selects backend ConfigMap/Deployment/Service, frontend Deployment/Service, MongoDB Deployment/Service, and ChatApp F5 master/minion Ingress. It intentionally excludes all Secrets and example env files, Namespace, MongoDB PV/PVC/StorageClass, Argo CD's own resources, F5 Helm values/chart archive, and unrelated files. This prevents initial adoption from taking over or pruning persistent-storage resources and manually managed credentials. The explicit directory include/recurse behavior is supported by the official Argo CD directory documentation.

### Current status — GitHub only, not live

The Application manifest was re-fetched and verified in GitHub. It has NOT yet been pulled onto control-plane or applied. Do not claim an Argo CD Application exists in-cluster or that Argo CD has reconciled ChatApp. Next: pull latest main on Windows and control-plane; inspect the file; run server-side dry-run; apply the Application CR; inspect generated resource list and diff. Do not sync until the user reviews the diff. Keep manual sync, pruning disabled, and self-heal disabled during initial adoption.

Control-plane checkpoint after pulling:
```bash
cd ~/chatapp-gitops
git pull --ff-only origin main
git status
cat argocd/chatapp-application.yaml
kubectl apply --dry-run=server -f argocd/chatapp-application.yaml
```
If dry-run succeeds, apply separately:
```bash
kubectl apply -f argocd/chatapp-application.yaml
kubectl get application -n argocd chatapp
```
Do not combine creation and Sync into one step.


---

## 2026-12-26 — Argo CD Application synced and custom F5 Ingress health assessment

This is the latest verified Argo CD milestone. It supersedes earlier statements in this handoff that the Application was only prepared, not applied, and that GitOps reconciliation remained pending.

### Argo CD Application live state

- Argo CD version: `v3.6.7`, namespace: `argocd`.
- Application: `chatapp`, namespace: `argocd`.
- The user pulled the GitOps repository, inspected the Application manifest, ran a server-side dry run successfully, and applied `argocd/chatapp-application.yaml`.
- Server-side dry run result: `application.argoproj.io/chatapp created (server dry run)`.
- Live apply result: `application.argoproj.io/chatapp created`.
- Application source is `https://github.com/Abusufiyan01/chatapp-gitops.git`, branch `main`, path `.`, with recursive directory rendering and an explicit include allow-list.
- Included resources: backend ConfigMap/Deployment/Service; frontend Deployment/Service; MongoDB Deployment/Service; ChatApp F5 master/minion Ingress.
- Excluded resources: Secrets and example env files, namespace, MongoDB PV/PVC/StorageClass, Argo CD resources, and F5 Helm values/chart files.
- Sync policy remains manual; automated sync and self-heal are not enabled; `Prune=false`.

### Resource diff review and sync

- The user reviewed the Argo CD diffs for the managed resources.
- The reviewed differences were Argo CD tracking annotations; the user confirmed the resource specifications matched the live configuration.
- The user manually synchronized the Application and reported that sync completed successfully.
- Verified command output:
  ```text
  NAME      SYNC STATUS   HEALTH STATUS
  chatapp   Synced        Progressing
  ```
- At that point, Sync was successful but health was still Progressing because Argo CD's built-in Ingress health assessment waited for a LoadBalancer address.

### F5 Ingress acceptance evidence

The user ran `kubectl describe ingress` for both resources in namespace `chatapp`.

- `chatapp-master`: F5 event reason `AddedOrUpdated`, message `Configuration for chatapp/chatapp-master was added or updated`.
- `chatapp-ingress`: F5 event reason `AddedOrUpdated`, message `Configuration for chatapp/chatapp-ingress was added or updated`.
- Both resources use IngressClass `chatapp-nginx`.
- Master annotation: `nginx.org/mergeable-ingress-type: master`.
- Minion annotation: `nginx.org/mergeable-ingress-type: minion`.
- Minion routes: `/api` and `/socket.io` to `chatapp-backend:5001`; `/` to `chatapp-frontend:80`.
- Minion includes WebSocket service `chatapp-backend` and 3600-second proxy read/send timeouts.
- F5 controller Pod `nginx-ingress-controller-8447f6cc77-bhbj6` was `1/1 Running`.
- No rejection or warning events appeared in the supplied `kubectl describe` output; the displayed controller events were normal `AddedOrUpdated` events.

Both Ingress resources had:
```yaml
status:
  loadBalancer: {}
```
This is consistent with the F5 NodePort architecture: the controller accepted/configured the Ingresses, but the standard Ingress LoadBalancer address field remained empty. The empty status field explains why Argo CD's default Ingress health assessment did not report Healthy; it did not demonstrate an application routing failure.

### Custom Argo CD health assessment

The user backed up the live ConfigMap on the control-plane:
```bash
kubectl get cm argocd-cm -n argocd -o yaml > argocd-cm-backup.yaml
```
The backup was verified at `~/chatapp-gitops/argocd-cm-backup.yaml` (4.0K).

The user then edited the live `argocd-cm` ConfigMap and added the following `data` entry, preserving existing configuration:
```yaml
resource.customizations: |
  networking.k8s.io/Ingress:
    health.lua: |
      hs = {}
      local annotations = obj.metadata.annotations or {}
      local ingress_class = obj.spec.ingressClassName or ""
      local merge_type = annotations["nginx.org/mergeable-ingress-type"] or ""

      if ingress_class == "chatapp-nginx" and
         (merge_type == "master" or merge_type == "minion") then
        hs.status = "Healthy"
        hs.message = "Accepted F5 NGINX mergeable Ingress configuration"
      else
        hs.status = "Progressing"
        hs.message = "Waiting for expected F5 NGINX Ingress configuration"
      end

      return hs
```

Important interpretation:
- This Lua customization checks the expected Ingress class and F5 mergeable-ingress annotation.
- It does **not** independently query F5 controller runtime state or prove that F5 accepted a resource.
- F5 acceptance was verified separately using the normal `AddedOrUpdated` Kubernetes Events described above.
- The custom health check applies to `networking.k8s.io/Ingress` resources generally, but only returns Healthy for the expected `chatapp-nginx` class and master/minion annotation values. Other Ingresses remain Progressing under this customization.
- The customization was applied directly to the live `argocd-cm` ConfigMap. It has not yet been committed to the GitOps repository or otherwise made declarative. The local backup file is also not a GitOps manifest and should not be committed unless deliberately converted into a reviewed Argo CD configuration-management approach.

After verifying the ConfigMap, the user ran:
```bash
kubectl annotate application chatapp -n argocd argocd.argoproj.io/refresh=hard --overwrite
kubectl get application chatapp -n argocd
```
Final verified output:
```text
NAME      SYNC STATUS   HEALTH STATUS
chatapp   Synced        Healthy
```

### Current verified milestone and remaining caveats

- Argo CD Application `chatapp`: **Synced / Healthy**.
- F5 controller remains running and both ChatApp Ingresses have normal `AddedOrUpdated` events.
- No F5 routing, ChatApp Deployment, Service, or MongoDB resources were changed during the custom health assessment work.
- The custom health ConfigMap change is a live manual change and is not yet represented in Git. Decide later whether to manage Argo CD configuration declaratively; do not casually add the entire live `argocd-cm` ConfigMap to the ChatApp Application.
- The backup `argocd-cm-backup.yaml` is local on the control-plane under `~/chatapp-gitops`; do not assume it is tracked by Git.
- The Application being Healthy means Argo CD's configured health assessment considers its managed resources healthy. It is not a substitute for an end-to-end public browser/API/Socket.IO test.
- Continue with the next project phase only after reviewing the current repository and cluster state. Do not make project changes without the user's explicit instruction. The user performs hands-on project operations; assistant should guide and explain unless directly asked to make a change.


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
