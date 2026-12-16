# REVIEW.md

How to review a pull request in this repo, for people and for review agents. Claude Code Review, Devin Review and CodeRabbit read this file directly. Codex reaches it through the [Review guidelines](AGENTS.md#review-guidelines) section of `AGENTS.md`.

This file says what to look for and how to report it. The rules themselves live in [`AGENTS.md`](AGENTS.md) and the topic files in [`docs/agents/`](docs/agents/). Hold the change to those rules, and link the rule in a finding instead of restating it here.

## What to report

- **Report only what the change introduces.** A defect in code the PR did not touch is out of scope. The exception is new code that makes an old defect reachable, depends on it, or ignores an existing contract. Then report it against the new line and name the old behavior it exposes.
- **Say how sure you are.** Mark a finding _verified_ when you traced both the defect and the path that triggers it. Mark it _theoretical_ when you did not.
- **Don't repeat the PR discussion.** Skip a finding already raised, fixed or declined in a thread, including resolved threads. Raise it again only with new evidence or when the fix does not cover it.
- **Skip what CI already enforces.** The `validate`, `zizmor` and `actionlint` jobs in [`validate.yml`](.github/workflows/validate.yml) validate the Renovate configs, audit workflows, and lint workflows and tracked shell scripts. Spend the review on what no check can see: policy intent, which repositories and updates a rule matches, and what changes for consumers.
- **No praise and no summary of the diff.**

## Severity

| Level | Meaning |
| ----- | ------- |
| P1 | Must fix before merge. The change breaks its own core guarantee, opens a security hole, or prevents normal updates across consuming repositories. |
| P2 | A real bug whose trigger is an edge case, a failure path or a race, or whose impact is limited. |
| P3 | A broken repo convention, a missing test for a minor path, or a cleanup. |

A severity label doesn't change with how likely the code is to run today, and that includes code behind a feature flag.

## Code behind a feature flag

This repo has no feature flags today. If a change adds one, these rules apply.

**Review flag-gated code to the same depth as code that ships on.** A PR that adds or changes behavior behind a default-off flag is the only review that code gets. Nobody reviews it again when the flag is turned on, so turning it on should need no further review.

- **Review the flag-on path as if it were live for every user.** Hold it to every check below. "It's behind a flag" or "only a few people have it" never lowers a finding's severity or makes it a follow-up.
- **Check the flag-off path too.** With the flag off, behavior must match the trunk exactly, including the data the code writes. Check that shared behavior still works for anything the flag-on path wrote, in case the flag is turned back off.
- **Check the gate itself.** The flag is declared and read in one place, not re-checked in different shapes at each call site, and its default fits what it controls.
- **Tests cover the flag-on path.** A test suite that only runs the flag's default doesn't test the new behavior. Ask for tests that run with the flag on, and for one that shows the flag-off path is unchanged when the change touches shared code.
- **Flag "before enabling" debt.** A TODO, a "fine for now", a stub or a missing piece the code needs before the flag can go on is a finding. Ask the author to finish it in the PR or to name it in the PR body as a blocker for turning the flag on.
- **Review a flip as a launch.** A PR that changes a flag's default or removes the flag puts every PR that built the gated path in front of all users. Check that those PRs had tests for the flag-on path and that no "before enabling" blockers are still open. Say so in the review if you could not check.

## What to check

Open the topic file for each area the diff touches ([by topic and by path](AGENTS.md#topic-files)) and hold the change to it. Consuming repositories read the shared preset from `main`, so check what the change does as soon as it merges.

**Renovate presets**

- Changes to the release-age wait, `automerge`, `vulnerabilityAlerts`, `rangeStrategy` or `pinDigests` have explicit approval. Shared rules apply across repositories; rules specific to one repository belong in its own config. Each rule explains its reason beside it ([policy](docs/agents/renovate-preset.md#policy)).
- Check which updates match a changed rule and how it interacts with other rules. Check both the base preset and the result for public repositories, which extend `public.json5` after `default.json5` ([public repositories](docs/agents/renovate-preset.md#public-repositories)).
- When a preset change was tested against a consuming repository, the branch-specific `extends` entry stayed in a scratch copy ([validating and testing](docs/agents/renovate-preset.md#validating-and-testing)).

**GitHub Actions**

- Each write, `id-token` or non-`contents` permission carries a comment saying what needs it, and a new `# zizmor: ignore[...]` says why the finding is safe. No audit is disabled to get a check green ([GitHub Actions](docs/agents/github-actions.md#github-actions--pinned-to-a-commit-sha)).
- The daily scan fails on findings without leaking their details into public logs, issues or PRs ([daily scan](docs/agents/github-actions.md#advisories-in-what-is-already-merged--the-daily-scan)).

**Scope**

- The PR does one thing. Unrelated edits and hand-bumped versions or pins are findings ([this repository's own config](docs/agents/renovate-preset.md#this-repositorys-own-config)).
- The preset is public: no secrets, tokens or internal hostnames ([policy](docs/agents/renovate-preset.md#policy)).

## Reporting

One comment per finding, anchored on a line the PR changed:

```markdown
**P1 · verified: <the defect, as one claim>.** <Why it happens, naming the code.> <The trigger, in one sentence.>

Fix: <one line>.
```

When the diff is clean, say so in one line. Don't invent findings.
