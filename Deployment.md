## Amplify

Deployment is done via AWS Amplify.

Linked branches:

- `dev` -> https://dev.serratus.io/
- `prod` -> https://serratus.io/

Branches starting with `feature/` and `fix/` will automatically be linked to Amplify.

New changes in linked branches will automatically trigger Amplify builds.

### Linking a subdomain

1. Log in and navigate to the [serratus.io Amplify app](https://console.aws.amazon.com/amplify/home?region=us-east-1#/d1w6d75be7tofa).
2. Go to App settings > Domain management and select the **Manage subdomains** button for serratus.io.
3. Select **Add**. Enter a subdomain and select a branch to link. Select **Update** at the bottom.

### Amplify config

- Redirect
    - `</^((?!\.(css|gif|ico|jpg|js|png|txt|svg|woff|ttf)$).)*$/>` : `/index.html` : 200 (Rewrite)