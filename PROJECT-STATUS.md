# ChatApp DevOps Project Status and Engineering Audit

**Last updated:** 2026-12-24  
**Purpose:** Record the project roadmap, implemented work, verified outcomes, troubleshooting history, deliberate scope exclusions, and remaining work.

This is an engineering status snapshot based on the project work and verification outputs available through 2026-12-22. A status marked complete means it was implemented and/or successfully exercised in the project history; it is not a claim of production-grade resilience or a substitute for a fresh live-cluster check.

## 1. Project objective and scope

The project uses an existing full-stack ChatApp to demonstrate an end-to-end DevOps workflow. The primary objective is CI/CD, containerization, Kubernetes operations, GitOps, infrastructure automation, and observability—not adding application features.

Repositories:

- Application source and CI pipeline: [full-stack_chatApp](https://github.com/Abusufiyan01/full-stack_chatApp)
- Kubernetes manifests and deployment operations: [chatapp-gitops](https://github.com/Abusufiyan01/chatapp-gitops)

Cost constraint: avoid additional paid infrastructure where practical. In particular, the design avoids EKS, an automatically provisioned paid AWS Load Balancer, NAT Gateway, and Route 53.

## 2. Roadmap status

| Phase | Scope | Status at 2026-12-22 |
|---|---|---|
| 1 | Application and repository preparation | Complete |
| 2 | Docker containerization and image publishing | Complete |
| 3 | Jenkins installation and CI pipeline | Complete |
| 4 | SonarQube analysis, Quality Gate, and Trivy scanning | Complete with documented test-coverage limitation |
| 5 | AWS EC2 infrastructure and kubeadm Kubernetes cluster | Complete for the current manually provisioned cluster |
| 6 | MongoDB Kubernetes deployment and persistent storage | Deployed and verified; backup/recovery remains limited |
| 7 | Backend and frontend Kubernetes deployment and application smoke tests | Deployed and tested successfully |
| 8 | F5 NGINX Ingress and external application entry point (Dynu DNS + NodePort) | Implemented; browser-tested; final diagnostics/documentation audit in progress |
| 9 | Argo CD and GitOps continuous delivery | Pending |
| 10 | Prometheus and Grafana monitoring | Pending |
| 11 | Terraform infrastructure as code | Pending |
| 12 | Final security, reliability, documentation, and end-to-end audit | Pending |

## 3. Implemented work and evidence

### 3.1 Application and repositories

The existing application is a React/Vite frontend, Node.js/Express backend with Socket.IO, and MongoDB. The project deliberately focuses on the delivery and operations around this application.

The application repository and GitOps repository are kept separate. Kubernetes manifests and operational notes live in this repository.

### 3.2 Docker and CI

The frontend and backend are containerized and published to Docker Hub. The Kubernetes manifests currently reference:

- `abusufiyan70/chatapp-frontend:cf77b5f`
- `abusufiyan70/chatapp-backend:cf77b5f`

The Jenkins environment was documented in project history as Jenkins 2.580.3 using JDK 21, with Docker available to the pipeline. The pipeline includes source checkout, tool checks, SonarQube analysis and Quality Gate, image build, Trivy scan, and image publishing.

A previously verified milestone was Jenkins Build #43, where the SonarQube Quality Gate passed. Trivy 0.77.0 was used with a critical OS vulnerability gate; library findings were reported rather than all being configured as blocking failures.

**Known limitation:** an 80% code-coverage condition was not enforced because the application did not have a suitable automated test suite producing coverage. This is a deliberate quality-gate compromise, not evidence that coverage is 80%.

### 3.3 AWS and Kubernetes cluster

The cluster was provisioned manually on AWS EC2 in `ap-south-1`:

- VPC: `chatapp-vpc`, CIDR `172.31.0.0/16`
- Subnet: `chatapp-subnet-1`, `172.31.32.0/20`, `ap-south-1a`
- Security group: `k8s-nodes-sg`
- Control plane: `k8s-control-plane`, private IP `172.31.41.228`
- Worker: `k8s-worker-1`, private IP `172.31.34.18`
- Kubernetes: v1.37.4
- Runtime: containerd 2.2.2
- CNI: Calico v3.33.1

Both nodes were reported Ready in the project verification history. The cluster was initialized with kubeadm and Pod CIDR `192.168.0.0/16`.

### 3.4 Kubernetes application

The `chatapp` namespace contains:

- MongoDB Deployment, Service, Secret, StorageClass, PV, and PVC.
- Backend Deployment, ClusterIP Service, ConfigMap, and Secret.
- Frontend Deployment with two replicas and a ClusterIP Service.

The frontend Nginx configuration, baked into the frontend image, proxies `/api` and `/socket.io` to `chatapp-backend:5001`. The backend connects to MongoDB through the Service DNS name `mongo:27017`.

The last supplied workload output showed MongoDB 1/1 Ready, backend 1/1 Ready, and frontend 2/2 Ready. The frontend Service had two Pod endpoints on port 80. Server-side dry-run validation passed for both frontend manifests before they were applied.

The user accessed the application from a Windows browser using Kubernetes port-forwarding on the control-plane and an SSH local tunnel. Registration/login and two-user real-time messaging were successfully exercised in the browser. This tested the frontend, API path, backend/database operations, and Socket.IO/WebSocket path through Nginx.

**External access is not yet configured.** The current frontend Service is ClusterIP; direct access via the control-plane public IP is not expected. Port-forward plus SSH tunnel was a temporary test path.

### 3.5 Secrets and repository hygiene

Real `.env` files are ignored by Git; example templates are tracked. The backend Kubernetes Secret currently contains `JWT_SECRET` and `MONGODB_URI`. MongoDB root credentials are held in a separate Secret.

Never commit Secret values, kubeconfig files, certificates, bootstrap tokens, or live kubeadm join commands. Kubernetes Secret objects are not automatically encrypted merely because their data is base64-encoded; production hardening should address encryption at rest and access control.

## 4. Troubleshooting history

| Problem | Investigation / resolution | Outcome and remaining caveat |
|---|---|---|
| Calico cross-node networking and CoreDNS timeouts | Investigated Pod networking and DNS; changed Calico IPPool VXLAN mode from `CrossSubnet` to `Always`. | Cross-node Pod networking and Service DNS subsequently worked; both nodes became Ready. |
| MongoDB authentication failure | Corrected the backend MongoDB URI authentication database to `authSource=chatApp`; kept root and application credentials separate. | Backend connected successfully using the application database user. |
| MongoDB persistence | Created a no-provisioner StorageClass with WaitForFirstConsumer, a 5Gi local PV, and a PVC bound to the worker's local path. | PVC became Bound. This is node-local storage and not a backup or HA solution. |
| Backend readiness could be green while DB was unavailable | Changed readiness check to verify that the health response reports the database as connected. | Readiness now reflects database connectivity; liveness remains an HTTP health check. |
| Backend/MongoDB container restarts and SandboxChanged events | Earlier inspections showed workload recovery and healthy DB checks. Node uptime and event timestamps still need to be compared after the latest infrastructure start/stop cycle. | Do not attribute these events to a reboot until timestamps and uptime support that conclusion; if they do not, inspect containerd journal and cgroup configuration. |
| Git push rejected because remote had new commits | Fetched remote changes and rebased local work before pushing. | Frontend manifests were pushed; avoid force-pushing over remote history. |
| Frontend-to-backend and Socket.IO routing | Used Nginx reverse proxy destinations based on Kubernetes Service DNS. | Browser registration/login and two-user real-time chat worked. |

## 5. Deliberate exclusions and deferred features

These decisions reduce cost or keep the learning scope focused. They are not missing implementation by accident.

| Item | Decision | Reason |
|---|---|---|
| AWS EKS | Excluded | Additional managed-service cost; kubeadm on EC2 is the learning target. |
| Paid AWS Load Balancer | Avoid | Cost constraint; choose an Ingress exposure design that does not automatically provision a paid load balancer. |
| NAT Gateway | Excluded | Cost; current cluster networking uses the existing VPC/instance connectivity design. |
| Route 53 | Excluded | Avoid DNS cost; Dynu provides the demo hostname. |
| Helm | Used for third-party infrastructure components, including F5 NGINX Ingress Controller. Native Kubernetes YAML remains the approach for the ChatApp application workloads. | Keeps application resources transparent for learning while using the chart to install a maintained third-party controller. |\n| Kustomize | Not currently used | Keep the GitOps manifests straightforward; it can be revisited if environment overlays become necessary. |
| Gitleaks | Cancelled from current scope | Keep the initial pipeline focused; secret scanning can be added later as a security enhancement. |
| Dynu Dynamic DNS | Used | A free hostname tracks the worker's changing public IPv4 through a root-protected updater script and systemd timer. |
| cert-manager | Excluded | Not required for the initial HTTP Ingress learning milestone; TLS can be revisited if a domain/certificate path is later chosen. |
| Cloudinary profile-picture upload | Skipped | Existing application feature needs Cloudinary credentials; external image hosting is not required to demonstrate DevOps delivery. No credentials should be fabricated or committed. |
| SonarQube 80% coverage condition | Not enforced | No suitable automated test suite/coverage report was available. Other selected Quality Gate conditions were retained. |

## 6. Current design limitations and follow-up improvements

These are known limitations to address or document; they do not invalidate the working demo.

1. **MongoDB local PV:** data is tied to `k8s-worker-1` and its disk. Reclaim policy `Retain` is not a backup. Add and test a backup/restore procedure before treating data as durable.
2. **Single backend replica:** keep one replica for now because Socket.IO state is in memory and no shared adapter/sticky-session design is configured. Scaling requires an explicit cross-replica plan.
3. **SSH security:** infrastructure notes record SSH temporarily allowed from `0.0.0.0/0`. Restrict it to trusted source IPs or a controlled access path. Do not treat this as a production baseline.
4. **Kubernetes Secrets:** restrict RBAC/API access and configure encryption at rest if pursuing a stronger security baseline.
5. **Pod restart root cause:** SandboxChanged events were observed, but the cause was not conclusively determined. Continue monitoring node/runtime events if it recurs.
6. **CI tests:** add automated tests and coverage reporting before enforcing a meaningful coverage threshold.
7. **Image update flow:** Jenkins currently builds and pushes images; automated GitOps manifest update and Argo CD reconciliation are still to be implemented. Continue using immutable commit-based tags and do not overwrite an existing tag.
8. **Resource and availability posture:** the cluster is a small two-node learning environment, not a highly available production cluster. The control plane and local MongoDB storage are single points of failure.

## 7. Remaining implementation plan

Recommended order:

1. **Ingress:** deploy an Ingress Controller and route external HTTP traffic to the frontend Service. Select an exposure method that does not create a paid AWS Load Balancer. Validate the required ports and security-group rules before exposing anything.
2. **Argo CD:** install Argo CD and configure it to reconcile this GitOps repository.
3. **CI-to-GitOps automation:** have Jenkins publish a new immutable image tag and update the corresponding manifest in Git; let Argo CD perform deployment reconciliation.
4. **Monitoring:** deploy Prometheus and Grafana, add cluster/node/pod metrics, and create useful dashboards and basic alerts while respecting the small EC2 resource budget.
5. **Terraform:** codify AWS networking, security groups, and EC2 provisioning. Include the worker's MongoDB storage-directory preparation and Kubernetes bootstrap prerequisites. Plan state storage and secrets carefully; do not put credentials in Terraform source or state without protection.
6. **Final verification and documentation:** test clean deployment/reconciliation, application routes, rollback, backup/restore, security boundaries, and update the final architecture and runbooks.

## 8. Definition of project completion

The project should only be called complete after:

- Ingress provides the intended external access without an unexpected paid load balancer.
- Argo CD reconciles the GitOps repository.
- Jenkins-to-GitOps image promotion is demonstrated.
- Prometheus and Grafana collect and display meaningful metrics.
- Terraform can reproducibly provision the agreed AWS infrastructure.
- Documentation includes setup, deployment, troubleshooting, known limitations, and cleanup/cost-control steps.
- Final security and operational checks are recorded.

Until then, the accurate status is: **CI foundation and Kubernetes application deployment are working; GitOps CD, Ingress, observability, and Terraform remain in progress.**
