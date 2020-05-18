## Configure s3 profile

1. Run `aws configure --profile serratus-web-admin`
2. Input Access Key ID and Secret Access Key


## Sync files to S3 bucket

```
aws s3 sync --profile serratus-web-admin dist/ s3://serratus.io/dist/
```