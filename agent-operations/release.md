# Release: per-PR changesets, one Version Packages PR

Releases run through [Changesets](https://github.com/changesets/changesets). Version intent travels inside each PR as a changeset file; one **Version Packages PR** accumulates them and is the only publish lever. Merging it publishes, tags `vX.Y.Z`, and cuts a GitHub Release.

## The rules

- **Every PR that changes published behavior adds a changeset** (`pnpm changeset`): pick the bump kind — `patch` for fixes (the usual default), `minor` for new features, `major` for breaking — and write a note worth reading in a changelog. Docs-only, test-only, CI-only, and chore PRs need no changeset.
- **Every PR that resolves an issue writes `Closes #N` in its body**, so the release notes link the tracker.
- **Version fields are never edited by hand** — not `package.json`, not lockfiles, not any other manifest. The Version Packages PR writes them.
- **Tags are never pushed by hand** — a release script creates `vX.Y.Z` after a successful publish.
- **Publishing is never triggered by hand.** No manual `npm publish`, no `workflow_dispatch` button — merging the Version Packages PR is the whole ceremony.

## How a release happens

1. PRs land on `main`, each carrying zero or more `.changeset/*.md` files.
2. On any push to `main` with pending changesets, `changesets/action` opens or updates the Version Packages PR: bump kinds summed, manifests + `CHANGELOG.md` written.
3. Merging that PR is the release: the workflow publishes (npm via trusted publishing: OIDC, `--provenance`; JSR alongside when applicable), tags, and creates the GitHub Release. A version already on a registry is skipped, so re-runs and docs-only merges stay green.

## Config

```jsonc
// .changeset/config.json
{
  "changelog": ["@changesets/changelog-github", { "repo": "<owner>/<repo>" }],
  "commit": false,
  "access": "public",
  "baseBranch": "main",
  "updateInternalDependencies": "patch"
}
```

## One-time setup

- npm **trusted publishing**: package → Settings → Trusted publishing → GitHub Actions (`<owner>/<repo>/<workflow>`), with **Allow npm publish** ticked (new configs default to stage-only, which forces a human 2FA approval on every release).
- Repo Settings → Actions → General → **"Allow GitHub Actions to create and approve pull requests"** is on — without it the changesets action cannot open the Version Packages PR.
- If publishing fails for missing setup, the failure should be **instructive**: exact setup steps in the workflow summary and as a comment on the merged PR. Fix and re-run.

## What an agent checks on its own PRs

Before asking for review, check: which published files change, whether a changeset is present with the right bump kind and a readable note, and whether the body closes an issue. Add the changeset if it's missing.
