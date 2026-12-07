# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

Container images for Consul, Vault and OpenBao built **from upstream source**, with `github.com/hashicorp/go-discover` swapped for the fork `github.com/socheatsok78-lab/go-discover` (branch/tag `go-netaddrs-*`), which adds `hashicorp/go-netaddrs` as a discovery provider. Images publish to `ghcr.io/socheatsok78-lab/<target>:<version>` for `linux/amd64` and `linux/arm64`. There is no application code here, only Dockerfiles, bake files and CI.

## Layout and build model

Each target directory (`consul/`, `vault/`, `openbao/`) has the same shape:

- `base/Dockerfile`: the runtime image (alpine, user, dirs, volumes, ports, entrypoint). Never published on its own (tag `:base-cacheonly`).
- `<version>/Dockerfile`: one per upstream release. Multi-stage: clone upstream at `v${VERSION}` → build the UI with Node → `go mod edit -replace` go-discover with the fork, `go mod tidy`, cross-compile with `CGO_ENABLED=0 GOARCH=$TARGETARCH` on `$BUILDPLATFORM` → `FROM <target>` copies the binary into the base.
- `docker-bake.hcl`: `<target>_base` builds `base/`, and the `<target>` target uses `context = "${VERSION}"` and injects the base through `contexts = { "<target>" = "target:<target>_base" }`. That is why the final stage of each versioned Dockerfile is `FROM consul` / `FROM vault` / `FROM openbao`. `VERSION` is required, and bake validation fails if it is empty.

Per-target quirks:
- OpenBao Dockerfiles reuse `ARG VAULT_VERSION` for the OpenBao version, pin an exact `GO_VERSION` per release that usually changes with every OpenBao release, so check upstream's Go version when bumping, inject `version.fullVersion` through ldflags, install the binary as `/bin/bao` with a `/bin/vault` symlink, and run as `USER openbao`.
- Vault's `base/Dockerfile` pulls `docker-entrypoint.sh` from upstream `main` at build time, so it is not pinned.
- Vault runs `go mod tidy` in `api/` and `sdk/` too. Consul and OpenBao have those lines commented out.

## Adding a new upstream version (the most common change)

Copy the latest version dir and bump the first `ARG <X>_VERSION=` line:

```sh
cp -r vault/2.1.0 vault/2.1.1 && sed -i '' '1s/2.1.0/2.1.1/' vault/2.1.1/Dockerfile
```

Then check the other pinned ARGs. `GO_VERSION` and `NODE_VERSION` follow upstream's requirements (OpenBao bumps `GO_VERSION` almost every release). `GO_DISCOVER_VERSION` (a `go-netaddrs-vX.Y.Z` tag of the fork) differs across versions, so new versions should use the newest `go-netaddrs-v*` branch on the fork (see the next section), not necessarily the one in the copied file. Branches and PRs follow the pattern `<target>/<version>` (e.g. `vault/2.1.0`), one version per PR.

## Keeping the go-discover fork current

The fork's `go-netaddrs-v<X.Y.Z>` branches are generated from [`socheatsok78-lab/go-discover-patches`](https://github.com/socheatsok78-lab/go-discover-patches): each branch is the upstream `hashicorp/go-discover` tag plus one `Add go-netaddrs provider` commit that applies `discover.go.patch` and updates `go.mod`/`go.sum`. **When working on this repo, check whether the fork needs updating first:**

```sh
gh api repos/hashicorp/go-discover/tags --jq '.[].name' | head -5                                   # upstream releases
gh api repos/socheatsok78-lab/go-discover/branches --paginate --jq '.[].name' | grep go-netaddrs-v  # fork branches
gh api repos/socheatsok78-lab/go-discover-patches/commits --jq '.[0:5][] | .commit.committer.date+" "+(.commit.message|split("\n")[0])'
```

- An upstream tag with no matching `go-netaddrs-v*` branch means the fork is behind. Create the branch from `go-discover-patches` (its README has the steps, or run `/sync-upstream` in that repo), and don't pin it here until it exists.
- A patches-repo commit newer than a fork branch's head commit may mean the branches need regenerating. Read the diff before deciding, because some commits only touch docs or fix the patch file itself.
- Once a new branch exists, new version dirs should use it for `GO_DISCOVER_VERSION`. Leave existing version dirs alone unless asked.

## Local commands

Run from the repo root (dispatches into the target dir) or from inside a target dir:

```sh
make vault            # print TARGET / VERSION (VERSION auto-detected as newest <version>/ dir)
make vault print      # docker buildx bake vault --print
make vault build      # bake for the local platform only (--set *.platform=)
```

To build a specific version, pass `VERSION` as a **make argument**: `make -C vault build VERSION=2.0.4` (or `make vault build VERSION=2.0.4`). `VERSION=2.0.4 make …` is silently ignored because the Makefile assigns `VERSION :=`, and make variables override the environment. Alternatively run `cd vault && VERSION=2.0.4 docker buildx bake vault --set '*.platform='`. Full source builds (UI and Go) are slow. Use `print` to check bake changes.

CI matrix scripts can be dry-run locally (they need `jq`; `GITHUB_OUTPUT` defaults to `/dev/null`):

```sh
./.github/scripts/generate-build-matrix.sh vault            # all versions of a target
GITHUB_HEAD_REF=x ./.github/scripts/generate-pr-build-matrix.sh   # diff vs origin/main (git fetch first)
```

## CI (`.github/workflows/`)

- `pr-build.yml`: `generate-pr-build-matrix.sh` diffs against `origin/main`. A changed `<target>/<version>/Dockerfile` builds that version. A change to `<target>/base/` or `<target>/docker-bake.hcl` rebuilds **every** version of that target. An empty `<target>/<version>/.empty` file also triggers a build of that version. Builds do not push by default. With the **`pr-pull` label**, CI logs in, pushes to GHCR, writes the GHA cache, and then **auto-merges the PR** (`gh pr merge --merge --delete-branch`).
- `build.yml`: manual `workflow_dispatch` with optional `target`/`version`/`push`. The script only honours `target` when `version` is also set. If either is blank, it rebuilds **every version of every target**. Always writes the GHA cache, but pushes only when `push=true`.
- `use-docker-buildx-bake.yml`: reusable workflow. Runs `docker/bake-action` with `source: {{defaultContext}}:<target>` (the target dir is the bake cwd), merges metadata-action and github-metadata-action bake files (the `docker-metadata-action` / `github-metadata-action` targets that `<target>` inherits), and sets `BUILDKIT_CONTEXT_KEEP_GIT_DIR=1`.
