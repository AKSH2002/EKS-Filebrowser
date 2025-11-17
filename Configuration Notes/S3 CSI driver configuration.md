

## S3 CSI Driver Configuration

- Install the Mountpoint for Amazon S3 CSI driver:
  ```bash
  kubectl apply -k "github.com/awslabs/mountpoint-s3-csi-driver/deploy/kubernetes/overlays/stable/"
  ```
- Verify installation by checking pods in the kube-system namespace:
  ```bash
  kubectl get pods -n kube-system -l app.kubernetes.io/name=s3-csi-driver
  ```
- The essential components include:
  - s3-csi-controller (deployment)
  - s3-csi-node (daemonset)
  - CSI driver CRDs
- Create PersistentVolume (PV) and PersistentVolumeClaim (PVC) for your S3 bucket with the correct
  mount options - Provide Manifest files for that in Manifest folder.

### Common troubleshooting steps

- Check CSI driver pods are running without restarts or errors.
- Ensure RBAC roles and bindings for CSI driver controller and nodes are created.
- Check logs of s3-csi-controller for error messages.
- Recreate PV/PVC if modify driver or bucket configuration.

