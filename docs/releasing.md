# Releasing pi-companion

Maintainers own merges, versions, tags, and releases. Contributors never
publish packages or edit npm credentials.

## Flow

1. Land the change on `dev` (task branch from `origin/dev`, checks green).
2. Bump `version` in `package.json` and rename/add the
   `## [<version>] - YYYY-MM-DD` section in `CHANGELOG.md` on `dev`.
3. Merge `dev` into `main` (fast-forward or explicit `--no-ff`; never squash).
4. Create an annotated tag `vX.Y.Z` on `main`, equal to `package.json`.
5. Push the tag. `.github/workflows/publish.yml` verifies tag==version, runs
   `npm run typecheck` and `npm test` at the tag commit, creates/updates the
   GitHub Release from `CHANGELOG.md`, and publishes to npm with provenance.
   Already-published versions are skipped.

Publishing runs only from the tag-triggered workflow. Never run a local
`npm publish` for a normal release.

## npm trusted publishing (one-time setup)

`pi-companion` already exists on npm (0.5.2 was published manually, without
provenance). Before the first tag-triggered publish, a maintainer with an
npmjs.com session (2FA) registers the GitHub Actions trusted publisher:

```sh
npm trust github pi-companion --file publish.yml --repo darkrei08/pi-companion
```

This requires npm >= 11.15 and the `npm-publish` GitHub environment used by
the workflow. No `NPM_TOKEN` secret is used anywhere: publishing is OIDC
trusted publishing with provenance. Do not create a bypass-2FA granular
access token as a workaround.
