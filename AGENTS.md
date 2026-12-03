# AGENTS.md

This repository is Pensar's shared Renovate preset. Every Pensar repository extends `default.json5`, so a change here changes upgrades in every repository as soon as it merges to `main`.

- **Do not change the policy without asking**: the release-age wait (`minimumReleaseAge`, `internalChecksFilter`, a package rule that shortens either), `automerge`, `vulnerabilityAlerts`, `rangeStrategy` or `pinDigests`.
- **Only rules every repository can use go here.** A rule that names one repository's paths, packages or labels goes in that repository's own Renovate config.
- **A repository that extends this preset marks each pin the custom managers read with a `# renovate:` comment directly above it**, in the shapes the comments in `default.json5` show: `ADD --checksum` downloads in Dockerfiles, `*_VERSION` and `*_SHA256` lines in workflows, and Pulumi providers in `sst.config.ts`. A pin with no comment is never updated. **No comment on a version an action pins for you**: `zizmorcore/zizmor-action` installs only the zizmor versions its commit bundles a hash lock for, so its `version:` is `latest`, which resolves to that bundled lock, and zizmor moves with the action SHA. A `# renovate:` comment there would propose a zizmor release the pinned action cannot install.
- **Keep the reason for each rule in a comment beside it.** The file is public: no secrets, tokens or internal hostnames.
- **Validate before you push**: `docker run --rm -v "$PWD:/w:ro" -w /w --entrypoint renovate-config-validator renovate/renovate:<version> --strict --no-global default.json5`. The `validate` check runs the same command. To test a change against a repository, point that repository's `extends` entry at your branch (`github>pensarai/renovate-config:default.json5#<branch>`) in a scratch copy and run a lookup dry run (`RENOVATE_PLATFORM=local`, `RENOVATE_DRY_RUN=lookup`), never in a commit.
- **Pin every action to a commit SHA and every image to a digest** in `.github/workflows/`.
