# AGENTS.md

**This is the root instruction file for every coding agent working in this repo.** `CLAUDE.md` is a symlink to it, so Claude Code, Cursor, Codex and anything else that looks for one name or the other all load the same rules. Rules for one area or one kind of change live in `docs/agents/`, listed under [Topic files](#topic-files). Add a rule once, in the file for its topic; never copy it into a second file.

This repository is Pensar's shared Renovate preset. Every Pensar repository extends `default.json5`, and every public one also extends `public.json5` after it, so a change here changes upgrades in every repository as soon as it merges to `main`.

## Repo contract

The facts shared skills and agents read to work in this repo.

| Key        | Value                                                                                                                                                                                                                                                                            |
| ---------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Trunk      | `main`, the default branch. Renovate reads the preset from it.                                                                                                                                                                                                                   |
| Bootstrap  | None. Needs Docker for the validator, and [zizmor](https://docs.zizmor.sh/) (`brew install zizmor`), [actionlint](https://github.com/rhysd/actionlint) and [shellcheck](https://www.shellcheck.net/) for the workflow checks, at the versions pinned in `validate.yml`.        |
| Validation | `docker run --rm -v "$PWD:/w:ro" -w /w --entrypoint renovate-config-validator renovate/renovate:<version> --strict --no-global default.json5 public.json5 .github/renovate.json5`, `zizmor --pedantic .`, `scripts/shellcheck.sh` and `SHELLCHECK_OPTS=--severity=warning actionlint`, from the repo root. The `validate`, `zizmor` and `actionlint` jobs run the same checks on every PR. |
| Format     | None; there is no formatter.                                                                                                                                                                                                                                                     |
| Worktrees  | `../renovate-config-worktrees/<branch>` beside the main checkout, with each `/` in the branch name replaced by `-`. Never inside the repo.                                                                                                                                       |
| Review     | [`REVIEW.md`](REVIEW.md): what reviewers and review agents check and how they report it |

## Non-negotiables

The rules that keep getting re-decided, and where the detail lives. Read the linked section before working in that area.

|                                                                                                                                          |                                                                                       |
| ---------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- |
| **Do not change the policy without asking**: the release-age wait, `automerge`, `vulnerabilityAlerts`, `rangeStrategy` or `pinDigests` | [Policy](docs/agents/renovate-preset.md#policy)                                       |
| **Only rules every repository can use go in the preset**; one repository's paths, packages or labels go in its own config               | [Policy](docs/agents/renovate-preset.md#policy)                                       |
| **The preset is public**: no secrets, tokens or internal hostnames, and the reason for each rule in a comment beside it                  | [Policy](docs/agents/renovate-preset.md#policy)                                       |
| **Every pin a custom manager reads has a `# renovate:` comment above it**, except a version an action pins for you, such as zizmor's     | [Comments on pins](docs/agents/renovate-preset.md#comments-on-pins)                     |
| **Validate before you push**; test against a repository in a scratch copy, never in a commit                                             | [Validating and testing](docs/agents/renovate-preset.md#validating-and-testing)       |
| **Actions pinned to a SHA, images to a digest, jobs least-privilege**; the `zizmor` job checks the actions and permissions, and the `actionlint` job checks every workflow and its `run:` scripts | [GitHub Actions](docs/agents/github-actions.md#github-actions--pinned-to-a-commit-sha) |
| **An advisory in merged code fails the daily scan's run**; the run is public and redacted, so a finding's detail never goes in an issue, PR or log | [Daily scan](docs/agents/github-actions.md#advisories-in-what-is-already-merged--the-daily-scan) |

## Topic files

Rules that apply to one area or one kind of change live in `docs/agents/<topic>.md`, one file per topic, and each file opens with a line saying when it applies. **Before you change an area, open its topic file and follow it.** Nothing loads these files for you: agent tools read instruction files differently, so this index is how you find them. The non-negotiables above stay in this file so they are always loaded; the topic file holds the detail. Look a change up by topic or by the paths it touches, and open every file that matches.

**By topic**

| Topic                                                                  | File                                                   |
| ---------------------------------------------------------------------- | ------------------------------------------------------ |
| The shared presets, `# renovate:` comments and this repository's config | [`renovate-preset.md`](docs/agents/renovate-preset.md) |
| GitHub Actions                                                         | [`github-actions.md`](docs/agents/github-actions.md)   |

**By path**

| Changing                                     | Open                                                   |
| -------------------------------------------- | ------------------------------------------------------ |
| `default.json5`, `public.json5`, `.github/renovate.json5` | [`renovate-preset.md`](docs/agents/renovate-preset.md) |
| `.github/workflows/`, `.github/zizmor.yml`, `.github/actionlint.yaml` | [`github-actions.md`](docs/agents/github-actions.md)   |

## Review guidelines

When you review a pull request in this repo, or are asked to, follow [`REVIEW.md`](REVIEW.md): what to report, the P1–P3 severities, how to review code behind a feature flag, and the comment format. It applies to every reviewer, Codex included.
