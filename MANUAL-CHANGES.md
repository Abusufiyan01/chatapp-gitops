# Manual Infrastructure Changes

This document records infrastructure configurations that were performed manually and must be reproduced during infrastructure recreation.

## 1. Kubernetes Worker Node

**Node name:** `k8s-worker-1`

MongoDB uses local persistent storage on this worker node.

## 2. MongoDB Storage Directory

**Directory:**

`/mnt/chatapp-mongodb`

**Configuration:**

- Owner UID: `999`
- Group GID: `999`
- Permissions: `700`

MongoDB uses this directory through a Kubernetes local PersistentVolume.

## 3. Kubernetes PersistentVolume

The PersistentVolume `chatapp-pv` uses:

- Storage path: `/mnt/chatapp-mongodb`
- Storage capacity: 5Gi
- Access mode: ReadWriteOnce
- Reclaim policy: Retain
- StorageClass: `chatapp-local`
- Node affinity: `k8s-worker-1`

The PV is tied to this specific worker node.

## 4. Terraform Reproduction Requirements

During future Terraform implementation, EC2 user data or an equivalent provisioning mechanism must:

1. Prepare the MongoDB storage directory.
2. Assign ownership UID/GID 999.
3. Set directory permissions to 700.
4. Ensure the Kubernetes worker node hostname matches `k8s-worker-1`, or update the PV node affinity accordingly.
5. Ensure the storage directory exists before MongoDB is scheduled.

## 5. Important Limitation

This is local storage, not network-attached shared storage.

If the worker node or its underlying storage is lost, MongoDB data may be lost.

The PersistentVolume reclaim policy is `Retain`, but this does not replace backups.