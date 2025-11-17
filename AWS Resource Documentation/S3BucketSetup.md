# Create and Configure S3 Bucket

Create S3 bucket:

```bash
aws s3api create-bucket   --bucket filebrowser-storage-aksh   --region us-east-1
```

Configure Block Public Access settings to restrict public access:

```bash
aws s3api put-public-access-block --bucket filebrowser-storage-aksh --public-access-block-configuration '{
  "BlockPublicAcls": true,
  "IgnorePublicAcls": true,
  "BlockPublicPolicy": true,
  "RestrictPublicBuckets": true
}'
```

Explanation:
These settings ensure the bucket is private by default and conform to AWS security best practices for private buckets.
