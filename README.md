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

`<version>` is the highest `v*` tag on the commit, without the `v` (a release tag `vX.Y.Z` wins over a dev tag `vX.Y.Z-dev.N` on the same commit). A release build only looks at release tags `vX.Y.Z`, so an LTS commit with both `v4.0.2` and `v4.1.0-dev.23` is built as `4.0.2`. A push to a branch other than `main` also prefers a release tag, so the first build of a new LTS branch gets the same version. The version is written to the `VERSION` file before the build and set as the `version` label. Every image also gets the `git_sha` and `arch` (`amd64` or `arm64`) labels.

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
- With `push: true`, the commit must have a version tag, so run `dev-tag.yml` first or the build fails. A release build (`commit` input) needs a release tag `vX.Y.Z`; a dev tag is not enough.
- A package is created in GHCR on the first push and linked to the repository that pushed it. A new package may be private: an org or package admin must set it to public.
- `secrets: inherit` passes the org secret `SNYK_TOKEN` to the reusable workflows. `go-make-test.yml` needs it also in the PR check, for `snyk test`. `go-docker-build.yml` needs it only with `push: true`, because its Snyk scan only runs after a push to `main`.
- Only non-PR runs write the build cache. Pull requests read the cache of the base branch.

### CD Release

[.github/workflows/cd-release.yml](.github/workflows/cd-release.yml) is a reusable workflow that releases the repositories described by the release yaml files of [cd-management](https://github.com/edgexfoundry/cd-management). It replaces the Jenkins `edgeXRelease` pipeline. The `release` and `release-lts` branches both use it.

| Input | Default | Description |
|-------|---------|-------------|
| `files` | `''` | Space-separated glob patterns of release yaml files. Empty uses the `release/*.yaml` files changed by the push or pull request |
| `dry-run` | `true` | Only print what would be pushed, triggered and published |

A real release needs these in cd-management. A dry run needs none of them:

| Name | Type | Description |
|------|------|-------------|
| `RELEASE_APP_CLIENT_ID`, `RELEASE_APP_PRIVATE_KEY` | secret | GitHub App installed on every released repository, with write access to contents, pull requests and actions |
| `DOCKER_USERNAME` | variable | Docker Hub user |
| `DOCKER_PASSWORD` | secret | Docker Hub password |

The workflow lints and validates the release yaml files, then runs one job per file:

1. Checks the commit, the branch, the tag, `build.yml` and an existing `vendor` directory before anything is pushed.
2. Pushes the tag `v<version>`, the vanity tag `v<major>.<minor>` (unless `createVanityTag: false`) and the semver bump to `<next patch>-dev.1` in one atomic push. With `lts: true`, `<releaseName>` is the released branch. If it does not exist, it is created from `commitId` in the same push; otherwise it is reused. With `gitTag: false`, or if the tag already exists, a missing LTS branch is pushed without a tag, together with its semver version if the repository has a `semver` branch.
3. Runs `build.yml` of the repository on `main` with the `commit` input and waits for it.
4. Copies `ghcr.io/edgexfoundry/<image>:<commitId>-<version>` to `docker.io/edgexfoundry/<image>:<version>`. An existing version is skipped with a warning unless `dockerForce: true`.
5. Waits for the GitHub Release, which `release.yml` of the repository creates when the tag is pushed.
6. With `apiInfo`, opens a PR against the released branch that sets the version in `openapi/*.yaml` to `nextReleaseVersion`.

Release yaml example:

```yaml
---
name: 'device-modbus-go'
version: '4.0.3'
releaseName: 'palau'
releaseStream: 'palau'
lts: true
repo: 'https://github.com/edgexfoundry/device-modbus-go.git'
commitId: '<full commit SHA>'
gitTag: true
dockerForce: false
dockerImages: true
docker:
  - image: ghcr.io/edgexfoundry/device-modbus
    destination:
      - docker.io/edgexfoundry/device-modbus
```

Add a caller workflow to cd-management, e.g. `.github/workflows/release.yml`:

```yaml
name: Release
on:
  push:
    branches: [release, release-lts]
    paths: ['release/*.yaml']
  pull_request:
    branches: [release, release-lts]
    paths: ['release/*.yaml']
  workflow_dispatch:
    inputs:
      files:
        description: Release yaml files, e.g. release/sample-service.yaml
        type: string
        required: true
      dry-run:
        type: boolean
        default: true
jobs:
  release:
    if: github.repository_owner == 'edgexfoundry'
    uses: edgexfoundry/edgex-global-pipelines/.github/workflows/cd-release.yml@stable
    with:
      files: ${{ inputs.files }}
      dry-run: ${{ github.event_name == 'pull_request' || inputs.dry-run == true }}
    secrets: inherit
    permissions:
      contents: read
```

Notes:

- The caller must be on both `release` and `release-lts`. `workflow_dispatch` also needs it on `main`, the default branch; then select `release` or `release-lts` when starting it.
- A failed release can be re-run: a tag on the same commit, built images and published images are skipped. A tag on another commit fails the release.
- The GHCR packages must be public, because cd-management has no access to private packages of other repositories.
- A dry run does not test the permissions of the GitHub App or whether the GHCR images can be read.
- Unlike Jenkins, an LTS release does not run `make vendor` or add a `ci(lts-release)` commit: `commitId` itself is tagged. If the LTS branch has a `vendor` directory, run `make vendor` with every `go.mod` change and commit the result, or the release fails before anything is pushed.
- A new LTS branch and `<releaseStream>` never share a dev version. If `<releaseStream>` is still on the minor version of the LTS release, it moves to the next minor version, and the LTS branch continues its version if that is higher than `<next patch>-dev.1`. For the first LTS release `4.0.0` from `main`:

  | `main` before | LTS branch | `main` after |
  |---------------|------------|--------------|
  | `4.0.1-dev.1` | `4.0.1-dev.1` | `4.1.0-dev.1` |
  | `4.0.1-dev.4` | `4.0.1-dev.4` | `4.1.0-dev.1` |
  | `4.1.0-dev.148` | `4.0.1-dev.1` | `4.1.0-dev.148` |
  | `4.1.0-dev.148`, and the tag `v4.0.1-dev.3` exists | `4.0.1-dev.4` | `4.1.0-dev.148` |

  If the next version of `main` is a major version, set it on the `semver` branch by hand.
- A commit that already has a higher release tag cannot be released with `dockerImages: true`, because its images would be built with the higher version.
- Not verified yet: GitHub may refuse the push of a new LTS branch if the GitHub App has no write access to workflows. Test the first LTS release on a sandbox repository, and add that permission if the push is refused.
- Tags are not signed, and `docs: true` (`edgeXReleaseDocs`) is ignored with a warning.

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
