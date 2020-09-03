CNAME

- _3899ffe6bae7888f667211022b543293: ?
- _7da906d9c548ccda8654644459bbf999: AWS Amplify (us-east-1)
- _e7106b6faa8ac62481a70e9ee793d0c2:
    - *.serratus.io (us-west-2)
        - api.serratus.io: Flask EB backend LB (us-west-2)
    - *.serratus.io (us-east-1)
        - db.serratus.io: EF Core EB backend LB (us-east-1)
    - ~serratus.io (us-east-1)~
        - ~cloudfront (d38jm09e32ytek.cloudfront.net)~
- ~_4ea393532641bb16da91949358875a14:  www.serratus.io (us-east-1)~
    - ~cloudfront (d38jm09e32ytek.cloudfront.net)~

A

- serratus.io -> d1ztnzy8uscn9q.cloudfront.net (AWS Amplify internal CloudFront)
- ~www.serratus.io -> s3-website-us-west-2.amazonaws.com (S3 static hosting)~