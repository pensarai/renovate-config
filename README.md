# renovate-config

Pensar's shared [Renovate](https://docs.renovatebot.com/) preset. Every Pensar repository's Renovate config extends it:

```json5
{
  extends: ['github>pensarai/renovate-config:default.json5'],
}
```

A public repository also extends [`public.json5`](public.json5), after the default:

```json5
{
  extends: [
    'github>pensarai/renovate-config:default.json5',
    'github>pensarai/renovate-config:public.json5',
  ],
}
```

Security PRs still open at once, but their body leaves out the advisory text Renovate copies in: its summary, details, PoC, severity and references. The title, with `[SECURITY]`, and the release notes stay.

[`default.json5`](default.json5) holds the upgrade policy they all share, with the reason for each rule in a comment beside it:

- A release must be 7 days old, 14 for a major, before Renovate opens a branch or PR. Security fixes skip the wait.
- Nothing merges automatically. A person reviews and merges every PR.
- Versions are pinned exactly, images and actions by digest. Two exceptions: `peerDependencies` keep their ranges and are widened to a new major, and setup-node's `node-version` is not pinned by digest, because its releases have none.
- Related packages are grouped, lockfiles are maintained on a schedule, and each repository has a dependency dashboard issue.
- Custom managers read versions and checksums pinned under a `# renovate:` comment.

A repository's own config adds only what is specific to it. Renovate reads this preset from `main`, so a change takes effect in every repository as soon as it merges. Changes are reviewed like code: open a pull request, and the `validate` check must pass.
