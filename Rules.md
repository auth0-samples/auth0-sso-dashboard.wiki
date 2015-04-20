## Environment Setup
There are three configuration values that are used at runtime by the rules. You will need to add these values to the settings on the [Rules configuration page in the Dashboard](https://manage.auth0.com/#/rules)

Below are the required settings.

| Name | Description |
|------|-------------|
| SSO_DASHBOARD_AWS_SECRET_ACCESS_KEY | This is the same access key that you set in the AWS environment config as `AWS_SECRET_ACCESS_KEY`. |
| SSO_DASHBOARD_WEBTASK_API_KEY | This is the T1 tokens for the Webtask API that is used to generate T2 tokens that will be used by the end user. You can find this token on [Webtask.io](https://webtask.io). |
| SSO_DASHBOARD_AUTH0_API_KEY | This is the token for the Auth0 v2 API. You can generate that token on the [Auth0 docs site](https://auth0.com/docs/apiv2). The following scopes are required for this token: `read:users`, `update:users`, `read:users_app_metadata`, `create:users_app_metadata`, `update:users_app_mdatadata`, and `read:clients`. |

## Adding Rules
There are two rules that are required to run this app: [AddWebTaskTokens](https://github.com/auth0/auth0-sso-dashboard-sample/blob/master/rules/AddWebTaskTokens.js) and [SetAwsDelegationSub](https://github.com/auth0/auth0-sso-dashboard-sample/blob/master/rules/SetAwsDelegationSub.js). Once you have [[setup your environment|Setup]] you can build and deploy these rules.

To build the rules run:

```bash
gulp rules-build
```

This will create two files rules in the `./dist/rules/` folder. (Don't use the rules from `./rules` as they need to have values replaced via the build process). Add these rules to your Auth0 account in the [Dashboard](https://manage.auth0.com/#/rules). You can name them whatever you like and they order doesn't matter for these particular rules.