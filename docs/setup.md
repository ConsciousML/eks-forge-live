{/* This doc is aggregated into the EKS Forge documentation site: https://eks-forge.readthedocs.io/latest/. It is not meant to be read directly in this repository. */}
# Live Repository Setup

In this tutorial, you'll fork the [live repository](https://github.com/ConsciousML/eks-forge-live), install its CLI tools, and point it at your catalog fork.

## Prerequisites
Complete the [Quickstart](/docs/quickstart/) first. Live reuses its [prerequisites](/docs/quickstart/prerequisites/), bootstrap resources, and catalog fork.

## Fork the Live Repository
The live repository deploys the stacks of the [catalog](https://github.com/ConsciousML/eks-forge-catalog) in the `staging` and `prod` environments.
Like the catalog, it's meant to be forked and extended.

Follow the same steps as in [Fork the EKS Forge Catalog](/docs/quickstart/installation/#fork-the-eks-forge-catalog). First, create an empty repository from [GitHub's new repository page](https://github.com/new), private or public. Leave the README, `.gitignore`, and license options unset.

:::warning
Create it under the same GitHub owner (user or organization) as your catalog fork. The [bootstrap pipelines](#bootstrap) write GitHub secrets and deploy keys under the catalog fork's owner.
:::

Then, set your GitHub owner (user or organization) and the name of the repository you created, by replacing the `<...>`:
```bash
export GITHUB_OWNER=<your-github-owner>
export LIVE_REPO_NAME=<your-live-repo-name>
```

Clone the live repository and push it to your repository:
```bash
git clone https://github.com/ConsciousML/eks-forge-live.git $LIVE_REPO_NAME
cd $LIVE_REPO_NAME
git remote set-url origin git@github.com:$GITHUB_OWNER/$LIVE_REPO_NAME.git
git push origin main
git push origin --tags
```

## Install the CLI Tools
From the root of your live fork, install the tools pinned in [`mise.toml`](../mise.toml) and [`mise.local.toml`](../mise.local.toml):
```bash
mise trust
mise install
```

## Enable the Pre-commit Hooks
Your fork comes with [prek](https://github.com/j178/prek) hooks, defined in [`.pre-commit-config.yaml`](../.pre-commit-config.yaml). They check the formatting of your `.hcl` files, so you'll catch issues before you push.

`mise` already installed `prek`. Wire the hooks into git:
```bash
prek install
```

Run every hook against the whole repository:
```bash
prek run --all-files
```
You'll see the hook pass:
```
Terragrunt hcl fmt.......................................................Passed
```

From now on, the hooks run on the files you change each time you `git commit`.

## Live Configuration
Live reads `.hcl` configuration files under [`live/`](../live/), like the catalog's `pipelines/`. They point to the catalog's [units](/docs/iac/#units), so `staging` and `prod` use the same components you deployed in [`dev`](/docs/iac/#dev).

In [`live/github.hcl`](../live/github.hcl), set these four values and leave the others as is:
```hcl
locals {
  github_owner_catalog         = "<your-github-username-or-org-name-where-your-catalog-fork-is>"
  github_owner_live            = "<your-github-username-or-org-name-where-your-live-fork-is>"
  github_repo_name_catalog     = "<your-catalog-repo-name>"
  github_repo_name_live        = "<your-live-repo-name>"
  ...
}
```
This makes your live fork use the modules and units of your catalog fork instead of the original catalog repository.

Each [environment](/docs/iac/#environments) sets its AWS region in its own `region.hcl` file:
- [`live/staging/region.hcl`](../live/staging/region.hcl)
- [`live/prod/region.hcl`](../live/prod/region.hcl)
- [`live/bootstrap/region.hcl`](../live/bootstrap/region.hcl)

Like in [Catalog Configuration](/docs/quickstart/configuration/#catalog-configuration), set `region` and `azs` in the `staging` and `prod` files:
```hcl
locals {
  region = "us-east-1"
  azs    = ["us-east-1a", "us-east-1b", "us-east-1c"]
}
```
The `bootstrap` file has no `azs`, so you only need to set `region`.

You can also leave them as is if you plan to use `us-east-1`.

Commit and push your changes. The CI/CD pipelines read these files from your fork on GitHub, not from your machine:
```bash
git add live/github.hcl live/staging/region.hcl live/prod/region.hcl live/bootstrap/region.hcl
git commit -m "chore: configure the live fork"
git push origin main
```

## Bootstrap
:::warning
These pipelines need to run only once per live fork before deploying to [`staging`](/docs/deployment/get-started/deploy-to-staging/) and [`prod`](/docs/deployment/get-started/promote-to-production/), except [Feature Toggles](#feature-toggles), which you rerun each time you enable or disable a feature.
:::

You'll run the bootstrap pipelines from your live fork, as you did from your [catalog fork](/docs/quickstart/installation/#fork-the-eks-forge-catalog) in the [quickstart bootstrap](/docs/quickstart/bootstrap/).

They read the same environment variables as the catalog. Copy your catalog `.env` to the root of your live fork:
```bash
cp <path-to-your-catalog-fork>/.env .env
```

### Terraform State Encryption
This pipeline creates the KMS key that encrypts every other live state, in S3 and in OpenTofu itself. Run it before the other bootstrap pipelines, they can't write their states without it.

From the root of your live fork, run:
```bash
source .env
cd live/bootstrap/terraform_state_encryption
terragrunt stack clean
terragrunt stack generate
terragrunt run --all apply --backend-bootstrap --non-interactive --no-stack-generate
```

Then, check the key through its [alias](https://docs.aws.amazon.com/kms/latest/developerguide/kms-alias.html):
```bash
aws kms describe-key --key-id alias/bootstrap-live-eks-tofu-state --query KeyMetadata.KeyState --output text
```

You should see `Enabled`.
