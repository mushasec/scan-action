# Musha Security Scan — GitHub Action

Scan your pull requests with [Musha Security](https://mushasec.com) — a shift-left
gate that checks what a PR adds before it merges. Authenticates with **OIDC**.

## Usage

```yaml
name: Musha Security Scan
on: [pull_request]

permissions:
  id-token: write   # required to mint the OIDC token
  contents: read

jobs:
  musha-scan:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
        with:
          fetch-depth: 0   # lets Musha scan only what a PR changed
      - uses: mushasec/scan-action@v1
        with:
          project-id: <your-project-id>   # from the Musha Integration Guide
```

That's it. The job mints a short-lived OIDC token, exchanges it for a Musha token,
uploads your code, and scans it. Results appear in your Musha dashboard under
**Scans**, and the job **fails** if the scan is blocked by your SLA policy.

This Action is deliberately PR-only — it doesn't run on a bare push. Tracking your
whole repository's posture over time (new/resolved findings, a managed backlog) is
a separate, connected integration in your Musha account, not this Action.

## Pinning for supply-chain assurance

`@v1` is a moving tag: it always points at the latest `v1.x` release, so you get
fixes automatically. For the strongest supply-chain guarantee, pin to a specific
**commit SHA** instead. A full 40-character SHA cannot be re-pointed, so even if
the `v1` tag were ever moved, your workflow keeps running the exact code you
reviewed:

```yaml
      # Hardened: pin to an immutable commit SHA (see the releases page for the
      # SHA of each version). The trailing comment keeps it readable.
      - uses: mushasec/scan-action@<full-commit-sha>  # v1.2.0
        with:
          project-id: <your-project-id>
```

Trade-off: SHA-pinned workflows do **not** auto-update — bump the SHA (and the
version comment) when you want a newer release. This is the hardened option
recommended by [OpenSSF Scorecard](https://github.com/ossf/scorecard) for
third-party Actions, and tools like Dependabot can keep SHA pins up to date for
you.

## Diff-aware pull requests

On a pull request, Musha blocks only on findings **the PR introduced** —
pre-existing issues elsewhere in the repo are treated as Technical Debt and do
not fail your build. This needs **`fetch-depth: 0`** on `actions/checkout` so the
Action can compute the diff. Without it the scan still runs, but every finding is
treated as new (a one-line PR could then fail on the whole repo's existing debt).

## Inputs

| Input | Required | Default | Description |
|---|---|---|---|
| `project-id` | **yes** | — | Your Musha project ID (shown in the project's Integration Guide). |

Scan type and gating policy are **not** configured here — they live in your
project's settings on the Musha web app and are applied server-side.

## How it authenticates

1. GitHub issues a signed OIDC token proving the job runs in your repository.
2. The Action exchanges it at `POST /v1/ci/token` for a short-lived Musha token.
3. Musha only accepts it if **you registered this repository** for the project in
   the Integration Guide — a public copy of this Action can't scan anything that
   isn't already authorized in your account.

## Requirements

- `permissions: id-token: write` on the job (so GitHub can issue the OIDC token).
- The repository must be connected to a project in your Musha account.

---

© Musha Security. All rights reserved. This Action is provided to use within
GitHub Actions; it is not open-source and may not be redistributed.
