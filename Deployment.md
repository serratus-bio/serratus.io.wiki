Deployment is done via AWS Amplify.

Linked branches:

- `dev` -> https://dev.serratus.io/

---

TODO:

- `prod` -> https://serratus.io/
- auto-deploy based on branch pattern
- auto-deploy for PRs

## Amplify config

- Redirect
    - `</^((?!\.(css|gif|ico|jpg|js|png|txt|svg|woff|ttf)$).)*$/>` : `/index.html` : 200 (Rewrite)