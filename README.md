# OpenShift NFS CSI Driver — VM Snapshot Fix

## Problem

VirtualMachineSnapshot creation fails with `archive/tar: write too long` when using the NFS CSI driver (v4.13.2) on OpenShift Virtualization with sparse qcow2 disk images.

## Symptoms

- `oc virt snapshot create <vm> <name>` creates a VirtualMachineSnapshot resource
- Snapshot phase remains `InProgress` indefinitely
- VolumeSnapshotContent eventually fails with:

```
E0629 00:18:33.286443 1 utils.go:116] GRPC error: rpc error: code = Internal desc = failed to create archive for snapshot: walking source directory: packing file /tmp/pvc-.../disk.img: archive/tar: write too long
```

- Secondary failure: `Operation cannot be fulfilled on persistentvolumeclaims` (PVC finalizer race condition with CDI controller)

## Environment

- OpenShift 4.21.15
- OpenShift Virtualization (KubeVirt)
- NFS CSI Driver v4.13.2 (`registry.k8s.io/sig-storage/nfsplugin:v4.13.2`)
- StorageClass: `nfs-csi` (provisioner: `nfs.csi.k8s.io`)
- VM disk images: qcow2 format (sparse files)

## Root Cause

The NFS CSI driver's `CreateSnapshot` implementation archives PVC data using Go's built-in `archive/tar` package by default (`--use-tar-command-in-snapshot=false`).

Go's `archive/tar` creates tar headers with the file's **apparent size** (from `os.Stat` / `FileInfo.Size()`). For sparse qcow2 disk images:

| Property | Value |
|---|---|
| Apparent size (stat) | 100 GiB |
| Actual data on disk | ~25 GiB |

When `io.Copy` writes the file content, it produces fewer bytes than the declared size in the tar header. The Go tar writer detects this mismatch and returns `archive/tar: write too long`.

**The system `tar` command handles sparse files correctly** — it reads the actual file content and writes the correct number of bytes to the archive.

## Fix

Change the NFS CSI driver deployment flag from `--use-tar-command-in-snapshot=false` to `--use-tar-command-in-snapshot=true`.

### Step 1: Patch the deployment

```bash
oc patch deployment csi-nfs-controller -n csi-driver-nfs --type=json \
  -p='[{"op":"replace","path":"/spec/template/spec/containers/4/args/8","value":"--use-tar-command-in-snapshot=true"}]'
```

### Step 2: Wait for rollout

```bash
oc rollout status deployment/csi-nfs-controller -n csi-driver-nfs --timeout=120s
```

### Step 3: Verify the flag

```bash
oc get deployment csi-nfs-controller -n csi-driver-nfs \
  -o jsonpath='{.spec.template.spec.containers[4].args[8]}'
# Expected: --use-tar-command-in-snapshot=true
```

### Step 4: Retry the snapshot

```bash
oc virt snapshot create <vm-name> <snapshot-name> -n <namespace>
```

Or create the manifest directly if the `virt` plugin is unavailable:

```yaml
apiVersion: snapshot.kubevirt.io/v1beta1
kind: VirtualMachineSnapshot
metadata:
  name: my-snapshot
  namespace: virt-windows
spec:
  source:
    apiGroup: kubevirt.io
    kind: VirtualMachine
    name: my-vm
```

### Step 5: Monitor progress

```bash
# Check snapshot phase
oc get vmsnapshot <name> -n <namespace> -o jsonpath='{.status.phase}'

# Check underlying volume snapshots
oc get volumesnapshots -n <namespace>

# Check NFS CSI driver logs for progress
oc logs -l app=csi-nfs-controller -n csi-driver-nfs -c nfs --since=10m \
  | grep -i 'CreateSnapshot\|tar'
```

## Verification

After the fix, the NFS CSI driver logs should show the system `tar` command being used:

```
I0629 10:44:56.026837 1 controllerserver.go:398] tar /tmp/pvc-.../disk.img -> /tmp/snapshot-.../pvc-....tar.gz
```

The snapshot file grows steadily as the archive is created. For a ~25 GB disk, expect ~100 minutes depending on NFS throughput.

## PVC Finalizer Race Condition (Secondary Issue)

You may also see `Operation cannot be fulfilled on persistentvolumeclaims` errors. This is a transient race condition between the snapshot controller adding protection finalizers and the CDI controller modifying PVC annotations for disk image verification. The snapshot controller retries automatically — this is not a blocking failure.

## References

- [NFS CSI Driver — Snapshot Parameters](https://github.com/kubernetes-csi/csi-driver-nfs/blob/master/docs/driver-parameters.md)
- [NFS CSI Driver — CreateSnapshot implementation](https://github.com/kubernetes-csi/csi-driver-nfs/blob/v4.13.2/pkg/nfs/controllerserver.go)
- [NFS CSI Driver — TarPack function](https://github.com/kubernetes-csi/csi-driver-nfs/blob/v4.13.2/pkg/nfs/nfs.go)
- [KubeVirt VirtualMachineSnapshot CRD](https://kubevirt.io/user-guide/virtual_machines/snapshot_and_restore/)
