# How-tos
A collection of guides for specific types of contributions.

## How to do a Hotfix release
A hotfix release is a release straight to the `master` branch and therefore an immediate deployment to the production apps. Hotfixes are for when something needs to go live before the next weekly release cycle which happens every week on a Monday.

To perform a hotfix, follow this process:
1. Branch off `master`: `git checkout master && git pull`
1. Make your changes locally.
1. Stage & commit your changes: `git add -A && git commit -m "Describe your change"`
1. Increase the app's patch version in [package.json](https://github.com/balancer-labs/frontend-v2/blob/develop/package.json#L3). e.g. If the version is x.x.1 then change to x.x.2
1. Run npm install: `npm install`
1. Stage & commit the version update: `git add -A && git commit -m "Bump version"`
1. Push your branch to github and create a PR.
1. Once approved, merge your PR with `master`.
1. Create a new PR with your hotfix branch but now set the base (the branch you want to merge into) to `develop`.
1. After approvals, merge your hotfix into `develop`.
1. Draft a [new release](https://github.com/balancer-labs/frontend-v2/releases/new) setting the release version and title of the release to the version number you set in step 4.
1. Add a description for your hotfix that is similar in structure to previous hotfix releases.
1. Publish your release.
