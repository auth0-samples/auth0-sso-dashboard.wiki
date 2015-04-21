In this article you will find details on how to setup your AWS environment for the SSO Dashboard app.

## Initial Configuration
Set the following environmental variables in the `.env` file to begin the setup. The bucket can be any name you would like and the region should be chosen based on where your users are located or other business reasons.

| Name | Type | Description |
|------|------|-------------|
AWS_S3_BUCKET | String | The name of the S3 bucket where you will host your app. Must conform to [S3 naming rules](http://docs.aws.amazon.com/AmazonS3/latest/dev/BucketRestrictions.html). |
AWS_REGION | String | The region where your S3 bucket will be located. Must be a [valid AWS S3 region](http://docs.aws.amazon.com/general/latest/gr/rande.html#s3_region). |

## IAM

### Management User
In order for our deployment scripts to setup and manage our S3 resources we will need to create a user account for these services. In the [IAM console](https://console.aws.amazon.com/iam/home) perform the following steps:

1. Click users tab
1. Click "Create New Users"
1. Enter a username such as `sso_dashboard_service`
1. Click to see the user's credentials and record them in your `.env` file as the following keys.

  | Name | Type | Description |
  |------|------|-------------|
  |AWS_ACCESS_KEY_ID | String | The AWS Access Key Id for performing management functions on S3 and Cloudfront. |
  | AWS_SECRET_ACCESS_KEY | String | The secret access key for the management account. |

1. Next go to the user's details
1. Attach two policies to this user: `AmazonS3FullAccess` and `CloudFrontFullAccess`

### Auth0 SSO Setup
Next, we will setup AWS to accept Auth0 identities in order to provide delegation from AWS to Auth0. This will allow Auth0 to request and issue tokens to users based on their security roles as defined in Auth0. We will use this to grant regular users of this app a read-only S3 token and administrators the ability to read and write data on S3.

To setup AWS to do Delegation follow the [instructions here](https://auth0.com/docs/aws-api-setup). However, instead of the IAM policies that are specified in that document, you will want to use the following.

Two roles will be created `SSO_Dashboard_Admin` and `SSO_Dashboard_User`. Each of these users will have an IAM policy associated with it. 

* SSO_Dashboard_Admin => [SSO_Dashboard_Admin_Policy](https://github.com/auth0/auth0-sso-dashboard-sample/blob/master/iam/SSO_Dashboard_Admin_Policy.json)
* SSO_Dashboard_User => [SSO_Dashboard_User_Policy](https://github.com/auth0/auth0-sso-dashboard-sample/blob/master/iam/SSO_Dashboard_User_Policy.json)

You will also need to edit the trust relation for each role.

* SSO_Dashboard_Admin => [SSO_Dashboard_Admin_Trust](https://github.com/auth0/auth0-sso-dashboard-sample/blob/master/iam/SSO_Dashboard_Admin_Trust.json)
* SSO_Dashboard_User => [SSO_Dashboard_User_Trust](https://github.com/auth0/auth0-sso-dashboard-sample/blob/master/iam/SSO_Dashboard_User_Trust.json)

After you have configured the IAM roles and policies you will need to set the following variables in the `.env` file.

| Name | Type | Description |
|------|------|-------------|
AWS_IAM_PRINCIPAL | String | The IAM principle for the SSO identity. Called Provider ARN in the identity provider configuration.|
AWS_IAM_USER | String | The IAM user that will be granted user privileges. |
AWS_IAM_ADMIN | String | The IAM user that will be granted admin privileges. |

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

After you have setup your distribution you will need to set the value in your `.env` file.

| Name | Type | Description |
|------|------|-------------|
AWS_CLOUDFRONT_DISTRIBUTION_ID | String | The Cloudfront distribution Id. |

