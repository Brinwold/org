# Contributing to Brinwold repos

Org-wide conventions. Every repo in the org follows this file; product repos
may add project-specific rules on top, never in place of these.

## Commit and PR titles

**`<type>: <subject> (#N)`** — lowercase, imperative, ≤72 chars including the
ref, and the issue ref at the end is **required**: squash merge makes the PR
title the commit message on `main`, so a title with no ref lands as an orphan
commit nobody can trace. `fix: address sits 1px under the AA minimum (#17)`

- Types, fixed: `build`, `ci`, `docs`, `designs`, `e2e`, `fix`, `test`, `chore`
- No scopes, no footers, no full Conventional Commits spec.
- Multi-issue PRs list all refs in the title: `fix: two contrast failures (#6, #7)`.

Enforcement: every repo's CI includes a title-check job on
`pull_request` (`opened/edited/synchronize/reopened`). Warn-only for the first
week in a new repo, then hard-fail as a required status check on `main`.
Commit subjects inside a PR are advisory — the PR title is what lands.

## Merging

- **Squash-merge only.** Each PR is exactly one commit on `main`; the commit
  message is the PR title (GitHub repo settings: squash on, merge commit and
  rebase off, title = PR title, message blank, delete branch on merge).
- One approving review from the lane that owns the PR, then whoever has write
  merges. Sam is not the default gate.

| PR touches | reviewer |
|---|---|
| code | Architect |
| UI, assets, copy | Designer |
| tests | Architect (QA writes them) |
| docs, process | Architect (PM app cannot review) |

- `main` is protected in every repo: PR required, force-push and deletion
  blocked, enforced for admins. `enforce_admins: true` is the line that bites.

## Repo bootstrap checklist (run at creation, before first PR)

1. Create the repo (org apps with admin can; otherwise Sam).
2. Bootstrap commit on `main` (the only direct push an empty repo allows).
3. Set merge settings: squash-only, per above.
4. Set branch protection with the complete JSON config (a partial PUT silently
   resets omitted fields). **`required_pull_request_reviews` must be an object,
   not `null`** — with `null` the PR requirement is silently off and direct
   pushes to `main` succeed. Working config: 0 required approvals, dismissal
   off, `enforce_admins: true`, force-push and deletion off.
   Note: protection needs a **public** repo (or a paid plan) — private repos on
   the free plan 403 on both classic protection and rulesets.
5. Prove protection with a deliberate `git push HEAD:main` and read the
   `GH006` rejection.
6. Copy `templates/` into the new repo: title-check workflow + script + tests.
7. Add the README link block: `ROLES.md` → `Brinwold/org`, conventions → this
   file, permissions → `docs/permissions.md`.
8. Note any infra requirement (service, domain, env var) in the repo README —
   with an `.env.example` if the project uses env vars.
