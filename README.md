# renovate-config-presets

Shareable [Renovate](https://docs.renovatebot.com/) config presets for my projects.

## Available presets

| Preset | Extends | Purpose |
|--------|---------|---------|
| `default` | `config:best-practices` | Base: best-practices defaults + non-major dependency grouping |
| `rust` | `default` | Rust/Cargo-specific rules: skip `=`-pinned deps, cargo-binstall automerge |
| `github-actions` | `default` | GitHub Actions automerge |

## How to use

In a repository's `renovate.json`:

```json
{
  "extends": ["local>regexident/renovate-config-presets:rust"]
}
```

```json
{
  "extends": ["local>regexident/renovate-config-presets:github-actions"]
}
```

## Design notes

### `automerge` + `minimumReleaseAge` + `updateNotScheduled`

Presets that enable automerge (currently `cargo-binstall` and GitHub Actions) use three settings together:

- **`minimumReleaseAge: "14 days"`** — release must be 14+ days old to pass the supply-chain safety check
- **`automerge: true`** with **`automergeType: "branch"`** — silent, PR-free merges when CI passes
- **`updateNotScheduled: false`** — prevents Renovate from bumping the branch to a newer release outside the schedule window (which would reset the `minimumReleaseAge` clock and block automerge indefinitely)
- **`internalChecksFilter: "strict"`** — branches are not created until the stability-days check passes
