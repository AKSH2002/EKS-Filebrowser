## Issues Encountered & Resolution Approach

Deploying FileBrowser on Amazon EKS with S3 storage using IRSA and CSI drivers involved overcoming several common and cluster-specific challenges during setup and operation:

### 1. Pod Scheduling Failures & Node Capacity Constraints
- **Issue:** Pods including FileBrowser and CoreDNS stayed stuck in the `Pending` or `ContainerCreating` state.
- **Cause:** The default node group size and instance types (e.g., t3.micro) had limited pod capacity, and all nodes were fully utilized.
- **Resolution:** Increased node group size and switched to larger instance types (t3.small or t3.medium). Cleaned up unused pods to free capacity. Verified node resources via `kubectl describe node`.

### 2. Instance Type Selection and Free Tier Constraints

- **Issue:** After resolving pod capacity limitations by increasing node size to `t3.medium`, the cluster deployment failed due to unexpected AWS billing concerns.
- **Cause:** The AWS Free Tier only covers usage of `t3.micro` or `t2.micro` instances. Using `t3.medium` (or larger instance types) is outside Free Tier benefits and incurs cost immediately.
- **Impact:** Attempting to use `t3.medium` nodes leads to unplanned charges, and if not budgeted, may cause operations to halt or be unsustainable.
- **Resolution:**
  - Reverted to using `t3.micro` instances exclusively that are covered by the Free Tier.
  - Increased the node count to 8-10 nodes with `t3.micro` instances to scale horizontally while remaining within Free Tier constraints.


### 3. Persistent Volume Claims Stuck in Pending
- **Issue:** EBS-backed PVCs could not provision volumes, blocking pod startup.
- **Cause:** Missing or incorrectly installed AWS EBS CSI driver prevented dynamic volume provisioning.
- **Resolution:** Installed AWS EBS CSI driver using official kustomize manifests. Verified driver pods running and healthy. Post-install PVCs successfully bound.

### 4. IAM Roles for Service Accounts (IRSA) Authentication Failures (403 Errors)
- **Issue:** Pods got `403 Forbidden` errors calling S3 for storage access.
- **Cause:** IAM Role trust policy lacked the required `sub` restriction limiting assume-role to specific Kubernetes service account.
- **Resolution:** Updated trust policy with exact service account and namespace in the `sub` condition. Confirmed matching service account annotation and OIDC provider.

### 5. S3 CSI Driver Volume Mount Failures
- **Issue:** S3 PersistentVolumes failed to mount or caused pod startup delays.
- **Cause:** 
  - Missed or partial installation of the Mountpoint S3 CSI driver components including external-attacher and RBAC.
  - Invalid mount options (e.g. using AWS region in `mountOptions`) caused driver errors.
- **Resolution:** Fully deployed S3 CSI driver pods using kustomize manifest overlay from the official AWS Labs repository. Corrected PersistentVolume manifest mountOptions to only include allowed flags (`allow-delete`, `allow-other`). Recreated PV/PVC and redeployed application pods.

### 6. Kubernetes Resource and RBAC Configuration Mismatches
- **Issue:** Some permissions issues caused CSI drivers or pods to malfunction.
- **Cause:** Missing ClusterRoleBinding or ServiceAccount role association prevented pods from assuming roles or mounting volumes.
- **Resolution:** Verified and recreated RBAC roles and bindings for both EBS and S3 CSI drivers as per official AWS guidelines.

### 7. Cluster Networking and Endpoint Access
- **Issue:** pods could not reach AWS APIs to communicate for role assumption or storage.
- **Cause:** Private clusters without proper VPC endpoints or restrictive security groups.
- **Resolution:** Configured VPC endpoints for S3, STS, and EKS APIs where needed or enabled public access correctly for API endpoints.

---

### Lessons Learned and Recommendations

- Always verify node pod capacity limits based on instance sizes and scale node groups accordingly.
- Carefully plan instance types based on Free Tier and budget.
- Ensure IRSA trust policies strictly include the `sub` field specifying the correct service account.
- Use official AWS manifests for CSI drivers and confirm all components (controller, node, external-attacher) are healthy.
- Regularly check CSI driver logs for errors to quickly identify permission or configuration issues.
- Use Kubernetes events and pod descriptions (`kubectl describe pod`) to find scheduling and mounting issues.
- Test your PersistentVolumes and PersistentVolumeClaims separately before deploying dependent workloads.

