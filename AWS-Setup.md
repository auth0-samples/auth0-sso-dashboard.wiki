In this article you will find details on how to setup your AWS environment for the SSO Dashboard app.

## Initial Configuration
Set the following environmental variables in the `.env` file to begin the setup. The bucket can be any name you would like and the region should be chosen based on where your users are located or other business reasons.

| Name | Type | Description |
|———|———|——————|
AWS_S3_BUCKET | String | The name of the S3 bucket where you will host your app. Must conform to [S3 naming rules](http://docs.aws.amazon.com/AmazonS3/latest/dev/BucketRestrictions.html). |
AWS_REGION | String | The region where your S3 bucket will be located. Must be a [valid AWS S3 region](http://docs.aws.amazon.com/general/latest/gr/rande.html#s3_region). |

## IAM

…

## S3
This app uses S3 for several purposes. The first is to host the actual application. Second, is to store runtime data in JSON blobs. Finally, we host the webtasks that will be run on Webtask.io as private S3 blobs.

You can either create the bucket yourself or you can run the following script. The script requires all the above environmental variables to be set correctly.

```bash
gulp create-s3-bucket
```

> Note: If you create the bucket manually, you must set it to public read so you can host the site there.

## Cloudfront
In order to give your app better performance and to serve the site over HTTPS we will use Cloudfront as the CDN. You will need to setup a new Cloudfront distribution and configure your S3 account as the edge. You can find instructions on how to setup Cloudfront on [Amazon’s docs](http://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/distribution-web-creating.html). 

> Note: By default Cloudfront supports HTTPS when using https://distrubution-id.cloudfront.net. If you want your own domain you will need to add a [custom certificate](http://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/SecureConnections.html#CNAMEsAndHTTPS).



