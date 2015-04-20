## Prerequisites
In order to deploy the dashboard you will need the following a local machine setup with git and node.js 0.12 or greater along with the following.

* An [Auth0](https://auth0.com) Account
* A [WebTask](https://webtask.io) Account
* An Amazon Web Services account (S3 and Cloudflare will be used)

## Forking and Cloning the Project
It is recommended that you create a fork of this project this way you can keep any changes you make to your version in source control and you will be able to easily merge future changes we make with your own.

To clone the project simply use git:

```bash
> git clone https://github.com/<YOUR_ACCOUNT>/auth0-sso-dashboard-sample.git
```

## Configuration Settings
Before running or deploying this project, you must provide several of configuration settings. Below you will find instructions on how to gather each configuration setting.

### Create the .env file.
You can start with a new file or rename the included `sample.env` ([see here](https://github.com/auth0/auth0-sso-dashboard-sample/blob/master/sample.env)) file to `.env`.

The format of each configuration is as follows.

```text
NAME_OF_CONFIG=Configuration Value
```

> NOTE: You should not include quotes around configuration values or line breaks. The entire line is the value and will be used in it's entirety.

### UI Configuration
The first block of configuration is for the user interface. There are two values here.

| Name | Type | Description |
| -----|-------|-------------|
| SITE_TITLE | String | This is the value you would like to appear in the page header of your site. The default value is `Company Dashboard` |
| LOGO_URL | URL | This value specifies the logo to use in the site header. This value is optional. The dimensions of the logo should be exactly 30px X 30px in size. |

### Auth0 Configuration
Next, you will setup your Auth0 configuration. Before you actually set the configuration values, you will need to have an Auth0 application for this project. In order to create a new Auth0 application you will need to go to the [Auth0 Dashboard](https://manage.auth0.com). Once the app is created and you have configured your identity provider you will need to set the following configuration.

| Name | Type | Description |
| -----|------|-------------|
| AUTH0_DOMAIN | URL | This is your tenant url for Auth0 in the format tenant.auth0.com |
| AUTH0_CLIENT_ID | String | Your applications's client id. |
| AUTH0_CONNECTION | String | The name of the identity provider you will use to sign in to this application. |
| SITE_ADMIN_GROUP | String | This is the name of the security group from your organization that users who will be administrators of the SSO Dashboard are a part of. You could use an existing security group like `IT Managers` or create a new one like `SSO Dashboard Admins`. This group comes from your identity provider. |

### Amazon Web Services Configuration
Next, you will need to create several resources in AWS and provide set their configuration values for our app. See [[this article|AWS Setup]] for detailed instructions on [[setting up AWS resources|AWS Setup]].

| Name | Type | Description |
|------|------|-------------|
|AWS_ACCESS_KEY_ID | String | The AWS Access Key Id for performing management functions on S3 and Cloudfront. |
AWS_SECRET_ACCESS_KEY | String | The secret access key for the management account. |
AWS_S3_BUCKET | String | The name of the S3 bucket where you will host your app. |
AWS_REGION | String | The region where your S3 bucket will be located. |
AWS_IAM_PRINCIPAL | String | The IAM principle for the SSO identity. |
AWS_IAM_USER | String | The IAM user that will be granted user privileges. |
AWS_IAM_ADMIN | String | The IAM user that will be granted admin privileges. |
AWS_CLOUDFRONT_DISTRIBUTION_ID | String | The Cloudfront distribution Id. |

### WebTask Configuration
There is only a single configuration used for Webtask. For details on setup and configuration of your webtasks see [[this article|Webtasks]].

| Name | Type | Description |
|------|------|-------------|
| WEBTASK_CONTAINER | String | The webtask container name for your webtask.io account. |

### Environment Configuration
The final configuration is to set the NODE_ENV value. This should generally be set to production unless you are debugging the scripts within the app.

| Name | Type | Description |
| -----|------|-------------|
| NODE_ENV | String | The standard node environment config. |

### Rules
For both local development and production, you need to have two rules set in your Auth0 account. See the [[Rules]] documentation for details.
