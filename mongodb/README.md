# MongoDB Kubernetes Secret Setup

## Purpose

MongoDB requires root credentials to enable authentication. These credentials are stored in a Kubernetes Secret named `mongo-root-credentials` in the `chatapp` namespace.

Actual credentials must never be committed to Git.

## Prerequisites

- Kubernetes cluster is running.
- The `chatapp` namespace exists.
- `kubectl` is configured on the control-plane node.
- Run the commands in this guide from the `mongodb/` directory of the cloned GitOps repository on the control-plane node.

## 1. Prepare credentials

Copy the example environment file:

```bash
cp mongo-secret.env.example mongo-secret.env
```

Edit `mongo-secret.env` and replace the placeholder values with strong credentials. Do not paste the values into chat or terminal output.

## 2. Create the Kubernetes Secret

```bash
kubectl create secret generic mongo-root-credentials \
  --from-env-file=mongo-secret.env \
  -n chatapp
```

## 3. Verify Secret creation

```bash
kubectl get secret mongo-root-credentials -n chatapp
```

The Secret should contain two data keys. Do not display or commit the actual credential values.

## 4. Remove the temporary credentials file

```bash
rm -f mongo-secret.env
```

If `shred` is unavailable, remove the file using an appropriate method for the operating system. Note that deletion from a filesystem is not a substitute for secure credential handling.

## Important

- Never commit `mongo-secret.env`.
- Never store real passwords in Git.
- The example file contains placeholders only.
- Recreate the Secret before deploying MongoDB on a rebuilt cluster.
- The MongoDB root Secret is separate from the least-privileged application database credentials used by the backend.
