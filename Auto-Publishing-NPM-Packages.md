Auto publishing NPM packages can be done by using GitHub Actions using the `pack-and-publish-packages.yml` workflow file in the `.github/workflows` directory. This workflow file will be triggered when a release is published on GitHub, and it will pack and publish the packages that contain a `"pack-package"` and `"publish-packed-package"` script in their `package.json` file - by running those scripts.

> [!NOTE]
> Packages that are not meant to be published should be set to `"private": true` in their `package.json` file. Packages that are not set as private are enforced to have a `"pack-package"` and `"publish-packed-package"` script by `yarn constraints`.

> [!WARNING]
> The access level of the published packages will be set (or may be updated) occurring to the `"publish-packed-package"` script in each package. Make sure to set the access level to the desired value, for example, `"npm publish package.tgz --access public"` or `"--access restricted"`.
>
> With this setup, you can use different access levels for different packages independently, for example, you can publish some SDK packages publicly, while keeping some other packages private.


## How to Trigger a Publish

There are two ways to trigger a publish on GitHub:

1. By creating a and publishing release on GitHub.
2. By running the "Build and Publish Packages" workflow manually on GitHub.

## Package Versioning

The versioning of the published packages is controlled by the release tags on GitHub. For example, if you create a release with the tag `v1.0.0`, all the package versions will be set to `1.0.0` during the pack and publish process. You don't need to update the versions in the `package.json` files manually as they will be overwritten by the version set in the release tag.

While running the workflow manually, you will be prompted to enter the version number to be used for the packages to be published.

> [!NOTE]
> If the version contains a `-`, for example, `1.0.0-rc1`, the version will be considered as a pre-release and be published with the `next` tag on NPM.

## Setup

Before you can use the "Build and Publish Packages" workflow, you need to set up the environments and add the necessary environment variables and secrets in the repository settings on GitHub.

1. Navigate to the repository environments settings on GitHub (`https://github.com/<your-org-or-username>/<your-repo-name>/settings/environments`).
2. Click on the "New environment" button to create a new environment. You can name it "NPM", "GitHub Packages", or anything you like.
3. Add the following environment variables:
    * `NPM_REGISTRY_SERVER`: The URL of the NPM registry server. For example, `https://registry.npmjs.org/` for the public NPM registry, or `https://npm.pkg.github.com/` for GitHub Packages.
    * `URL`: The URL that will be shown on the deployment status. You can set it as something like `https://npmjs.com/~<your-org>` or `https://github.com/orgs/<your-org>/packages`.
4. Add the following secrets:
    * `NPM_AUTH_TOKEN`: The NPM authentication token.
        - This can be omitted if you are using the GitHub Packages registry, as it will use the `GITHUB_TOKEN` provided by GitHub workflow run for authentication - inheriting the permissions of packages access from your repository. You may need to [allow "Read and write permissions" for your workflow in your GitHub organization and repository settings](https://github.com/yarn-workspaces-example/yarn-workspaces-template/assets/3784687/7064807c-6ae6-4ccb-b62e-c0b15817698c).
        - For NPM, you can generate a new Granular Access Token on your NPM account settings page (`https://www.npmjs.com/settings/<your-name>/tokens/granular-access-tokens/new`), be sure to give it the necessary permissions under "Packages and scopes" - "Read and write" for the selected packages and/or scopes.
5. Finally, edit the `pack-and-publish-packages.yml` file in the `.github/workflows` directory, and set the `environment` in the `matrix` to include only the name of environments that you want to publish to. Here's an example:

    ```yml
    # ...
        strategy:
          fail-fast: false
          matrix:
            environment:
              - NPM
              - GitHub Packages
    # ...
    ```

## Details

See the `pack-and-publish-packages.yml` file in the `.github/workflows` directory for more details on how it works.
