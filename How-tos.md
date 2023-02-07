A collection of guides for specific types of contributions.

# Full release
A full release is a release that syncs `develop` with `master`. Full releases typically happen on a weekly release cycle which happens every  Monday.

To perform a full release, follow this process:
1. Check #testing-standup channel in discord for this weeks document, posted by zekraken at the end of the weekend.
1. Make sure you have the latest changes on `develop`: `git checkout develop && git pull`
1. Determine what the next version should be. It should usually be a minor version bump. So if the version is currently 1.2.4 the next version should be 1.3.0 etc.
1. Branch off `develop`: `git checkout -b release/X.X.X`
1. Merge master into this branch (in case anything was merged into master that wasn't merged into develop): `git fetch && git merge origin/master`
1. Ensure all issues in this weeks testing document are addressed. 
    - Make any changes or fixes required locally.
    - Stage & commit your changes: `git commit -am "Describe your change"`
1. Increase the app's minor version in [package.json](https://github.com/balancer-labs/frontend-v2/blob/develop/package.json#L3) to the same version as the branch with `npm version minor`
1. Push your branch to github `git push origin HEAD` and [create a PR](https://github.com/balancer-labs/frontend-v2/compare) with `master` as a title of `Release X.Y.Z` and a body of `Weekly Release`
1. Wait for checks to pass and ask for approval. The version check currently always fails with a minor version bump so you can ignore that.
1. Once approved, change the merge type to "Create a Merge commit" and then merge your PR with `master`. It needs to be a merge commit to keep master and develop in sync. 
1. Create a new PR with your release branch but now set the base (the branch you want to merge into) to `develop`. Set the body of this PR to `Original: #XYZ` pointing to your last PR. 
1. After approvals, change the merge type to "Create a Merge commit" and merge your release into `develop`.
1. Draft a [new release](https://github.com/balancer-labs/frontend-v2/releases/new) setting the release version and title of the release to the version number you set in step 4 (make sure to set the release target as `master`).
1. Add a description for your release that is similar in structure to previous full releases.
1. Publish your release.

# Hotfix release
A hotfix release is a release straight to the `master` branch and therefore an immediate deployment to the production apps. Hotfixes are for when something needs to go live before the next weekly release cycle which happens every week on a Monday.

To perform a hotfix, follow this process:
1. Make sure you have the latest changes on `master`: `git checkout master && git pull`
1. Branch off `master`: `git checkout -b hotfix/title-of-fix`
1. Make your changes locally.
1. Stage & commit your changes: `git add -A && git commit -m "Describe your change"`
1. Increase the app's patch version in [package.json](https://github.com/balancer-labs/frontend-v2/blob/develop/package.json#L3). e.g. If the version is x.x.1 then change to X.X.2
1. Run npm install: `npm install`
1. Stage & commit the version update: `git add -A && git commit -m "Bump version"`
1. Push your branch to github and create a PR.
1. Once approved, merge your PR with `master`.
1. Create a new PR with your hotfix branch but now set the base (the branch you want to merge into) to `develop`.
1. After approvals, merge your hotfix into `develop`.
1. Draft a [new release](https://github.com/balancer-labs/frontend-v2/releases/new) setting the release version and title of the release to the version number you set in step 4 (make sure to set the release target as `master`).
1. Add a description for your hotfix that is similar in structure to previous hotfix releases.
1. Publish your release.

# Add Stable pool to allowlist
1. If you're not a core repo contributor, [create a pull request from a fork](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork). If you are a core contributor follow the [hotfix release process](https://github.com/balancer-labs/frontend-v2/wiki/How-tos#hotfix-release).
1. Add your pool ID to the relevant network allowlist: [Mainnet](https://github.com/balancer-labs/frontend-v2/blob/develop/src/constants/pools.ts#L125-L132), [Polygon](https://github.com/balancer-labs/frontend-v2/blob/develop/src/constants/pools.ts#L205-L215) or [Arbitrum](https://github.com/balancer-labs/frontend-v2/blob/develop/src/constants/pools.ts#L268-L274)
1. Stage & commit that change: `git commit -m "Add my stable pool to allowlist"`
1. Increase the app's patch version in [package.json](https://github.com/balancer-labs/frontend-v2/blob/develop/package.json#L3). e.g. If the version is x.x.1 then change to x.x.2
1. Run npm install: `npm install`
1. Stage & commit the version update: `git commit -m "Bump version"`
1. Push your branch to github and create a PR.
1. Request a review from a couple of core team members.

If the PR looks good, a core team member will merge with the master branch and run through the hotfix release process.

# Add a new voting gauge
1. If you're not a core repo contributor, [create a pull request from a fork](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork). If you are a core contributor follow the [hotfix release process](https://github.com/balancer-labs/frontend-v2/wiki/How-tos#hotfix-release).
1. Add the pool ID and network to the appropriate array in `voting-gauge-pools.ts` ([Mainnet](https://github.com/balancer-labs/frontend-v2/blob/develop/src/constants/voting-gauge-pools.ts#L8-L165), [Arbitrum](https://github.com/balancer-labs/frontend-v2/blob/develop/src/constants/voting-gauge-pools.ts#L182-L239) & [Polygon](https://github.com/balancer-labs/frontend-v2/blob/develop/src/constants/voting-gauge-pools.ts#L241-L318))
1. Set an environment variable with an Infura key: `export VUE_APP_INFURA_PROJECT_ID=<YOUR_KEY>`
1. Run the voting gauge generation script: `npm run generate:voting-gauges`
1. Add the pool ID to the relevant stakable allowlist array: [Mainnet](https://github.com/balancer-labs/frontend-v2/blob/develop/src/constants/pools.ts#L151-L193), [Polygon](https://github.com/balancer-labs/frontend-v2/blob/develop/src/constants/pools.ts#L237-L259) or [Arbitrum](https://github.com/balancer-labs/frontend-v2/blob/develop/src/constants/pools.ts#L296-L313)
1. Stage & commit these changes: `git commit -m "Update voting gauge list"` (please avoid staging your change to `.env.development`)
1. Increase the app's patch version in [package.json](https://github.com/balancer-labs/frontend-v2/blob/develop/package.json#L3). e.g. If the version is x.x.1 then change to x.x.2
1. Run npm install: `npm install`
1. Stage & commit the version update: `git commit -m "Bump version"`
1. Push your branch to github and create a PR.
1. Request a review from a couple of core team member.

If the PR looks good, a core team member will merge with the master branch and run through the hotfix release process.

# Support a new network
Reference PR: https://github.com/balancer-labs/frontend-v2/pull/1957

### Required information before starting
- chainId, name, token data
- explorer url, name
- RPC url
- subgraph urls
- contract addresses
- pool, gauge and tokenlists

### Update external repositories:
- balancer-labs/balancer-sor - addresses, consts, etc.
- balancer-labs/balancer-sdk - network type, pools, tokens, etc.

### Update basic information:
- README.md - add in "Available networks:"
- src/assets/images/icons/networks/ - add network svg icon

### Create json file with network data
- src/lib/config/<network-name>.json - add network information

### Update constants:
- src/contants/initialTokens.json - add network id
- src/constants/pools.ts - add network pools information (`POOLS_<NETWORK_NAME>`)
- src/constants/tokenlists.ts - add tokenlist urls
- src/constants/tokens.ts - add tokens information
- src/constants/voting-gauges.ts - add voting gauge information
- src/constants/voting-gauge-pools.ts - add voting gauge pool information
- src/constants/rateProviders.ts - allowed rate providers

### Update composables:
- src/composables/useBlockative.ts - add to `const SUPPORTED_NETWORKS`
- src/composables/useNetwork.ts (add const `is<Network>`, add to `function networkFor`, add to `function subdomainFor`)
- src/composables/usePoolWarninig.ts - add to `const POOL_ISSUES`
- src/composables/useSnapshots.ts - add to `function blockTime`
- src/composables/useVeBAL.ts - check if veBal supported on new network
- src/composables/useBotingGauges.ts - add to `const _votingGauges`

### Update services and scripts:
- src/services/web3/useWeb3.ts - add `const is<Network-name>`
- src/services/web3/web3.plugin.ts - networkMap
- src/services/coingecko/coingecko.service.ts - add to `const getNativeAssetId` and `const getPlatformId`
- src/services/balancer/gauge/gauge-controller.decorator.ts - check `private getNetwork`
- src/lib/scripts/voting-gauge.generator.ts - add to `function getTrustWalletAssetsURI` and check `function getGaugeAddress`
- src/services/gas-price/gas-price.service.ts - gas price provider

### Update other config files:
- src/lib/balancer.sdk.ts  - add to `const network`
- src/lib/config/index.ts - add to `const config`
- src/plugins/sentry.ts - add to `const networkMap`

### Update vue components:
- src/components/cards/TradeCard/TradeRoute.vue - add to `const prefixMap`
- src/components/navs/AppNav/AppNavNetworkSelect.vue
- src/components/links/BridgeLink.vue

### Set up Vercel domain and deployments.
https://vercel.com/balancer
