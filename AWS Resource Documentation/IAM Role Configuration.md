# Create IAM Role for IRSA (EKSFileBrowserS3IRSA)

Cluster's OIDC provider URL:

```bash
eksctl utils associate-iam-oidc-provider --cluster fb-eks --region us-east-1 --approve
```
IAM Role for service accounts (IRSA) - EKSFileBrowserS3IRSA

Note - (For this doc I have changed AccoutID)

IAM trust relationship JSON file `TrustPolicy.json`: 

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Federated": "arn:aws:iam::180412863549:oidc-provider/oidc.eks.us-east-1.amazonaws.com/id/A513ADCF3D9B52BC39F86D1F8EE43419"
      },
      "Action": "sts:AssumeRoleWithWebIdentity",
      "Condition": {
        "StringEquals": {
          "oidc.eks.us-east-1.amazonaws.com/id/A513ADCF3D9B52BC39F86D1F8EE43419:sub": "system:serviceaccount:filebrowser:filebrowser-sa",  
          "oidc.eks.us-east-1.amazonaws.com/id/A513ADCF3D9B52BC39F86D1F8EE43419:aud": "sts.amazonaws.com"
        }
      }
    }
  ]
}
```

Create the role:

```bash
aws iam create-role --role-name EKSFileBrowserS3IRSA --assume-role-policy-document TrustPolicy.json
```

Attach the policy created earlier to this role:

```bash
aws iam attach-role-policy --role-name EKSFileBrowserS3IRSA --policy-arn arn:aws:iam::180412863549:policy/FileBrowserS3AccessPolicy
```

This role is annotated on the Kubernetes ServiceAccount filebrowser-sa in namespace filebrowser for IRSA.
