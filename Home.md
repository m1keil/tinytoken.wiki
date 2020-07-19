# TOC
1. Configure GSuite
1. Configure AWS IAM
1. Configure AWS CLI


## Configure GSuite
1. Open [Developer's Console](https://console.developers.google.com/)
1. Create a new project
1. Navigate to **Credentials** on the left menu and choose to create a new **OAuth 2.0 Client**
1. Choose **Android App** as the application type (This is not a typo)
1. Give the client a name, package name and some dummy SHA1 checksum.
1. Write down the client ID.
1. In **OAuth consent screen** menu item, make sure app is **Internal**


## Configure AWS IAM
First, you'll need to configure an external identity provider (idp):
1. Open IAM console and [navigate to the identity providers](https://console.aws.amazon.com/iam/home?region=eu-west-1#/providers) screen.
1. Click **Create Provider**
1. **Provider Type:** OpenID Connect
1. **Provider URL:** https://accounts.google.com
1. **Audience:** Client ID from GSuite

Next, create a new role that will be assumed via the federated idp:
1. Open the [https://console.aws.amazon.com/iam/home?region=eu-west-1#/roles](IAM Roles screen) and click **Create Role**
1. Choose Web Identity as type of trust
1. **Identity provider:** accounts.google.com:aud
1. **Audience:** Client ID as before
1. Attach any permissions, tags and create a new role.
1. Write down role ARN

## Configure AWS CLI
In your `~/.aws/config`:

```
[profile tinytoken]
credential_process = /usr/local/bin/tinytoken -r ROLE_ARN -c CLIENT_ID
```

Replaced ROLE_ARN and CLIENT_ID with the relevant details.

Run your AWS commands as usual:

```
aws --profile tinytoken ec2 describe-instances
```