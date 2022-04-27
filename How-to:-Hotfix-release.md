# How to do a Hotfix release
A hotfix release is a release straight to the `master` branch and therefore an immediate deployment to the production apps. Hotfixes are for when something needs to go live before the next weekly release cycle which happens every week on a Monday.

To perform a hotfix, follow this process:
1. Branch off `master`: `git checkout master && git pull`
2. Make your changes locally.
3. Stage & commit your changes: `git add -A && git commit -m "Describe your change"`
4. Increase the app's patch version in [package.json](https://github.com/balancer-labs/frontend-v2/blob/develop/package.json#L3). e.g. If the version is x.x.1 then change to x.x.2
5. Stage & commit the version update: `git add -A && git commit -m "Bump version"`
6. Push your branch to github and create a PR.
7. Once approved, merge your PR with `master`.
8. Create a new PR with your hotfix branch but now set the base (the branch you want to merge into) to `develop`.
9. After approvals merge your hotfix into `develop`.
10. Draft a new release setting the release version and title of the release to the version number you set in step 4.
11. Add a description for your hotfix that is similar in structure to previous hotfix releases.
12. Publish your release.
