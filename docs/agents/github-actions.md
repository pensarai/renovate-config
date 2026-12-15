# GitHub Actions

**When this applies:** changing a workflow under `.github/workflows/`, `.github/zizmor.yml` or `.github/actionlint.yaml`.

## GitHub Actions — pinned to a commit SHA

A tag such as `@v4` can be repointed by whoever controls the action's repository, and the next run then executes their code. So nothing a workflow runs is referenced by a movable name. The `zizmor` job in `.github/workflows/validate.yml` checks the action pins on every PR (config: `.github/zizmor.yml`).

- **Actions are pinned to a full commit SHA with the full version in a comment**: `uses: owner/repo@<40-character SHA> # v4.2.2`. This includes GitHub's own `actions/*`. The comment must be the release the SHA belongs to (`# v4` is rejected); upgrade tooling reads the version from it.
- **Every image a workflow runs carries a digest**, including one passed to `docker run`: `name:tag@sha256:<digest>`.
- **Find the SHA from the release tag**: `gh api repos/<owner>/<repo>/git/ref/tags/<tag> --jq .object`. When `.type` is `tag`, follow it with `gh api repos/<owner>/<repo>/git/tags/<sha> --jq .object.sha`. Pin a release that has been out for at least 7 days.
- **Reach for `gh` or a few lines of shell before adding a third-party action.** Every action is code that runs with the job's token.
- **Check locally** with `zizmor --pedantic --strict-collection .` (`brew install zizmor`). Set `GH_TOKEN` to include the checks that need the GitHub API.
- **PRs run zizmor offline; the online audits run every morning.** A new advisory on a pinned action must not turn every PR red, so `validate.yml` sets `online-audits: false`. The daily scan runs them (see [below](#advisories-in-what-is-already-merged--the-daily-scan)).
- **Workflows are linted for correctness** by the `actionlint` job in `validate.yml`: actionlint on every workflow, including shellcheck at warning severity on the scripts in `run:` steps. Both are pinned release binaries, checked against a SHA-256 and moved by Renovate. Run it locally with `SHELLCHECK_OPTS=--severity=warning actionlint` from the repo root, at the versions pinned there. Its config is `.github/actionlint.yaml`; it ignores only GitHub syntax actionlint does not know yet: the self-repository `uses: $/…` form, for the exact workflows called that way, so a misspelled `$/` call still fails. A new `$/` call needs its workflow added to the list there.
- **Permissions start empty.** Every workflow sets `permissions: {}`, and each job lists only what it uses. Each write, `id-token` or non-`contents` grant carries a comment saying what needs it.
- **Expressions never go inside a script.** Pass `${{ … }}` values to `run:` steps through `env:` and quote them (`"$BRANCH"`). Default variables like `$GITHUB_EVENT_NAME` and `$GITHUB_SHA` are already in the environment.
- **Checkouts set `persist-credentials: false`** unless a later step runs git against the remote.
- **CI workflows set a `concurrency` group** that cancels superseded PR runs.
- **Never disable an audit or add an ignore to get a check green.** An ignore in `.github/zizmor.yml` or an inline `# zizmor: ignore[...]` comment says why the finding is safe, and needs a review. Otherwise fix the finding, or ask.

## Advisories in what is already merged — the daily scan

A pinned action that was clean when it merged can get an advisory later. The PR check runs zizmor offline and judges only the PR, so `.github/workflows/security-daily.yml` scans every workflow on `main` every morning (cron `52 13 * * *`: 8:52am EST, 9:52am EDT), through the reusable `security-scan.yml`. This repository has no lockfile, so there is no OSV scan, and no images to scan.

- **What it scans**: every workflow, with zizmor's online audits from the pinned release binary: a pinned action with a known advisory, an impostor commit, a version comment that does not match its SHA. Any finding fails the run.
- **The run is the record; nothing is posted anywhere.** The run fails on a finding or on a scan that did not complete. No issue, no secret, no write permission.
- **This repository is public, so the run is redacted** (`redact: true`): its log and summary show only pass or fail and a count, and it keeps no findings artifact. **Never write a finding's advisory, action or path into an issue, PR, commit message or log here.** Fix it, and describe the fix without naming the advisory.
- **The detail, locally**: `GH_TOKEN=$(gh auth token) zizmor --pedantic --strict-collection .` (or `--format json`) in a checkout of `main`, with the zizmor version pinned in `security-scan.yml`. This is how a person or an automation sees what a red run found.
- **It blocks nothing**: not PRs, not the preset.
- **Fixing a finding**: a flagged SHA-pinned action is fixed by opening its update from Renovate's dependency dashboard, since pinned actions get no security fast-track; a workflow finding is fixed as the zizmor audit describes. An ignore follows the rule above: never just to get the run green.
