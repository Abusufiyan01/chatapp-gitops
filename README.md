# ChatApp GitOps

Kubernetes manifests and operational notes for deploying the ChatApp workload to the kubeadm cluster on AWS EC2.

This repository contains Kubernetes configuration. The application source code and CI pipeline are maintained separately in [full-stack_chatApp](https://github.com/Abusufiyan01/full-stack_chatApp).

See [PROJECT-STATUS.md](PROJECT-STATUS.md) for the project roadmap, completed work, troubleshooting history, deliberate exclusions, known limitations, and remaining phases.

## Current deployment scope

The manifests currently cover:

- The `chatapp` namespace.
- MongoDB with authentication and node-local persistent storage.
- The backend ConfigMap, Deployment, and ClusterIP Service.
- The frontend Deployment with two replicas and a ClusterIP Service, exposed externally through F5 NGINX Ingress.
- Kubernetes Secret setup instructions and placeholder environment templates.

## Repository structure

```text
.
├── argocd/\n│   ├── argocd-cmd-params-cm.yaml\n│   ├── argocd-nodeport.yaml\n│   └── chatapp-application.yaml\n├── ingress/\n│   ├── chatapp-master.yaml\n│   └── chatapp-ingress.yaml\n├── nginx-ingress/\n│   └── values.yaml\n├── frontend/
│   ├── deployment.yaml
│   └── service.yaml
├── backend/
│   ├── backend-secret.env.example
│   ├── configmap.yaml
│   ├── deployment.yaml
│   └── service.yaml
├── mongodb/
│   ├── mongo-secret.env.example
│   ├── README.md
│   ├── deployment.yaml
│   ├── service.yaml
│   ├── storageclass.yaml
│   ├── pv.yaml
│   └── pvc.yaml
├── namespace/
│   └── chatapp.yaml
└── MANUAL-CHANGES.md
```

## Prerequisites

- A running Kubernetes cluster created with kubeadm.
- `kubectl` configured on the control-plane node.
- Both cluster nodes Ready and the Calico CNI operational.
- The worker node named `k8s-worker-1`, or the local PV node affinity updated to match the actual worker hostname.
- The MongoDB storage directory `/mnt/chatapp-mongodb` prepared on that worker with UID/GID `999:999` and permissions `700`.
- The backend image available in the container registry. The image tag is pinned in `backend/deployment.yaml`.

See [MANUAL-CHANGES.md](MANUAL-CHANGES.md) for the AWS and cluster configuration details.

## Deployment order

Run the following commands on the Kubernetes control-plane from the root of the cloned `chatapp-gitops` repository.

### 1. Create the namespace

```bash
kubectl apply -f namespace/chatapp.yaml
```

### 2. Create the local storage resources

Apply the StorageClass, PersistentVolume, and PersistentVolumeClaim:

```bash
kubectl apply -f mongodb/storageclass.yaml
kubectl apply -f mongodb/pv.yaml
kubectl apply -f mongodb/pvc.yaml
```

The PVC uses `WaitForFirstConsumer`; it may remain Pending until a Pod using it is scheduled. The local PV is tied to `k8s-worker-1`.

### 3. Create the Kubernetes Secrets

Create the Secrets before applying the MongoDB and backend Deployments. The real environment files must be created locally on the control-plane from the committed example templates, then populated with real credentials through a secure method.

For MongoDB, follow the instructions in [mongodb/README.md](mongodb/README.md). It creates the `mongo-root-credentials` Secret from `mongodb/mongo-secret.env`.

For the backend, create `backend/backend-secret.env` from `backend/backend-secret.env.example`, replace the placeholders with the actual MongoDB application user's connection URI and a strong JWT secret, then run:

```bash
kubectl create secret generic chatapp-backend-secret \
  --from-env-file=backend/backend-secret.env \
  -n chatapp
```

The backend Secret must contain `MONGODB_URI` and `JWT_SECRET`. The MongoDB root Secret and backend application credentials are different; the backend URI should use the least-privileged MongoDB application user, not the root account.

Verify Secret metadata without displaying values:

```bash
kubectl get secret mongo-root-credentials chatapp-backend-secret -n chatapp
```

After successful Secret creation, remove the temporary plaintext environment files from the control-plane. Never commit real `.env` files, paste secret values into chat, or print them in terminal output. The repository ignores `*.env` and allows `*.env.example`.

### 4. Deploy MongoDB

```bash
kubectl apply -f mongodb/service.yaml
kubectl apply -f mongodb/deployment.yaml
```

Check the MongoDB Pod and storage binding:

```bash
kubectl get pods,pvc -n chatapp -o wide
kubectl get pv chatapp-pv
```

### 5. Deploy the backend

```bash
kubectl apply -f backend/configmap.yaml
kubectl apply -f backend/service.yaml
kubectl apply -f backend/deployment.yaml
```

Check rollout and Service endpoints:

```bash
kubectl rollout status deployment/chatapp-backend -n chatapp
kubectl get pods,services,endpoints -n chatapp -o wide
```

The backend Service is a ClusterIP Service named `chatapp-backend` on TCP port `5001`. It is intended for in-cluster access, including the frontend reverse proxy.

### 6. Deploy the frontend

The frontend image is built with Node.js and served by Nginx on port `80`. Its Nginx configuration forwards `/api` and `/socket.io` traffic to the `chatapp-backend` Service on port `5001`.

Apply the frontend Service and Deployment:

```bash
kubectl apply -f frontend/service.yaml
kubectl apply -f frontend/deployment.yaml
```

Check the rollout and frontend Service endpoints:

```bash
kubectl rollout status deployment/chatapp-frontend -n chatapp
kubectl get pods,service,endpoints -n chatapp -o wide
```

The frontend Deployment uses two replicas, the commit-based image tag `cf77b5f`, and `imagePullPolicy: IfNotPresent`. The frontend Service is a ClusterIP Service on TCP `80`; external traffic reaches it through the F5 NGINX Ingress Controller.

## External access

The public demo hostname is `mychatapp.mywire.org` and points to the worker's current public IPv4 address through Dynu Dynamic DNS. With TCP `30080` allowed to the worker in the AWS security group, access the application at:

`http://mychatapp.mywire.org:30080`

The F5 NGINX Ingress Controller is the public entry point for ChatApp. Its HTTP listener is exposed through NodePort TCP `30080`; the ChatApp master/minion Ingress pair routes `/` to `chatapp-frontend:80`, and `/api` plus `/socket.io` to `chatapp-backend:5001`. The public demo URL is `http://mychatapp.mywire.org:30080`. The app endpoint is HTTP-only; do not use real or sensitive credentials on this endpoint. Argo CD is separate from the ChatApp Ingress and is exposed through `argocd-server-nodeport` on TCP `30444` at `https://<WORKER-PUBLIC-IP>:30444/argocd/`. Verify the actual AWS Security Group source range and TLS certificate before describing Argo CD access as secured; the user's policy is to restrict admin UI ports to the current PC public IPv4 `/32` before interviews/demos.

## Verification

Check the workload:

```bash
kubectl get all -n chatapp
kubectl get pvc -n chatapp
kubectl get pv chatapp-pv
```

Inspect backend health and logs:

```bash
kubectl logs deployment/chatapp-backend -n chatapp
kubectl describe deployment chatapp-backend -n chatapp
```

The backend liveness probe checks the HTTP health endpoint. Its readiness probe checks that the endpoint reports the database as connected, so the Pod is removed from ready Service endpoints if database connectivity is lost.

## Important operational notes

- MongoDB uses a local PersistentVolume on `k8s-worker-1`. This is not shared or replicated storage. Loss of the worker or its underlying disk can result in data loss; maintain separate backups.
- The PV reclaim policy is `Retain`. This does not provide backup or disaster recovery.
- The backend Deployment currently uses one replica. The application's Socket.IO in-memory state is not configured with a shared adapter, so do not scale replicas without addressing cross-replica socket state and session behaviour.
- The backend image uses a commit-based tag and `imagePullPolicy: IfNotPresent`. Do not overwrite an existing commit tag; publish a new tag for each changed image.
- The F5 NGINX Ingress Controller is exposed through NodePort `30080`; the frontend, backend, and MongoDB Services remain ClusterIP and are reached through Kubernetes service routing.
- Cloudinary-dependent image upload functionality requires separately configured Cloudinary credentials. No Cloudinary credentials are stored in this repository.

## Security

- Never commit real credentials, Kubernetes Secret values, kubeconfig files, certificates, bootstrap tokens, or join commands containing live credentials.
- Commit only placeholder `.env.example` files.
- Restrict SSH and Kubernetes API access to trusted sources.
- Kubernetes Secret data is base64-encoded by default, not encrypted merely because it is a Secret. Protect API access and configure encryption at rest for production clusters.


## Argo CD GitOps management

The Argo CD Application `chatapp` is defined in `argocd/chatapp-application.yaml`. It watches this repository's `main` branch and renders an explicit allow-list of backend, frontend, MongoDB Deployment/Service, and ChatApp Ingress manifests. It deliberately excludes manually managed Secrets, namespace creation, MongoDB PV/PVC/StorageClass, Argo CD resources, and F5 Helm configuration.

The Application has **automated sync and self-heal enabled**, with pruning deliberately disabled (`prune: false`, `Prune=false`). On 2026-12-26, automated sync was verified by committing a ConfigMap label change and observing Argo CD apply it without manual intervention. Self-heal was verified by changing an existing Git-managed label on the live ConfigMap; controller logs showed `Synced -> OutOfSync`, an automated sync, and `OutOfSync -> Synced`, and the Git-defined label value was restored. The Application was subsequently `Synced` / `Healthy`. See `PROJECT-STATUS.md` for the detailed test evidence. Prune behavior was not tested, at the user's request.

### F5 Ingress health assessment note

The live Argo CD ConfigMap `argocd-cm` has a custom Lua health assessment for `networking.k8s.io/Ingress`. It reports Healthy when the Ingress class is `chatapp-nginx` and the F5 mergeable-ingress annotation is `master` or `minion`. This check validates expected configuration metadata; it does not independently query F5 runtime acceptance. F5 acceptance was separately confirmed by normal `AddedOrUpdated` events for both ChatApp Ingress resources.

This customization is currently a manual live-cluster change, not a manifest managed by the ChatApp Application. Do not assume a fresh cluster will contain it. The live backup was saved on the control-plane as `~/chatapp-gitops/argocd-cm-backup.yaml`; it is not a repository manifest.


### Automated sync and self-heal verification

The `chatapp` Argo CD Application uses automated sync with self-heal enabled and pruning disabled. Both automated sync and self-heal were verified on 2026-12-26. The self-heal test changed the existing Git-managed `gitops-test` label on `chatapp-backend-config`; Application Controller logs recorded `Synced -> OutOfSync`, automated sync, and `OutOfSync -> Synced`, and the desired Git value was restored. A temporary `manual-change` label was removed after testing. The remaining `gitops-test=autosync-demo` label is intentionally retained as the Git-managed demonstration label. Prune was not tested. See `PROJECT-STATUS.md` and `CLAUDE-PROJECT-HANDOFF.md` for detailed evidence.
