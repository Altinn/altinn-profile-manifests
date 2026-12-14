# altinn-profile-manifests
Gitops manifests for everything that is Profile

## Layout

- `manifests/pre-deploy/<env>`: identity, vault, external secrets, config and the database migration job. Flux applies it first.
- `manifests/deploy/<env>`: the app. Flux applies it after pre-deploy is healthy.
- `manifests/image/<env>`: the app image tag the environment runs, used by both stages.
- `flux/syncroot/<env>`: the Flux resources the platform applies, one overlay per environment.

Environments: `at22`, `at23`, `yt01`, `tt02`, `prod`.

## How a change reaches an environment

**Publish** pushes `profile/manifests` and `profile/syncroot` to `altinncr.azurecr.io` for commits on `main`, tagged with the short sha. Each environment's Flux follows the artifact tag with its own name (`at23`, `tt02`, ...). Deploying means moving that tag.

| Environment | How it changes |
|---|---|
| AT | Automatically: **Publish** runs after every merge to `main` that changes config, and the app repo bumps the image tag after each build |
| YT01 | Run one of the **Deploy** workflows. It is ad hoc for now: nothing moves it automatically |
| TT02, PROD | Run **Deploy release**, or **Deploy branch** for a hotfix. It waits for the approval gate before anything is committed |

## Deploy

Three workflows deploy by hand. Run one from `main`, with the environment and one more input:

| Workflow | Input | Effect |
|---|---|---|
| **Deploy release** | `version`, for example `1.4.0` | An app release. It is pinned for the environment with a commit on `main`, published and deployed in one run |
| **Deploy branch** | `branch`, an app repo branch such as `feature/x` or `hotfix/fix-x` | The image of the newest commit of the branch, deployed the same way |
| **Deploy manifests commit** | `commit`, a commit sha of this repo, or empty for the latest commit on `main` | The commit as it is: a rollback, or a config change that needs no new app image. Nothing is committed |

Released versions are listed in the [packages of the app repo](https://github.com/Altinn/altinn-profile/pkgs/container/altinn-profile). For a branch, the newest commit must have an image: if it doesn't, the deploy stops and links to **Build image** in the app repo. The plan summary shows what the environment runs now and what it will run, which is what a TT02 or PROD approver should check.

The three share the logic in `workflow-deploy-plan.yml` and `workflow-deploy-apply.yml`, and the pin in `.github/actions/pin-image-tag`. TT02 and PROD only take releases (`X.Y.Z`) and hotfix branches (`hotfix/...`). A release only goes to PROD if TT02 is pinned to it. A hotfix branch, and a rollback with **Deploy manifests commit**, are exempt.

The app version is data in `manifests/image/<env>/kustomization.yaml`, so what an environment runs is always the commit it follows, and the git history shows who moved it and when.

## From the app repo

After building an image for the AT environments, the app repo dispatches `update_image_tag` with the image tag. **Bump image tag** pins it for all of them in one commit to `main` and starts **Publish**. The AT environments move together or not at all. To put a build on one environment, or on YT01, TT02 or PROD, use one of the **Deploy** workflows, because Publish only moves the AT tags.

## Checks

`scripts/validate.sh` builds every overlay, checks that each syncroot overlay points at its own environment, and that the pinned image exists. It runs on pull requests and before every publish, and can be run locally.

## Workflows

The file name starts with how the workflow is started:

- `ci-cd-*.yml`: started by an event.
- `dispatch-*.yml`: started by hand.
- `workflow-*.yml`: reusable, called by other workflows and not started directly.

| File | Name in the Actions tab | Started by |
|---|---|---|
| `ci-cd-publish.yml` | Publish (automatic) | A push to `main` that changes config or the publish workflows |
| `ci-cd-bump-image-tag.yml` | Bump image tag (automatic) | The app repo, with the `update_image_tag` event |
| `dispatch-deploy-release.yml` | Deploy release | Someone, from `main` |
| `dispatch-deploy-branch.yml` | Deploy branch | Someone, from `main` |
| `dispatch-deploy-manifests-commit.yml` | Deploy manifests commit | Someone, from `main` |
| `workflow-deploy-plan.yml` | Deploy plan (reusable) | The three Deploy workflows: the plan and the TT02 and PROD approval |
| `workflow-deploy-apply.yml` | Deploy apply (reusable) | The three Deploy workflows: publish, promote and the run summary |
| `workflow-publish-artifacts.yml` | Publish artifacts (reusable) | Publish and Deploy |
| `workflow-promote.yml` | Promote (reusable) | Publish and Deploy |
| `workflow-validate.yml` | Validate | Pull requests, and before every publish |

## Needed in the repository settings

- The `DIS_SYNCROOT_AZURE_*` secrets, created by the platform team.
- GitHub environments `TT02` and `PROD`, with required reviewers if the gates should wait for someone.
- A token in the app repo that may dispatch events to this repo.
- The `DIS_IMAGE_PIN_CLIENT_ID` and `DIS_IMAGE_PIN_PRIVATE_KEY` secrets of the `dis-image-pin` GitHub App, in the `dis-image-pin` environment. The **Deploy** workflows and **Bump image tag** push their pin commits straight to `main` as the app, so the app has to be installed on this repo and be on the bypass list of the ruleset on `main`. The commits have `[skip ci]`, so the push does not start **Publish (automatic)** a second time.
