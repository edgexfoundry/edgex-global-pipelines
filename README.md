# edgex-global-pipelines
[![Build Status](https://jenkins.edgexfoundry.org/view/EdgeX%20Foundry%20Project/job/edgexfoundry/job/edgex-global-pipelines/job/main/badge/icon)](https://jenkins.edgexfoundry.org/view/EdgeX%20Foundry%20Project/job/edgexfoundry/job/edgex-global-pipelines/job/main/) [![GitHub Latest Dev Tag)](https://img.shields.io/github/v/tag/edgexfoundry/edgex-global-pipelines?include_prereleases&sort=semver&label=latest-dev)](https://github.com/edgexfoundry/edgex-global-pipelines/tags) ![GitHub Latest Stable Tag)](https://img.shields.io/github/v/tag/edgexfoundry/edgex-global-pipelines?sort=semver&label=latest-stable) [![GitHub License](https://img.shields.io/github/license/edgexfoundry/edgex-global-pipelines)](https://choosealicense.com/licenses/apache-2.0/) [![GitHub Pull Requests](https://img.shields.io/github/issues-pr-raw/edgexfoundry/edgex-global-pipelines)](https://github.com/edgexfoundry/edgex-global-pipelines/pulls) [![GitHub Contributors](https://img.shields.io/github/contributors/edgexfoundry/edgex-global-pipelines)](https://github.com/edgexfoundry/edgex-global-pipelines/contributors) [![GitHub Committers](https://img.shields.io/badge/team-committers-green)](https://github.com/orgs/edgexfoundry/teams/devops-core-team/members) [![GitHub Commit Activity](https://img.shields.io/github/commit-activity/m/edgexfoundry/edgex-global-pipelines)](https://github.com/edgexfoundry/edgex-global-pipelines/commits)

## About

This repository contains useful Jenkins global library functions used within the EdgeX Jenkins build pipeline here: [https://jenkins.edgexfoundry.org](https://jenkins.edgexfoundry.org). You can learm more about Jenkins global libraries here: [https://jenkins.io/doc/book/pipeline/shared-libraries/](https://jenkins.io/doc/book/pipeline/shared-libraries/)

## Documentation

For more detailed documentation and tutorials visit the [EdgeX Global Pipelines Documentation Page](https://edgexfoundry.github.io/edgex-global-pipelines/html/)

## How to use

You can include this library by configuring your Jenkins instance on the <jenkins-url>/configure screen. Or you can load the library dynamically by using this code:

```Groovy
library(identifier: 'edgex-global-pipelines@main',
    retriever: legacySCM([
        $class: 'GitSCM',
        userRemoteConfigs: [[url: 'https://github.com/edgexfoundry-holding/edgex-global-pipelines.git']],
        branches: [[name: '*/main']],
        doGenerateSubmoduleConfigurations: false,
        extensions: [[
            $class: 'SubmoduleOption',
            recursiveSubmodules: true,
        ]]]
    )
) _
```

## GitHub Actions

### Dev Tag

[.github/workflows/dev-tag.yml](.github/workflows/dev-tag.yml) is a reusable workflow that creates the dev tag for a repository and bumps its semver. It replaces the `Semver` stage (`edgeXSemver tag/bump/push`) of the Jenkins pipelines.

Add a caller workflow to the repository, e.g. `.github/workflows/dev-tag.yml`:

```yaml
name: Dev Tag
on:
  push:
    branches: [main]
jobs:
  dev-tag:
    if: github.repository_owner == 'edgexfoundry'
    uses: edgexfoundry/edgex-global-pipelines/.github/workflows/dev-tag.yml@stable
    permissions:
      contents: write
```

On every push to the branch, the workflow:

1. Reads the current version from the `semver` branch, in the file named after the pushed branch (e.g. `semver:main`).
2. Creates the annotated tag `v<version>` on the pushed commit.
3. Bumps the version the same way as `git semver bump pre --prefix=dev`:
    - `X.Y.Z-dev.N` -> `X.Y.Z-dev.N+1`
    - `X.Y.Z` -> `X.Y.Z+1-dev.1`
4. Pushes the tag and the `semver` branch in one atomic push, so they never get out of sync.

Notes:

- The `semver` branch must already contain a version file for the branch. The workflow does not initialize it.
- If the commit is already tagged with a version, the workflow skips, so re-running a job is safe.
- Runs of the same repository are serialized. If several pushes queue up, only the newest pending run is kept, so a skipped commit gets no dev tag but versions stay in order.
- Tags created by this workflow are not signed. The Jenkins pipelines sign tags with Sigul (`edgeXInfraLFToolsSign`).

### Make Test

[.github/workflows/go-make-test.yml](.github/workflows/go-make-test.yml) is a reusable workflow that runs `make install-lint` and `make test` with the Go version from `go.mod`. The lint version comes from the repository's Makefile, so CI matches a local `make test`.

| Input | Default | Description |
|-------|---------|-------------|
| `apt-packages` | `''` | Space-separated apt packages to install before testing, e.g. `libzmq3-dev` |
| `snyk-org` | `''` | Snyk organization. Empty uses the default organization of `SNYK_TOKEN` |

It has two jobs:

- `test`: runs `make test` and uploads `coverage.out` to Codecov. Pushes and pull requests from the same repository authenticate with GitHub OIDC. Pull requests from forks get no OIDC token and upload tokenless. A failed upload does not fail the job.
- `snyk`: scans the Go dependencies. On a push it runs `snyk monitor --project-name=<owner>/<repo>:<branch>`, like the Jenkins `edgeXSnyk` stage. Otherwise it runs `snyk test` with the global ignore policy from [security-pipeline-policies](https://github.com/edgexfoundry/security-pipeline-policies/blob/main/snyk/.snyk). Found vulnerabilities are only reported as a warning; a Snyk error fails the job. Without `SNYK_TOKEN` the job skips the scan.

### Docker Build

[.github/workflows/go-docker-build.yml](.github/workflows/go-docker-build.yml) is a reusable workflow that builds the Docker images of a Go service. It replaces the Docker build and push stages of the Jenkins pipelines (`edgeXBuildGoParallel`, `edgeXDocker`).

| Input | Default | Description |
|-------|---------|-------------|
| `dockerfiles` | `Dockerfile cmd/*/Dockerfile` | Space-separated glob patterns of Dockerfiles to build, relative to the repo root |
| `image-name` | `''` | Image name for the root `Dockerfile`, required when `push` is `true` (a build that is not pushed falls back to the repo name). A Dockerfile under `cmd/<name>/` is named `<name>` |
| `push` | `false` | Push the images to `ghcr.io/<owner>/<image>` |
| `commit` | `''` | Commit to build, for a release build. Changes the tags, see below |
| `snyk-org` | `''` | Snyk organization. Empty uses the default organization of `SNYK_TOKEN` |

Each image is built for `linux/amd64` on `ubuntu-latest` and `linux/arm64` on `ubuntu-24.04-arm`. With `push: true`, both are pushed by digest and merged into one multi-arch tag, so the same image name works on both architectures. There are no `-arm64` images.

Tags (same as `edgeXDocker.getDockerTags`):

| Build | Tags |
|-------|------|
| Push to a branch | `<sha>`, `<version>`, `<branch>`, and `latest` on `main` |
| `commit` input (release) | `<sha>`, `<version>`, `<sha>-<version>` |

`<version>` is the highest `v*` tag on the commit, without the `v` (a release tag `vX.Y.Z` wins over a dev tag `vX.Y.Z-dev.N` on the same commit). It is written to the `VERSION` file before the build and set as the `version` label. Every image also gets the `git_sha` and `arch` (`amd64` or `arm64`) labels.

`<branch>` and `latest` are only moved when the commit is still the head of the branch. A build that finishes after a newer push gets only `<sha>` and `<version>`, so it never moves them back to an older image; the newer commit's build moves them. If that newer build fails, `<branch>` and `latest` stay on the last build that moved them.

After a push to `main` (not a release build, and only from the head of the branch), each image is monitored with `snyk container monitor --project-name=ghcr.io/<owner>/<image>:main`. This replaces the Jenkins `edgex-snyk-weekly` job.

Add the caller workflows to the repository. PR check, e.g. `.github/workflows/pr.yml` (build only, nothing is pushed):

```yaml
name: PR Check
on:
  pull_request:
    branches: [main, odessa, palau]
jobs:
  make-test:
    uses: edgexfoundry/edgex-global-pipelines/.github/workflows/go-make-test.yml@stable
    secrets: inherit
    permissions:
      contents: read
      id-token: write
  docker-build:
    uses: edgexfoundry/edgex-global-pipelines/.github/workflows/go-docker-build.yml@stable
    # Only for a root Dockerfile
    # with:
    #   image-name: <image>
    permissions:
      contents: read
      packages: write
```

Dev build, e.g. `.github/workflows/build.yml`. It replaces the Dev Tag caller above, because the build must wait for the dev tag:

```yaml
name: Build
on:
  push:
    branches: [main, odessa, palau]
  workflow_dispatch:
    inputs:
      commit:
        description: Commit to build (release build)
        type: string
        required: true
jobs:
  make-test:
    if: github.event_name == 'push'
    uses: edgexfoundry/edgex-global-pipelines/.github/workflows/go-make-test.yml@stable
    secrets: inherit
    permissions:
      contents: read
      id-token: write
  dev-tag:
    if: github.repository_owner == 'edgexfoundry' && github.event_name == 'push'
    uses: edgexfoundry/edgex-global-pipelines/.github/workflows/dev-tag.yml@stable
    permissions:
      contents: write
  docker-build:
    needs: [make-test, dev-tag]
    # Push only after the tests pass and the commit is tagged. Both jobs are skipped on workflow_dispatch.
    # A dev-tag run cancelled by a newer push leaves its commit untagged, so do not build it.
    if: >-
      ${{ github.repository_owner == 'edgexfoundry' && !cancelled()
      && contains(fromJSON('["success","skipped"]'), needs.make-test.result)
      && contains(fromJSON('["success","skipped"]'), needs.dev-tag.result) }}
    # Build the pushes of a branch one at a time. Like dev-tag, only the newest pending run is kept.
    # Release builds get their own group, so a push never cancels them.
    concurrency:
      group: docker-build-${{ github.event_name == 'push' && github.ref || github.run_id }}
      cancel-in-progress: false
    uses: edgexfoundry/edgex-global-pipelines/.github/workflows/go-docker-build.yml@stable
    with:
      push: true
      commit: ${{ inputs.commit }}
      # Required for a root Dockerfile
      # image-name: <image>
    secrets: inherit
    permissions:
      contents: read
      packages: write
```

Notes:

- The caller must grant `packages: write`, also for the PR check: a reusable workflow cannot get more permissions than its caller, and the run fails if they are missing. Pull requests from forks still get a read-only token.
- Breaking change: earlier versions of `go-docker-build.yml` only needed `contents: read`. Add `packages: write` to existing PR check callers before `stable` moves to this version, or they fail to start.
- The caller must grant `id-token: write` to `make-test`, also for the PR check, for the same reason. Pull requests from forks get no OIDC token and upload tokenless.
- Breaking change: earlier versions of `go-make-test.yml` only needed `contents: read`. Add `id-token: write` to existing `make-test` callers before `stable` moves to this version, or they fail to start.
- A repository with a root `Dockerfile` must set `image-name` when `push` is `true`.
- Pushes to the same branch build one at a time. If several pushes queue up, only the newest pending build runs, and the skipped commits get no image. The workflow itself keeps `<branch>` and `latest` from moving back to an older commit.
- With `push: true`, the commit must have a version tag, so run `dev-tag.yml` first (or tag the release) or the build fails.
- A package is created in GHCR on the first push and linked to the repository that pushed it. A new package may be private: an org or package admin must set it to public.
- `secrets: inherit` passes the org secret `SNYK_TOKEN` to the reusable workflows. `go-make-test.yml` needs it also in the PR check, for `snyk test`. `go-docker-build.yml` needs it only with `push: true`, because its Snyk scan only runs after a push to `main`.
- Only non-PR runs write the build cache. Pull requests read the cache of the base branch.

### GHCR Cleanup

[.github/workflows/ghcr-cleanup.yml](.github/workflows/ghcr-cleanup.yml) is a reusable workflow that deletes old versions of the images pushed by `go-docker-build.yml`. GHCR keeps every pushed version forever unless it is deleted. PR builds are not pushed, so they need no cleanup.

| Input | Default | Description |
|-------|---------|-------------|
| `dockerfiles` | `Dockerfile cmd/*/Dockerfile` | Same as `go-docker-build.yml`, to find the image names |
| `image-name` | `''` | Same as `go-docker-build.yml` |
| `keep` | `10` | Number of newest tagged versions to keep per package |
| `protected-tags` | `latest main odessa palau` | Space-separated tags that are never deleted |
| `release-registry` | `docker.io/edgexfoundry` | Registry of released images |
| `dry-run` | `false` | Only print the versions that would be deleted |

For each package, the workflow keeps:

1. The `keep` newest tagged versions.
2. Versions with a protected tag.
3. Versions with a `<sha>-<version>` tag while `<release-registry>/<image>:<version>` does not exist, i.e. the release is not published yet.
4. The per-arch manifests that the kept multi-arch versions point to.
5. Untagged versions younger than one day, which may belong to a build that has not merged its tags yet.

All other versions are deleted. Do not use a plain "delete untagged versions" rule instead: the per-arch manifests behind a multi-arch tag are untagged, and deleting them breaks the image.

Add a caller workflow to the repository, e.g. `.github/workflows/ghcr-cleanup.yml`:

```yaml
name: GHCR Cleanup
on:
  schedule:
    - cron: '0 3 * * 0'
  workflow_dispatch:
    inputs:
      dry-run:
        type: boolean
        default: true
jobs:
  cleanup:
    if: github.repository_owner == 'edgexfoundry'
    uses: edgexfoundry/edgex-global-pipelines/.github/workflows/ghcr-cleanup.yml@stable
    with:
      # Scheduled runs have no inputs, so they really delete
      dry-run: ${{ inputs.dry-run == true }}
      # Same as go-docker-build.yml, required for a root Dockerfile
      # image-name: <image>
    permissions:
      contents: read
      packages: write
```

Notes:

- If listing or inspecting the versions of an image fails, that image is skipped (nothing is deleted from it), the other images are still cleaned up, and the job fails at the end. A failed deletion also fails the job at the end. A package that does not exist yet is skipped without failing.
- The workflow uses `GITHUB_TOKEN`. It can delete versions of packages the repository pushed with `GITHUB_TOKEN`, because that repository gets admin access to them.
- In expressions, a missing input is `null` and `null == false` is true, so write `inputs.dry-run == true`, not `inputs.dry-run != false`.
