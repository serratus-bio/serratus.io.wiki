## Git

`main` is the live branch which all pull requests should point to.

## Amplify

All deployments are done via AWS Amplify, which is a service that links branches to separate hosted builds.

[Documentation](https://docs.aws.amazon.com/amplify/latest/userguide/welcome.html)

Linked branches:

- `main` -> https://serratus.io/, https://dev.serratus.io/

Branches starting with `feature/` and `fix/` will automatically be linked to Amplify, but a subdomain will have to be manually linked (see below).

New changes in linked branches will automatically trigger Amplify builds.

### Linking a subdomain

1. Log in and navigate to the [serratus.io Amplify app](https://console.aws.amazon.com/amplify/home?region=us-east-1#/d1w6d75be7tofa).
2. Go to App settings > Domain management and select the **Manage subdomains** button for serratus.io.
3. Select **Add**. Enter a subdomain (prepend `dev-`) and select a branch to link. Select **Update** at the bottom.

### Amplify config

- Redirect
    - `</^((?!\.(css|gif|ico|jpg|js|png|txt|svg|woff|ttf|conf|json|tsv|map)$).)*$/>` : `/index.html` : 200 (Rewrite)

### Caveats

- PR previews can only be enabled for private repositories (security reasons)
    - https://docs.aws.amazon.com/amplify/latest/userguide/pr-previews.html

## Resources

PR merging:

- https://docs.github.com/en/github/collaborating-with-issues-and-pull-requests/about-pull-request-merges
- https://github.community/t/squash-and-merge-as-default-pull-request-merge-option/1031/7

Amplify Redirect:

- https://docs.aws.amazon.com/amplify/latest/userguide/redirects.html
- https://github.com/aws-amplify/amplify-console/issues/97
- https://github.com/aws-amplify/amplify-console/issues/59#issuecomment-632988536