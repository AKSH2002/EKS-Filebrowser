# Create IAM Policy JSON (FileBrowserS3AccessPolicy)

Policy JSON - `FileBrowserS3AccessPolicy.json`:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "s3:ListBucket",
        "s3:GetBucketLocation"
      ],
      "Resource": ["arn:aws:s3:::filebrowser-storage-aksh"]
    },
    {
      "Effect": "Allow",
      "Action": [
        "s3:GetObject",
        "s3:PutObject",
        "s3:DeleteObject"
      ],
      "Resource": ["arn:aws:s3:::filebrowser-storage-aksh/*"]
    }
  ]
}
```

Create the IAM policy:

```bash
aws iam create-policy --policy-name FileBrowserS3AccessPolicy --policy-document FileBrowserS3AccessPolicy.json
```

This policy grants bucket-level read/list permissions and object-level read/write/delete on `filebrowser-storage-aksh`.
