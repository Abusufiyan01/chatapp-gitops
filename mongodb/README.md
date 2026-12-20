# MongoDB Kubernetes Secret Setup

## Purpose

MongoDB requires root credentials to enable authentication.

These credentials are stored in a Kubernetes Secret named `mongo-root-credentials` in the `chatapp` namespace.

Actual credentials must never be committed to Git.

## Prerequisites

- Kubernetes cluster is running.
- The `chatapp` namespace exists.
- `kubectl` is configured on the control-plane node.

## 1. Prepare credentials

Copy the example environment file:

```bash
cp mongo-secret.env.example mongo-secret.env
```

Edit `mongo-secret.env` and replace the placeholder values with strong credentials.


### 2. Clarify the README working directory

Under **Prerequisites**, add:

```markdown
- Commands in this guide are run from the `mongodb/` directory on the control-plane node.
```

## 3. Create the Kubernetes Secret

```bash
kubectl create secret generic mongo-root-credentials \
  --from-env-file=mongo-secret.env \
  -n chatapp
```

## 4. Verify Secret creation

```bash
kubectl get secret mongo-root-credentials -n chatapp
```

The Secret should contain two data keys.

Do not display or commit the actual credential values.

## 5. Remove the temporary credentials file

```bash
rm -f mongo-secret.env
```

If `shred` is unavailable, remove the file securely using an appropriate method for the operating system.

## Important

- Never commit `mongo-secret.env`.
- Never store real passwords in Git.
- The example file contains placeholders only.
- Recreate the Secret before deploying MongoDB on a rebuilt cluster.