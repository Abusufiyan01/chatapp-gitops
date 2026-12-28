# ChatApp DevOps Project — Current Handoff

**Last verified project milestone:** 2026-12-26  
**Repository:** `Abusufiyan01/chatapp-gitops`  
**Application repository:** `Abusufiyan01/full-stack_chatApp`

## Instructions for the next assistant

- Continue from the current state below; do not ask the user to repeat known project context.
- The user is learning hands-on. Give one small step at a time, explain each command the first time it is introduced, identify where it runs, and wait for the user's output before proceeding.
- Do not make GitHub, repository, documentation, AWS, Jenkins, or Kubernetes changes unless the user explicitly asks you to do so. When explicitly asked to make a change, verify the result.
- Do not provide complete ready-to-copy Jenkinsfiles/YAML by default. Help the user write and understand the relevant parts.
- Never request or expose secret values, tokens, kubeconfig data, or private keys.
- Distinguish verified state from assumptions. Check live state before operational changes.
- Keep this file concise. Put dated historical milestones and superseded decisions in [DECISION-LOG.md](DECISION-LOG.md).

## Project goal

Build a portfolio-quality, low-additional-cost DevOps delivery platform around the existing ChatApp. The work focuses on CI/CD, containers, Kubernetes, GitOps, infrastructure automation, security scanning, and monitoring—not application feature development.

Repositories:
- Application and Jenkins pipeline: [full-stack_chatApp](https://github.com/Abusufiyan01/full-stack_chatApp)
- Kubernetes manifests and operations: [chatapp-gitops](https://github.com/Abusufiyan01/chatapp-gitops)

## Current architecture

- AWS EC2 kubeadm cluster in `ap-south-1`: control plane `k8s-control-plane` (private IP `172.31.41.228`) and worker `k8s-worker-1` (private IP `172.31.34.18`).
- Kubernetes v1.37.4, containerd 2.2.2, Calico v3.33.1. Both nodes were last reported Ready in the Dec 26 checks.
- Namespace: `chatapp`.
- MongoDB: Service `mongo:27017`; 5Gi local PV/PVC on `k8s-worker-1`; storage is node-local and is not a backup or HA solution.
- Backend: Deployment/Service `chatapp-backend`, port 5001, one replica. Readiness checks database connectivity. Do not scale without addressing Socket.IO shared state/session behaviour.
- Frontend: Deployment/Service `chatapp-frontend`, port 80, two replicas.
- F5 NGINX Ingress Controller (Helm release `nginx-ingress`, chart 2.9.2, controller 5.8.2) watches only namespace `chatapp`. ChatApp master/minion Ingress routes `/` to frontend and `/api`, `/socket.io` to backend.
- ChatApp public demo: `http://mychatapp.mywire.org:30080` (HTTP-only; do not use sensitive credentials).
- Argo CD v3.6.7 is separate from F5. Its NodePort Service is `argocd-server-nodeport`, TCP 30444, with base path `/argocd/`. The last verified URL pattern was `https://<WORKER-PUBLIC-IP>:30444/argocd/`; public IP can change and trusted TLS was not established.
- Dynu DDNS updater runs on the worker and follows its public IPv4 changes.

## GitOps and Argo CD state

- Application `chatapp` lives in namespace `argocd`, watches this repository's `main` branch, path `.`, with recursive rendering and an explicit include allow-list.
- Automated sync and `selfHeal: true` are enabled. Pruning is deliberately disabled (`prune: false`, `Prune=false`).
- Auto-Sync and Self-Heal were both verified on 2026-12-26. The Git-managed test label `gitops-test=autosync-demo` remains intentionally present.
- The Application does not manage Secrets, namespace creation, MongoDB PV/PVC/StorageClass, Argo CD resources, or F5 Helm values.
- A custom Ingress health Lua rule exists only in the live `argocd-cm` ConfigMap. It checks expected Ingress class/annotation metadata, not F5 runtime acceptance. It is not yet stored declaratively in Git.
- Prune was not tested because the user explicitly skipped that demonstration.

## Current image references

The last documented manifest tags were:
- Backend: `abusufiyan70/chatapp-backend:070dfff`
- Frontend: `abusufiyan70/chatapp-frontend:cf77b5f`

These differ. Re-read the current manifest files before making pipeline changes; tags may have changed since this snapshot. Future deployments should use immutable source-commit-based tags.

## Next work

1. Persist the Argo CD Lua health customization declaratively, outside the ChatApp Application's ownership scope, with a safe installation/recovery procedure.
2. Clean up/document the local Helm chart archive and ignore pattern.
3. Integrate Jenkins → GitOps: after all checks and image pushes succeed, Jenkins updates the image tags in this repository; Argo CD deploys from Git. Do not put Kubernetes credentials in Jenkins and do not deploy with `kubectl` from Jenkins.
4. Verify end-to-end deployment and demonstrate rollback with a Git revert.
5. Continue with monitoring, Terraform, and final reliability/security verification.

## Security and operational cautions

- Jenkins has Docker socket access; treat it as a high-value administrative service. Argo CD also has significant cluster permissions.
- Do not claim admin ports are private or restricted to a known CIDR without checking actual Docker bindings, host listeners, and AWS Security Group rules.
- SSH tunnelling is a recommended option to evaluate for admin UIs, but it is not recorded as implemented. The user's changing hotspot IP was a reason for preferring direct browser access previously.
- Never commit real `.env` files, Kubernetes Secret values, kubeconfig files, certificates, bootstrap tokens, or live join credentials.
- Kubernetes Secret values are base64-encoded by default; this alone is not encryption at rest.
- MongoDB local PV is not replicated. Maintain backups.
- Verify current node, Pod, image, Service, ingress, and security-group state before operational changes.
