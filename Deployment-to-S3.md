## Configure AWS profile

1. Run `aws configure --profile serratus-web-admin`
2. Input Access Key ID and Secret Access Key


## Sync build files to S3 bucket

```
npm run build
aws s3 sync --profile serratus-web-admin dist/ s3://serratus.io/
```

## Links

- https://s3.console.aws.amazon.com/s3/buckets/serratus.io/?region=us-west-2
- https://docs.aws.amazon.com/AmazonS3/latest/dev/EnableWebsiteHosting.html
- https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/RoutingToS3Bucket.html
- HTTPS: https://aws.amazon.com/premiumsupport/knowledge-center/cloudfront-serve-static-website/
- URL redirect from `www.serratus.io` to `serratus.io` https://forums.aws.amazon.com/thread.jspa?threadID=172943
    - note: this only works for HTTP (S3 does not support HTTPS)