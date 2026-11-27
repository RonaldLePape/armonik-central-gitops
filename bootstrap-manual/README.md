# Manual `ArmoniKGitopsSynchronizer` Bootstrap

This directory contains resources that must be applied **manually once** when initializing a new IDP platform.

These manifests must not be managed by Argo CD.

## Why is this manifest not managed by GitOps?

`ArmoniKGitopsSynchronizer` is a coordination object used to ask the IDP Controller to synchronize the Argo CD `armonik` Application to a specific Git revision.

After bootstrap, the following field:

```yaml
spec:
  requestedRevision: ...
```

is updated dynamically by the platform workflow, typically after an automatically merged Pull Request.

If this resource were itself managed by Argo CD, Argo CD could reapply an older `requestedRevision` value and conflict with the synchronization workflow.

The associated CRD and RBAC resources remain managed normally through GitOps.

---

## Prerequisites

Before creating the `ArmoniKGitopsSynchronizer` object:

1. Argo CD must be installed.
2. The Argo CD `armonik` Application must exist.
3. The `armonik` Application must have completed at least one successful synchronization.
4. The `ArmoniKGitopsSynchronizer` CRD must be installed.
5. The IDP Controller must be running.

Verify that the CRD exists:

```bash
kubectl get crd armonikgitopssynchronizers.platform.ronald.dev
```

Verify that the Argo CD Application exists:

```bash
kubectl -n argocd get application armonik
```

---

## 1. Retrieve the revision currently synchronized by Argo CD

Run:

```bash
kubectl -n argocd get application armonik \
  -o jsonpath='{.status.sync.revision}{"\n"}'
```

Example output:

```text
64e599d754d57f5f2223b01d97d3192e1d171f8b
```

This value is the Git commit currently synchronized by the Argo CD `armonik` Application.

---

## 2. Prepare the bootstrap manifest

The `armonik-gitops-synchronizer.yaml` file contains the following template:

```yaml
apiVersion: platform.ronald.dev/v1alpha1
kind: ArmoniKGitopsSynchronizer
metadata:
  name: armonik
spec:
  application: armonik
  requestedRevision: "<SHA-currently-deployed-by-ArgoCD>"
  requestId: "bootstrap"
```

Replace:

```text
<SHA-currently-deployed-by-ArgoCD>
```

with the revision obtained in the previous step.

Example:

```yaml
apiVersion: platform.ronald.dev/v1alpha1
kind: ArmoniKGitopsSynchronizer
metadata:
  name: armonik
spec:
  application: armonik
  requestedRevision: "64e599d754d57f5f2223b01d97d3192e1d171f8b"
  requestId: "bootstrap"
```

---

## 3. Create the object

From the repository root:

```bash
kubectl apply -f bootstrap-manual/armonik-gitops-synchronizer.yaml
```

Expected output:

```text
armonikgitopssynchronizer.platform.ronald.dev/armonik created
```

---

## 4. Verify the synchronization state

Run:

```bash
kubectl get ags armonik
```

The `ags` short name refers to `ArmoniKGitopsSynchronizer`.

After reconciliation by the IDP Controller, the expected state is similar to:

```text
NAME      APPLICATION   REQUESTED                                  OBSERVED                                   PHASE
armonik   armonik       64e599d...                                 64e599d...                                 Synced
```

To inspect the complete object:

```bash
kubectl get ags armonik -o yaml
```

The status should contain values similar to:

```yaml
status:
  observedRevision: "64e599d754d57f5f2223b01d97d3192e1d171f8b"
  lastAttemptedRevision: "64e599d754d57f5f2223b01d97d3192e1d171f8b"
  phase: Synced
```

---

## Runtime workflow after bootstrap

Once the object has been created, this bootstrap manifest should normally not be applied again.

The nominal workflow becomes:

```text
Backstage
   ↓
Generate Git change
   ↓
Pull Request
   ↓
Automatic merge
   ↓
New Git SHA becomes available
   ↓
Update ArmoniKGitopsSynchronizer.spec.requestedRevision
   ↓
IDP Controller
   ↓
Request synchronization of Application/armonik
   ↓
Argo CD
   ↓
Synchronize the requested Git revision
   ↓
IDP Controller observes successful synchronization
   ↓
status.observedRevision = spec.requestedRevision
status.phase = Synced
```

`requestedRevision` therefore represents the desired Git revision, while `observedRevision` represents the latest revision that the IDP Controller has confirmed as successfully synchronized by Argo CD.

---

## Important

The `bootstrap-manual/` directory must remain **outside all paths watched by Argo CD Applications**.

In particular, `armonik-gitops-synchronizer.yaml` must not be moved into:

```text
environments/local/platform/core/
```

because Argo CD would then continuously reconcile the bootstrap value of `requestedRevision`, potentially overwriting the revision dynamically requested by the platform workflow.