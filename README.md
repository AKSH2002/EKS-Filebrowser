
# Architecture Explanation for FileBrowser on AWS EKS with S3 Integration

This document explains the high-level architecture and design of the FileBrowser deployment on AWS Elastic Kubernetes Service (EKS) using Amazon S3 for storage and IAM Roles for Service Accounts (IRSA) for secure AWS service access.

---
## Architecture Diagram

```
+------------+     +-------------------+       +-------------+
|   Clients  | --> | ELB Load Balancer | -->   | FileBrowser |
+------------+     +-------------------+       | Pods (IRSA) |
                                               +-------------+
                                                   |
                                                   v
                                 +--------------------------------+
                                 | Mounted S3 Bucket (CSI Driver) |
                                 +--------------------------------+
                                                |
                                                v
                                   +--------------------------+
                                   |    Amazon S3Storage      |
                                   | filebrowser-storage-aksh |
                                   +--------------------------+

```
--- 

## Components

- **AWS EKS Cluster:** The managed Kubernetes cluster hosting FileBrowser pods along with required system pods.
- **Node Group:** A group of EC2 instances (t3.micro in Free Tier) running your Kubernetes worker nodes.
- **IAM OIDC Provider:** Enables secure identity federation for Kubernetes pods to assume IAM roles using OIDC tokens.
- **IAM Role (EKSFileBrowserS3IRSA):** Roles with the least privilege allowing FileBrowser pods access to S3 without using node IAM roles.
- **FileBrowser Service Account:** Kubernetes service account annotated with the IAM role ARN for IRSA.
- **Amazon S3 Bucket:** The storage backend bucket (`filebrowser-storage-aksh`) used by the FileBrowser CSI driver to store files.
- **S3 CSI Driver (Mountpoint):** A Container Storage Interface driver installed on the cluster enabling mounting of S3 buckets as persistent volumes inside pods.
- **PersistentVolume & PersistentVolumeClaim:** Kubernetes resources representing the S3 bucket storage accessible to FileBrowser pods.
- **FileBrowser Deployment & Service:** Runs FileBrowser as a multi-replica application exposed via a LoadBalancer service.

---

## Data Flow and Security

- FileBrowser pods authenticate to AWS using IRSA, receiving temporary credentials scoped to S3 access.
- S3 CSI driver mounts the configured S3 bucket as a volume accessible at `/srv` inside the container.
- Database persistence is optionally implemented via an EBS backed PVC.
- External access to FileBrowser UI is provided by the LoadBalancer service endpoint.


