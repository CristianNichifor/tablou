# Contributing

A static landing page for the budget dashboard and its BFF. Edit `public/index.html`; the page has no application build. Cloudflare serves `public/` using `wrangler.toml`. Keep descriptions and destinations aligned with the owning repositories.

Install Node 22, Python 3.12 and the locked test dependencies with `npm ci`; install Chromium with `npx --no-install playwright install chromium`. Before a PR, run `npm run check` and `npm test`. Include desktop/mobile screenshots for visual changes and explain new project inclusion or changed URLs. No account or production deployment is needed for local verification.

## Contribution workflow

- Work from the remote default branch in a separate checkout. With the maintainer's `wt` tool, run `git fetch origin` then `wt new chore/<task> origin/dev`; it creates `<repo>/.worktrees/chore/<task>`. Contributors without `wt` can use a separate clone and feature branch. Never modify another task's working tree.
- Use Conventional Commits: imperative lower-case subject, at most 72 characters, no trailing full stop, one change per commit. Explain why in the body only when needed; link issues with `Refs: #N` or `Closes: #N`.
- Open a PR against `dev` with the problem, resulting behavior, verification command/results and any limitations. Agents may squash-merge a PR into `dev` once verification passes and every required check is green; they never merge into `main`, promote `dev` to `main`, push directly to protected branches, bypass rules, deploy, or publish releases — promotion and public visibility stay with the owner.
- A required check or administrator-only branch rule is not an agent permission boundary: administrator credentials can bypass rules. Keep publication credentials out of ordinary development.
- Tasks need an observable acceptance criterion, affected area, constraints and a verification command. Use synthetic fixtures; do not include credentials or personal data in issues, logs or tests.

## Validation candidates

On dev pushes and manual runs on dev, `release-candidate.yml` checks the
event commit with read-only repository permissions. After the checks,
`scripts/package-candidate.sh` archives the tested `public/index.html` at
the archive root. Adding assets requires reviewing the payload list.

The Actions artifact `candidate-<sha>-<run_id>-<run_attempt>` contains
`candidate.tar.gz` and a separate `candidate.json` with its SHA-256 digest.
Verify the exact repository, dev ref, commit, run, attempt and successful
checks independently before relying on the digest. The validation label
records the intended gate. It grants no release or deployment authority.

After running the checks above, reproduce packaging in a clean Linux checkout
with GNU tar, gzip, jq and sha256sum. The run numbers here are synthetic.

```sh
RUNNER_TEMP="$(mktemp -d)" GITHUB_REPOSITORY=CristianNichifor/tablou \
GITHUB_REF=refs/heads/dev GITHUB_SHA="$(git rev-parse HEAD)" \
GITHUB_RUN_ID=1 GITHUB_RUN_ATTEMPT=1 bash scripts/package-candidate.sh
```
