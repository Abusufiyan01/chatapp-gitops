# Argo CD Custom Ingress Health Configuration

## Purpose

This directory stores the custom Argo CD health assessment configuration for F5 NGINX Mergeable Ingress resources.

Argo CD does not automatically understand the health status of our F5 NGINX Ingress resources. The custom Lua health check reports:

- **Healthy:** When the Ingress class is `chatapp-nginx` and the mergeable Ingress annotation is `master` or `minion`.
- **Progressing:** When these expected values are not present.

**Limitation:** This health check validates Kubernetes metadata. It does not independently verify whether the F5 NGINX controller has accepted the Ingress configuration.

## Files

- `argocd-cm-resource-customizations-patch.yaml`: Stores the custom ConfigMap data patch.

## Recovery procedure

If the custom configuration is missing after an Argo CD rebuild:

1. Ensure Argo CD is installed and the `argocd-cm` ConfigMap exists.
2. Navigate to the GitOps repository on the Kubernetes control-plane.
3. Pull the latest Git changes:

   ```bash
   git pull origin main
   ```

4. Apply the patch:

   ```bash
   kubectl patch configmap argocd-cm -n argocd \
     --type merge \
     --patch-file platform/argocd/argocd-cm-resource-customizations-patch.yaml
   ```

5. Verify the configuration:

   ```bash
   kubectl get configmap argocd-cm -n argocd \
     -o go-template='{{index .data "resource.customizations"}}'
   ```

6. Verify the ChatApp Application:

   ```bash
   kubectl get applications chatapp -n argocd
   ```

## Important notes

- Do not replace the complete `argocd-cm` ConfigMap with a partial manifest.
- Use a merge patch to preserve other Argo CD configuration settings.
- This configuration is platform-level configuration and is intentionally outside the ChatApp Application's GitOps ownership.
- Review this patch if the F5 Ingress class or mergeable Ingress annotations change.
