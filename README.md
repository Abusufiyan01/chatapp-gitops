# ChatApp GitOps

Kubernetes manifests and operational documentation for deploying the ChatApp workload to a kubeadm cluster on AWS EC2. The application source and Jenkins CI pipeline are maintained separately in [full-stack_chatApp](https://github.com/Abusufiyan01/full-stack_chatApp).

## Architecture

- **Namespace:** `chatapp`
- **Database:** MongoDB, Service `mongo:27017`, authenticated, using a 5Gi worker-local PersistentVolume.
- **Backend:** Express/Socket.IO, Deployment and ClusterIP Service `chatapp-backend:5001`.
- **Frontend:** React/Vite served by Nginx, two-replica Deployment and ClusterIP Service `chatapp-frontend:80`.
- **Ingress:** F5 NGINX Ingress Controller, scoped to namespace `chatapp`. The ChatApp master/minion Ingress pair routes `/` to the frontend and `/api` plus `/socket.io` to the backend.
- **Public demo:** `http://mychatapp.mywire.org:30080` (HTTP-only; do not use sensitive credentials).
- **GitOps:** Argo CD Application `chatapp` watches this repository's `main` branch and automatically syncs included manifests. Self-heal is enabled; pruning is deliberately disabled.

## Repository layout

```text
argocd/       Argo CD Application and dedicated NodePort Service manifests
backend/      Backend ConfigMap, Deployment, Service, and secret template
frontend/     Frontend Deployment and Service
ingress/      F5 NGINX master/minion Ingress resources
mongodb/      MongoDB Deployment, Service, storage manifests, and instructions
namespace/    ChatApp namespace manifest
nginx-ingress/ F5 NGINX Helm values
```

## Prerequisites

- A working kubeadm cluster with `kubectl` configured on the control-plane.
- Nodes Ready and Calico networking operational.
- Worker node named `k8s-worker-1`, or update the local PV node affinity to match the actual worker hostname.
- Worker storage directory `/mnt/chatapp-mongodb` prepared with UID/GID `999:999` and permissions `700`.
- Required container images available in the registry.
- Kubernetes Secrets created separately; never commit real credentials.

## Initial deployment

Follow these steps from the repository root on the Kubernetes control-plane. If Argo CD is already managing the included resources, prefer Git changes and Argo CD reconciliation rather than applying conflicting manual changes.

1. Create namespace:
   ```bash
   kubectl apply -f namespace/chatapp.yaml
   ```
2. Create MongoDB storage resources:
   ```bash
   kubectl apply -f mongodb/storageclass.yaml
   kubectl apply -f mongodb/pv.yaml
   kubectl apply -f mongodb/pvc.yaml
   ```
3. Create the MongoDB and backend Secrets using the instructions in [mongodb/README.md](mongodb/README.md) and the backend example template. Use real credentials only through a secure local method. The backend Secret must contain `MONGODB_URI` and `JWT_SECRET`; do not use the MongoDB root account for the application.
4. Deploy MongoDB:
   ```bash
   kubectl apply -f mongodb/service.yaml
   kubectl apply -f mongodb/deployment.yaml
   ```
5. Deploy backend:
   ```bash
   kubectl apply -f backend/configmap.yaml
   kubectl apply -f backend/service.yaml
   kubectl apply -f backend/deployment.yaml
   ```
6. Deploy frontend:
   ```bash
   kubectl apply -f frontend/service.yaml
   kubectl apply -f frontend/deployment.yaml
   ```
7. Verify:
   ```bash
   kubectl get pods,services,endpoints -n chatapp -o wide
   kubectl get pvc -n chatapp
   ```

The MongoDB PVC uses `WaitForFirstConsumer` and may remain Pending until its consumer Pod is scheduled. The local PV is tied to the worker node.

## Argo CD

The Application manifest is `argocd/chatapp-application.yaml`. It uses recursive rendering with an explicit include allow-list for backend YAML, frontend YAML, MongoDB Deployment/Service, and ChatApp Ingress manifests. Secrets, namespace creation, MongoDB PV/PVC/StorageClass, Argo CD resources, and F5 Helm configuration are intentionally outside its scope.

Automated sync and self-heal were verified on 2026-12-26. Pruning is disabled and was not tested. The Git-managed demonstration label `gitops-test=autosync-demo` is intentionally retained in the backend ConfigMap.

A custom Lua Ingress health assessment currently exists only in the live `argocd-cm` ConfigMap. It is not managed by this ChatApp Application and must not be assumed to exist on a rebuilt cluster.

## Security and operations

- Real `.env` files are ignored; commit only `.env.example` templates. Never commit Secret values, kubeconfig files, certificates, bootstrap tokens, or live join credentials.
- Kubernetes Secret data is base64-encoded by default; this is not encryption at rest.
- MongoDB uses node-local storage. Retain policy is not backup or disaster recovery; maintain separate backups.
- Backend currently uses one replica. Do not scale it without addressing Socket.IO shared state/session behaviour.
- Cloudinary image upload requires separately configured Cloudinary credentials; none are stored in this repository.
- The public demo is HTTP-only. Avoid real or sensitive credentials.
- Verify current AWS Security Group rules and TLS certificates before claiming administrative endpoints are restricted or securely encrypted.

## Documentation

- [PROJECT-STATUS.md](PROJECT-STATUS.md) — concise current project state and roadmap.
- [CLAUDE-PROJECT-HANDOFF.md](CLAUDE-PROJECT-HANDOFF.md) — current architecture, workflow rules, and next steps.
- [DECISION-LOG.md](DECISION-LOG.md) — dated milestones and superseded architecture decisions.
- [MANUAL-CHANGES.md](MANUAL-CHANGES.md) — manually provisioned infrastructure and live operational configuration.
- [mongodb/README.md](mongodb/README.md) — MongoDB Secret and storage setup.
