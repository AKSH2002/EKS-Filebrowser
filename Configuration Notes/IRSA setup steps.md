
# Configuration Notes

## 1. IAM Roles for Service Account (IRSA) Setup

- Ensure EKS cluster has an OIDC provider linked:
  ```bash
  aws eks describe-cluster --name fb-eks --query "cluster.identity.oidc.issuer" --output text
  ```
- Associate OIDC provider with cluster if missing:
  ```bash
  eksctl utils associate-iam-oidc-provider --cluster fb-eks --region us-east-1 --approve
  ```

## 2. Follow IAM Role Configuration document to create IAM role for IRSA with proper trust policy restricting role to the specific serviceaccount:


### Commands Summary

```bash
# Associate OIDC provider
eksctl utils associate-iam-oidc-provider --cluster fb-eks --region us-east-1 --approve

# Create IAM role (via aws iam create-role) with trust policy
# Attach S3 access IAM policy to role

# Edit serviceaccount yaml to include annotation:
# eks.amazonaws.com/role-arn: <IAM_ROLE_ARN>
# eg. In my case it is - "arn:aws:iam::180412863549:role/EKSFileBrowserS3IRSA"
```
