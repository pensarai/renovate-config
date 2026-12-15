# The Renovate preset

**When this applies:** changing `default.json5`, `public.json5` or `.github/renovate.json5`: adding or changing a policy setting, package rule, group or custom manager, documenting the `# renovate:` comment shapes, or reviewing a Renovate PR in this repository.

`default.json5` is the upgrade policy every Pensar repository shares. Each one's Renovate config extends it as `github>pensarai/renovate-config:default.json5`, and Renovate reads it from `main`, so a change here changes upgrades in every repository as soon as it merges.

## Policy

- **Do not change the policy without asking**: the release-age wait (`minimumReleaseAge`, `internalChecksFilter`, a package rule that shortens either), `automerge`, `vulnerabilityAlerts`, `rangeStrategy` or `pinDigests`.
- **Only rules every repository can use go here.** A rule that names one repository's paths, packages or labels goes in that repository's own Renovate config.
- **Keep the reason for each rule in a comment beside it.** The file is public: no secrets, tokens or internal hostnames.

## Public repositories

- **A public repository extends `public.json5` after `default.json5`**, in that order:

  ```json5
  extends: [
    'github>pensarai/renovate-config:default.json5',
    'github>pensarai/renovate-config:public.json5',
  ],
  ```

  A preset cannot tell whether the repository reading it is public, so a public repository opts in. A private one extends only `default.json5`.
- **It removes the copied advisory from security PRs, nothing else.** Their body leaves out `{{{notes}}}`, which holds the advisory's summary, details, PoC, severity and references. The `[SECURITY]` title, the branch name, the release notes and the PR opening at once all stay, so the fix PR still names the package. `dependencyDashboard.osvVulnerabilitySummary` stays `none`, so the dashboard issue lists no advisories.
- **Its `prBodyTemplate` is Renovate's default template without `{{{notes}}}`.** If Renovate changes its default, copy the new one here, minus `{{{notes}}}`. Settings under `vulnerabilityAlerts` override every other rule, so in a public repository no `prBodyNotes` reach a security PR, the repository's own included.
- **Changing it changes `vulnerabilityAlerts`**, so the policy rule above applies: ask first.

## Comments on pins

- **A repository that extends this preset marks each pin the custom managers read with a `# renovate:` comment directly above it**, in the shapes the comments in `default.json5` show: `ADD --checksum` downloads in Dockerfiles, `*_VERSION` and `*_SHA256` lines in workflows, and Pulumi providers in `sst.config.ts`. A pin with no comment is never updated.
- **No comment on a version an action pins for you.** `zizmorcore/zizmor-action` installs only the zizmor versions its commit bundles a hash lock for, so its `version:` is `latest`, which resolves to that bundled lock, and zizmor moves with the action SHA. A `# renovate:` comment there would propose a zizmor release the pinned action cannot install.

## Validating and testing

- **Validate before you push**: `docker run --rm -v "$PWD:/w:ro" -w /w --entrypoint renovate-config-validator renovate/renovate:<version> --strict --no-global default.json5 public.json5 .github/renovate.json5`. The `validate` check runs the same command.
- **To test a change against a repository**, point that repository's `extends` entry at your branch (`github>pensarai/renovate-config:default.json5#<branch>`) in a scratch copy and run a lookup dry run (`RENOVATE_PLATFORM=local`, `RENOVATE_DRY_RUN=lookup`), never in a commit.

## This repository's own config

`.github/renovate.json5` updates this repository's own pins in `.github/workflows/`: the action SHAs, the Renovate image, and the release binaries the workflows install (the zizmor release the daily scan runs, and the actionlint and shellcheck releases the `actionlint` job runs; the preset's workflow-version manager reads these). This repository is public, so it extends both presets like every other public repository, and reads them from `main`, not from your branch.

- **It holds only what is specific to this repository**, such as the manager for the Renovate image in `validate.yml`. A rule another repository would need goes in `default.json5`.
- **Upgrades come from Renovate, and nothing auto-merges.** A human reviews and merges every bot PR here too.
