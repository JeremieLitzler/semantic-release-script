# Adopting release.sh in a project

How to release a repository with `release.sh`: try it locally, then wire it into GitHub Actions. The options, exit codes and guards are in the [README](../README.md); the setups it accepts are in [supported-setups.md](supported-setups.md).

## Requirements

- `git`, `bash` 4+ and the [GitHub CLI](https://cli.github.com/).
- Locally, `gh` logged in (`gh auth login`). In CI, `GH_TOKEN` in the environment.
- A full clone: a shallow one is refused (`fetch-depth: 0` in CI).
- Releasable commits follow the conventional commits format: `feat` bumps the minor, `!` or `BREAKING CHANGE` the major, anything else the patch.

## 1. Try it locally

Download the script into a scratch directory outside the repository, or vendor it at `scripts/release/release.sh`, then run it from a checkout of the trunk:

```bash
./scripts/release/release.sh --check     # would a release refuse right now, and why?
./scripts/release/release.sh --dry-run   # the version and the notes, nothing written to a remote
```

With no `v*` tag yet, the first release lands on `0.0.1`, `0.1.0` or `1.0.0` depending on the commits. To start at `1.0.0` whatever they say, add `--level major` (see [The first release](../README.md#the-first-release)).

## 2. Pin a script version

The workflow below downloads `release.sh` at a pinned commit rather than running the copy on the commit being released. Pin the SHA of a release tag, never the tag name, because a tag can be moved and a SHA cannot:

```bash
gh api repos/JeremieLitzler/semantic-release-script/commits/vX.Y.Z -q .sha
```

Take `vX.Y.Z` from `gh release list -R JeremieLitzler/semantic-release-script`.

## 3. Add the workflow

`.github/workflows/release.yml`, a trimmed copy of this repository's own [release workflow](../.github/workflows/release.yml). Replace `main` if the default branch is another, and the SHA with the one from step 2:

```yaml
name: release

on:
  push:
    branches: [main, 'release/**']

env:
  # Tag vX.Y.Z
  RELEASE_SCRIPT_REF: <the 40-character SHA>

permissions:
  contents: read

jobs:
  preview:
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
        with:
          fetch-depth: 0
      - name: Fetch the pinned release.sh
        run: |
          curl -fsSL "https://raw.githubusercontent.com/JeremieLitzler/semantic-release-script/${RELEASE_SCRIPT_REF}/scripts/release/release.sh" \
            -o "$RUNNER_TEMP/release.sh"
          chmod +x "$RUNNER_TEMP/release.sh"
      - name: Dry-run the release
        env:
          GH_TOKEN: ${{ github.token }}
        run: |
          set +e
          "$RUNNER_TEMP/release.sh" --dry-run --level-from "$GITHUB_REF_NAME"
          code=$?
          [[ $code -eq 0 || $code -eq 2 ]]   # 2: nothing to release

  publish:
    if: startsWith(github.ref, 'refs/heads/release/')
    runs-on: ubuntu-latest
    permissions:
      contents: write
    concurrency:
      group: release-publish
      cancel-in-progress: false
    env:
      GH_TOKEN: ${{ github.token }}
    steps:
      - uses: actions/checkout@v7
        with:
          fetch-depth: 0
      - name: Fetch the pinned release.sh
        run: |
          curl -fsSL "https://raw.githubusercontent.com/JeremieLitzler/semantic-release-script/${RELEASE_SCRIPT_REF}/scripts/release/release.sh" \
            -o "$RUNNER_TEMP/release.sh"
          chmod +x "$RUNNER_TEMP/release.sh"
      - name: Set the git identity of the tag
        run: |
          git config user.name "github-actions[bot]"
          git config user.email "41898282+github-actions[bot]@users.noreply.github.com"
      - name: Cut the release
        run: |
          set +e
          "$RUNNER_TEMP/release.sh" --yes --level-from "$GITHUB_REF_NAME"
          code=$?
          [[ $code -eq 0 || $code -eq 2 ]]   # 2: nothing to release
```

The fetch step appears in both jobs on purpose, see [ADR 0002](adr/0002-the-release-sh-download-is-repeated-in-each-job.md).

## 4. Release

- **Preview**: every push to the trunk dry-runs the release and writes nothing.
- **Publish**: push a `release/*` branch cut from the trunk. The tag and the GitHub release are created.
- **Force the level**: name the branch `release/major/<id>`, `release/minor/<id>` or `release/patch/<id>`. A level below what the commits imply is refused.

## Reading the result

The job's exit code is the contract: `0` released or previewed, `2` nothing to release, `3` refused by a guard, `1` an error. See [Exit codes](../README.md#exit-codes). To read the version in a later step, add `--summary <file>` ([The release summary](../README.md#the-release-summary)).

When a run is refused or stops, `./scripts/release/release.sh --check` lists every check that stands in the way, with the fix.

## Going further

This repository's own workflow adds a manual dispatch, a bats test gate before publish, a check that the `release/*` ref is contained in the trunk, deletion of the release branch after publishing, and a job summary. Copy from it as needed. To move the pin later, see [upgrade-release-sh.md](agents/upgrade-release-sh.md).
