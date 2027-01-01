# ChatApp DevOps — Kubernetes GitOps Repository

This repository contains Kubernetes manifests and operational documentation for the DevOps portfolio project built around an existing ChatApp. The application source and Jenkins pipeline are maintained in [full-stack_chatApp](https://github.com/Abusufiyan01/full-stack_chatApp).

**Project status (2027-01-01): Active and in progress.** Jenkins-to-GitOps image promotion, Argo CD deployment, Prometheus/Grafana monitoring, six custom alert rules, and Telegram alert delivery have been verified. Automatic source-push triggering, rollback demonstration, Terraform, and further reliability work remain.

## Architecture

- **Cloud:** AWS EC2, region `ap-south-1`.
- **Kubernetes:** Two-node kubeadm cluster; Kubernetes `v1.37.4`, containerd `2.2.2`, Calico `v3.33.1`.
- **Namespace:** `chatapp`.
- **Database:** Authenticated MongoDB, Service `mongo:27017`, 5Gi worker-local PersistentVolume.
- **Backend:** Express/Socket.IO, Deployment and ClusterIP Service `chatapp-backend:5001`, one replica.
- **Frontend:** React/Vite served by Nginx, two-replica Deployment and ClusterIP Service `chatapp-frontend:80`.
- **Ingress:** F5 NGINX Ingress Controller, scoped to namespace `chatapp`. Master/minion Ingress routes `/` to frontend and `/api` plus `/socket.io` to backend.
- **Public demo:** `http://mychatapp.mywire.org:30080` (HTTP-only; do not use sensitive credentials).
- **GitOps:** Argo CD Application `chatapp` watches this repository's `main` branch and automatically syncs included manifests. Self-heal is enabled; pruning is deliberately disabled.

## CI/CD workflow

The Jenkins pipeline in the application repository performs source checkout, SonarQube analysis and Quality Gate, Docker image builds, Trivy scanning, and Docker Hub publishing. After successful image pushes, Jenkins checks out this GitOps repository, updates both Deployment image tags to the source commit tag, commits the manifest changes, and pushes to `main`. Argo CD detects the Git change and reconciles the cluster.

**Verified milestone — 2026-12-28:**
- Jenkins pipeline completed successfully.
- SonarQube Quality Gate returned `OK`.
- Trivy critical OS vulnerability gate passed. The library scan is configured as non-blocking; do not interpret this as every vulnerability class being a build gate.
- Docker Hub images published with tag `8aa4631`:
  - `abusufiyan70/chatapp-backend:8aa4631`
  - `abusufiyan70/chatapp-frontend:8aa4631`
- Jenkins pushed GitOps commit `bb6cc7c` (`Update ChatApp images to 8aa4631`).
- Argo CD reported `Synced` and `Healthy`.
- Kubernetes reported backend `1/1`, frontend `2/2`, and MongoDB `1/1` available. Backend and frontend pods had zero restarts at the final check. MongoDB had 12 historical restarts and remains a follow-up investigation.
- Live backend and frontend Deployment image references were verified as tag `8aa4631`.
- The user confirmed the application worked in the browser, including login and chat.

This verifies the image-to-GitOps-to-Argo-CD deployment path. Automatic Jenkins triggering from a source push has not yet been verified.

## Repository layout

```text
argocd/        Argo CD Application and dedicated NodePort Service manifests
backend/       Backend ConfigMap, Deployment, Service, and secret template
frontend/      Frontend Deployment and Service
ingress/       F5 NGINX master/minion Ingress resources
mongodb/       MongoDB Deployment, Service, storage manifests, and instructions
namespace/     ChatApp namespace manifest
nginx-ingress/ F5 NGINX Helm values
platform/      Platform-level Argo CD configuration documentation/patch
history/       Dated historical snapshots; not current operational instructions
```

## Prerequisites and deployment notes

- A working kubeadm cluster with `kubectl` configured on the control-plane.
- Nodes Ready and Calico networking operational.
- Worker node named `k8s-worker-1`, or update local PV node affinity to match the actual worker hostname.
- Worker storage directory `/mnt/chatapp-mongodb` prepared with UID/GID `999:999` and permissions `700`.
- Required container images available in the registry.
- Kubernetes Secrets created separately; never commit real credentials.

For initial cluster setup, see [MANUAL-CHANGES.md](MANUAL-CHANGES.md) and [mongodb/README.md](mongodb/README.md). If Argo CD already manages included resources, prefer Git changes and Argo CD reconciliation rather than conflicting manual applies.

## Argo CD ownership and policy

The Application manifest is `argocd/chatapp-application.yaml`. It uses recursive rendering with an explicit include allow-list for backend YAML, frontend YAML, MongoDB Deployment/Service, and ChatApp Ingress manifests. Secrets, namespace creation, MongoDB PV/PVC/StorageClass, Argo CD resources, and F5 Helm configuration are intentionally outside its scope.

Automated sync and self-heal were verified on 2026-12-26. Pruning is disabled and was not tested. The Git-managed demonstration label `gitops-test=autosync-demo` is intentionally retained in the backend ConfigMap.

A custom Lua Ingress health assessment is represented by a patch under `platform/argocd`; it checks expected Kubernetes Ingress class/annotation metadata and does not independently prove F5 runtime routing. It is platform configuration, not part of the ChatApp Application's ownership.

## Security and operational limitations

- Real `.env` files are ignored; commit only `.env.example` templates. Never commit Secret values, kubeconfig files, certificates, bootstrap tokens, or live join credentials.
- Kubernetes Secret data is base64-encoded by default; this is not encryption at rest.
- MongoDB uses node-local storage. Retain policy is not backup or disaster recovery; backup/restore testing remains future work.
- Backend currently uses one replica. Do not scale it without addressing Socket.IO shared state/session behaviour.
- Cloudinary image upload requires separately configured Cloudinary credentials; none are stored in this repository.
- The public demo is HTTP-only. Avoid real or sensitive credentials.
- Jenkins has Docker socket access and Argo CD has significant cluster permissions. Verify host bindings and AWS Security Group rules before making exposure claims.
- This is a learning/portfolio environment, not a claim of production-grade high availability.

## Current roadmap

1. Verify GitHub push/webhook automatically triggers Jenkins.
2. Complete a source-change end-to-end deployment test.
3. Demonstrate Git-based rollback using a controlled revert.
4. Monitoring and Telegram alerting are deployed and verified; continue with workload-failure exercises and alert tuning.
5. Implement Terraform carefully with cost and existing-resource state risks reviewed.
6. Test MongoDB backup/restore and complete reliability/security review.
7. Prepare final portfolio evidence and interview walkthrough.

## Documentation

- [PROJECT-STATUS.md](PROJECT-STATUS.md) — current progress and remaining roadmap.
- [CLAUDE-PROJECT-HANDOFF.md](CLAUDE-PROJECT-HANDOFF.md) — current architecture, verified state, learning workflow, and next steps.
- [DECISION-LOG.md](DECISION-LOG.md) — dated milestones and superseded architecture decisions.
- [MANUAL-CHANGES.md](MANUAL-CHANGES.md) — manually provisioned infrastructure and live operational configuration.
- [mongodb/README.md](mongodb/README.md) — MongoDB Secret and storage setup.
- [platform/argocd/README.md](platform/argocd/README.md) — Argo CD custom Ingress health configuration.

## Monitoring and Telegram alerting — verified 2026-12-30

The cluster monitoring stack was deployed with the `prometheus-community/kube-prometheus-stack` Helm chart (chart version `96.13.1`) in namespace `monitoring`.

- Prometheus and Grafana are deployed; Grafana's resource limit was increased to 768Mi after the initial pod exceeded its earlier memory limit. The Grafana pod subsequently became Ready.
- Prometheus scrapes Kubernetes/node metrics, including kube-state-metrics and node-exporter on both cluster nodes. Metrics Server remains installed separately for Kubernetes resource metrics/HPA.
- Grafana's provisioned Kubernetes and Node Exporter dashboards are available. Prometheus queries for `up`, `kube_node_info`, available node memory, and node CPU utilization were tested.
- Six custom alert rules were accepted by Prometheus: ChatApp deployment replica mismatch, ChatApp container restart, ChatApp CrashLoopBackOff, node high CPU, node high memory, and low root-filesystem space.
- Alertmanager Telegram delivery was configured using Kubernetes Secret `telegram-bot-token`; the token value is not stored in Git or this document. The Alertmanager route suppresses the `Watchdog` alert through a defined `null` receiver and sends other routed alerts to Telegram.
- Alertmanager was verified with `READY=1`, `RECONCILED=True`, and `AVAILABLE=True`. A temporary `TelegramNotificationTest` alert fired and its Telegram notification was received.

**Storage and operational limits:** Prometheus uses `emptyDir` storage with 2-day retention and a 2GB retention-size cap; data is ephemeral across pod replacement/recreation. Grafana persistence is disabled. Alertmanager is configured with one replica. This is a learning/portfolio monitoring setup, not durable or highly available monitoring. No notification token or private chat details belong in Git.
