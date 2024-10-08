### Nx Cloud - Personal Access Token

Access to Nx Cloud features is not allowed for anyone who clones the repository.   
This has been setup in the [Nx Cloud Access Control](https://cloud.nx.app/orgs/5e9d6b13cf26a900059b776b/workspaces/6705466d4003f9515ff74f33/settings/access) page.

As recommended a **read-write** access token has been generated for CI usage only.

To be able to use Nx Cloud features locally you must create your own **Personal Access Token**.
```sh
npx nx login
```

and follow the instructions.

#### Read more
https://nx.dev/ci/recipes/security/personal-access-tokens#nx-cloud-and-personal-access-tokens