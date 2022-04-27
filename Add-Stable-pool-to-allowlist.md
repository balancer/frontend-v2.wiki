# Add Stable pool to allow-list
1. `git checkout master`
2. `git pull && git checkout -B hotfix/allowlist-my-pool` (replace `my-pool` with the name of your pool)
3. Add your pool ID to the relevant network allowlist: [Mainnet](https://github.com/balancer-labs/frontend-v2/blob/develop/src/constants/pools.ts#L125-L132), [Polygon](https://github.com/balancer-labs/frontend-v2/blob/develop/src/constants/pools.ts#L205-L215) or [Arbitrum](https://github.com/balancer-labs/frontend-v2/blob/develop/src/constants/pools.ts#L268-L274)
4. Stage & commit that change: `git commit -m "Add my stable pool to allowlist"`
5. Increase the app's patch version in [package.json](https://github.com/balancer-labs/frontend-v2/blob/develop/package.json#L3). e.g. If the version is x.x.1 then change to x.x.2
6. Run npm install: `npm install`
7. Stage & commit the version update: `git commit -m "Bump version"`
8. Push your branch to github and create a PR.
7. Request a review from a couple of core team members.

If the PR looks good, a core team member will merge with the master branch and run through the hotfix release process.

