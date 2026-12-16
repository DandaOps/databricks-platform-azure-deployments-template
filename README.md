# databricks-platform-azure-deployments-template

> **[DandaOps](https://github.com/DandaOps)** · step 2 of 3: Platform — deployments template (YAML), **Azure**. The overview, the flow and the order of all repositories are on the [organization page](https://github.com/DandaOps).

Configuration-only repository for a Databricks platform on **Azure** built with
[`databricks-platform-framework`](https://github.com/DandaOps/databricks-platform-framework).
It holds **YAML parameters and CI**, no Terraform code. For AWS use
[`databricks-platform-aws-deployments-template`](https://github.com/DandaOps/databricks-platform-aws-deployments-template).

> **Template repository.** This repository is a GitHub template (Settings → *Template repository*). Do not deploy from it directly: bootstrap creates the customer copy `<customer>-databricks-platform-deployments` (private, in the customer's GitHub organization) from it when `bootstrap.yaml` says `cloud: azure`.

The values describe an example customer `pure` with three environments (`dev`, `test`, `prod`).

## Layout

```
cicd.yaml                 framework repository + ref (tag or SHA, never a branch) · runner
account/                  account.yaml · identity.yaml · metastores.yaml · budgets.yaml
                          network-policies.yaml                                      → stage 1-account
environments/<env>/       general · networking · storage · key-vault · monitoring · databricks
                          data-factory · event-hubs
                                                                                     → stages 2-cloud, 3-registration
                          unity-catalog · compute · security                         → stage 4-workspace
.github/                  (CODEOWNERS and main protection are written by bootstrap)
  workflows/platform.yml  orchestrator: what changed → from which stage → job chain
  workflows/_stage.yml    executor: one stage in one environment — checkout → OIDC → init → plan/apply
```

Every key is in the files with its default and a short comment. The full YAML reference is in the
[framework README](https://github.com/DandaOps/databricks-platform-framework#yaml-reference).

## Using the template

1. Run bootstrap first ([`databricks-bootstrap-deployments-template`](https://github.com/DandaOps/databricks-bootstrap-deployments-template)).
   It creates this repository's private copy, the identities (`deployer-account`, `deployer-<env>`,
   read-only `reader-<env>`, `bundles-<product>-<env>`), the OIDC trust, the state storage, the GitHub
   environments (`<env>-read`, `<id>-plan`, `<id>` for `account`, `dev`, `test`, `prod`) with their variables, `.github/CODEOWNERS`
   and the `main` protection. No secrets are stored anywhere, and nothing needs to be configured in GitHub.
2. In the copy, replace the example values: `customer`, `databricks_account_id`, `state_storage_account` (the same as bootstrap), `subscription_id`, `tenant_id`, CIDRs,
   names (storage accounts and buckets are globally unique), products, groups.
3. Switch on the optional features you need (all are off or minimal by default).
4. Open a pull request: CI validates all stages and shows the plan of every affected stage in every environment. Merge to deploy.

## What runs when

| Event | Jobs |
|---|---|
| pull request | `static`: validate every stage of the pull request's framework version (no credentials) |
| pull request (`pull_request_target`) | **plan only** of every affected stage in every environment (`account`, `dev`, `test`, `prod`), before merge. Workflow and framework code come from `main`; from the pull request only the YAML is read, as data |
| push to `main` | for every affected stage: plan (2-cloud in `<env>-read`, the others in `<id>-plan`) → apply of the exact reviewed tfplan in `<id>` |
| `workflow_dispatch` | plan of everything (all stages, all environments); never applies |

The chain is `account-1 → dev-2 → dev-3 → dev-4 → test-2 → … → prod-4`; a stage waits for the apply
of the previous one. 3-registration runs as `deployer-account` (environments `account-plan` /
`account`).

Which stages a change triggers (the earliest changed stage and all later ones). On a push the changes are
counted since the **last successful deploy**, so a run that GitHub cancelled while it was waiting, or a
failed run, is included in the next one:

| Changed | From stage |
|---|---|
| `cicd.yaml` (framework version) or `account/*` | 1, then 2–4 in every environment |
| `environments/<env>/*.yaml`, except the three below | 2 in `<env>` |
| `environments/<env>/{unity-catalog,compute,security}.yaml` | 4 in `<env>` |
| first push, unknown base commit, manual run | everything |
| anything else (README, CODEOWNERS) | nothing |

GitHub environment variables used by `_stage.yml` (set by bootstrap):

`ARM_CLIENT_ID` · `ARM_TENANT_ID` · `ARM_SUBSCRIPTION_ID` · `TFSTATE_STORAGE_ACCOUNT` · `TFSTATE_CONTAINER` ·
`DEPLOYER_PRINCIPAL_ID` (2-cloud: the Key Vault rights go to the apply identity)

### Least privilege

Every environment accepts `main` only, so a workflow edited in a pull request gets no token. Pull-request plans
run as `pull_request_target`: GitHub runs the workflow of `main`, and only the YAML of the pull request is
read (no symlinks, nothing executed, forks ignored, never applied, `-lock=false`).

| Step | Environment | Identity |
|---|---|---|
| plan 2-cloud | `<env>-read` | `reader-<env>`: read only, no lake data, no Databricks identity |
| plan 1-account, 3-registration | `account-plan` | `deployer-account` (Databricks account admin — there is no read-only admin role) |
| plan 4-workspace | `<env>-plan` | `deployer-<env>` (workspace admin — same reason) |
| apply (push to `main` only) | `<id>` (reviewers) | `deployer-<id>` with reduced cloud rights (Contributor + conditional RBAC Administrator, no Owner) |

If a pull request changes `framework.ref` in `cicd.yaml`, its plans still use the version on `main` (a warning
says so); the new version is validated by `static` and planned after merge.

Where least privilege applies, where it does not and why: [bootstrap framework README](https://github.com/DandaOps/databricks-bootstrap-framework#least-privilege).

All actions are pinned to commit SHAs (the version is in the comment); `.github/dependabot.yml` proposes
updates.

Nothing changes version by itself: Terraform is pinned (1.17.2), the framework is pinned by
`cicd.yaml framework.ref`, and every stage runs `terraform init -lockfile=readonly` against the provider lock
file committed in the framework (databricks 1.147.1, azurerm 5.16.0, aws 6.75.0). Newer providers arrive only
with a new framework tag, through a pull request with plans.

## Adding an environment

1. Add it in bootstrap (identities, GitHub environments `<env>-read` / `<env>-plan` / `<env>`, state container,
   bundles principals).
2. Copy an `environments/<env>/` folder and adjust it; add the environment to `deployers` in
   `account/identity.yaml`.
3. In `.github/workflows/platform.yml`: add it to `ENVS` in the detect step, add the detect outputs
   `<env>_2..4`, and add the three jobs `<env>-2`, `<env>-3`, `<env>-4` to the chain.
   An `environments/` folder that is not in the chain makes detect fail on purpose.

## Upgrading the framework

Change `framework.ref` in `cicd.yaml` to the new tag. This re-plans every stage in every
environment, so the reviewers see the full impact before each apply.

Provider versions come with the framework (its lock files), so a new framework tag is also how newer
providers arrive. Before you merge:

1. Read the framework release notes (provider and Terraform versions, manual steps).
2. If they name a new Terraform version, change `terraform_version` in `.github/workflows/_stage.yml` and
   `platform.yml` in the same pull request.
3. Review the plans of `dev`, `test` and `prod`. Unexpected replacements or deletions mean: stop, ask.
4. Merge. `dev` is applied first; check it before `test` and `prod` run.

Rollback is a pull request with the previous `framework.ref`. It works as long as the newer provider has not
rewritten the state in a newer schema, which is why `dev` goes first.

## License

Proprietary — all rights reserved. See [LICENSE](LICENSE). Commercial licensing on request: https://github.com/DandaOps
