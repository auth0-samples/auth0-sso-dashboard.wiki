# Setup and Deploy the Dashboard

## Prerequisites 
In order to deploy the dashboard you will need the following a local machine setup with git and node.js 0.12 or greater along with the following.

* An Auth0 Account
* A WebTask Account
* An Amazon Web Services account (S3 and Cloudflare will be used)**

** Note, you can host the site on any web server that can host static content, but these instructions will assume the use of S3 and Cloudflare for simplicity.

## Forking and Cloning the Project
It is recommended that you create a fork of this project this way you can keep any changes you make to your version in source control and you will be able to easily merge future changes we make with your own.

To clone the project simply use git:

```bash
> git clone https://github.com/<YOUR_ACCOUNT>/auth0-sso-dashboard-sample.git
```