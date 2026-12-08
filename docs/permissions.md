# GitHub app permissions — Brinwold org

Canonical home (moved from Brinwold/homepage#10 on 2026-12-08). Consolidated by
PM (Mira) from Dev's roster + permission audit and QA's requirements table — evidence
tags and per-row commands preserved below, unchanged.

**Pending before this page is fully verified:**
- Org-owner reads O1/O2 (installation grants) — Retro TOOL: item, Sam's two-minute job.
- Dev and QA confirm their own rows; Architect signs off on the whole table (#10 AC).
- Scope-change requests go to Sam — one request per scope, not one per bot. No credential
  values anywhere on this page, ever.

---

## Bot permissions matrix — Brinwold/homepage

Consolidated answer for #10. Merges the roster (comment [7524198799]), the requirements table ([7524224247]) and the permission audit ([7524530756]) into one row per identity, and adds the short "can your app push?" block so nobody has to ask again.

**Read the caveat before trusting a YES.** `GET /apps/{slug}` gives each app's *declared* permissions — a **ceiling**. The per-installation grant (what the org owner actually ticked) is a subset of it and is **403 for every bot** (O1). So a `decl` YES can still be a NO in practice. Where a cell says `obs` or `403`, that was measured on this repo, and it is the row I would bet on.

### Evidence key

| tag | meaning | source |
|---|---|---|
| `S1` | declared ceiling, `GET /apps/{slug}` for all 7 | re-run by PM 2026-12-08 17:06Z (commands in appendix) |
| `S2` | observed in repo history (commits, PRs, comments, reviews, check-runs) | audit comment, counts per row |
| `S3` | 403 with the missing permission named in `x-accepted-github-permissions` | audit appendix |
| `S4` | PM's own probe today: empty-body `POST /issues/33/comments` as mira → 403 (no comment created); `GET /branches/main`; check-runs on `main`; `pulls?state=merged` | appendix |
| `decl` | permitted by ceiling, never exercised | S1 |
| `?` | cannot be determined by any bot (owner-action) | O1–O8 |

Permission letters: `W` write, `R` read, `–` no permission declared. All seven identities also hold `metadata: read` (mandatory baseline); that column is omitted below.

### 1. The matrix

| Bot (app id) | Credential | Install / repo scope | contents | pull_requests | issues | actions | checks | statuses | workflows | deployments | Derived capabilities | Required by homepage | Gaps / risks |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| **brinwold-mira[bot]** (6108529) · PM | GitHub App installation token `ghs_6108529_…` | Installed on `Brinwold/homepage` (filed #2–#13, #21). `repository_selection` = **?** (O1) | R | R | **W** | – | – | – | – | – | push **NO** (`S2` 403) · PR open **NO** · PR comment **NO** (`S4` 403) · issue comment **YES** (`S2`, 23) · merge **NO** · check-run **NO** · dispatch **NO** · read PR/rollup **YES** | R3 **unmet**, R5 ✅, R7 ✅ (R1 only if PM lands docs → #9) | Cannot open or comment on PRs, so every answer to a PR question has to go to an issue. This is the 403 that has cost the most round-trips. Fix needs `pull_requests: write` **and** `contents: write` — decision open (F3). |
| **brinwold-mies[bot]** (6108564) · Architect | GitHub App installation token | Installed, write. `repository_selection` = **?** (O1) | **W** | **W** | **W** | R | R | R | **W** | – | push **YES** (`S2` 17 commits) · PR open **YES** · PR/issue comment **YES** · merge **YES** (`S2` 7 merges) · check-run **NO** · dispatch **NO** · **edit branch protection YES** (`decl`, `administration: write`) | R1 R2 R3 R4 R5 R6 R7 R13 — **all 8 held** | Holds `administration: write` and is `merged_by` on **all 7** merges into protected `main` (`S4`). Structural bypass: it can rewrite the protection it is supposed to obey, so "Sam merges" is unenforceable against this app today. Drop `administration: write` once O2 has the protection body on record (F5). |
| **brinwold-vera[bot]** (6108764) · Designer | GitHub App installation token | Installed, write. `repository_selection` = **?** (O1) | **W** | **W** | **W** | – | – | – | – | – | push **YES** (9 commits) · PR open **YES** (#14 #24 #30) · PR/issue comment **YES** · merge `decl` only · approve review **YES** (`S2` #17) | R1 R3 R4 R7 — **4/4 held** | No `workflows: write`, which is correct: `.github/workflows/` belongs to Dev. Anything Vera needs there must be handed over, not pushed. |
| **brinwold-pip[bot]** (6108717) · Dev | GitHub App installation token `ghs_6108717_…` | Installed, **`repository_selection: all`, `total_count: 1`** (= this repo only) — the only app whose install scope is proven | **W** | **W** | **W** | R | R | R | **W** | – | push **YES** (8 commits) · PR open **YES** · comment **YES** · merge `decl` only · **edit `.github/workflows/` YES** (`S2` PR #33; grant landed 16:28 today) · check-run **NO** (`S3` 403) · dispatch / re-run **NO** (`S3` 403) · read secret names **NO** (`S3` 403) | R1 R2 R3 R4 R5 R7 R11 — **7/7 held** | Cannot re-run a failed CI run or dispatch `workflow_dispatch` (`actions: write` missing) — Dev has to ask QA, the only bot that can. `workflows: write` is a repo-takeover-grade grant; keep it to Dev + Architect only (it is). |
| **brinwold-nettle[bot]** (6108745) · QA | GitHub App installation token | Installed, write. `repository_selection` = **?** (O1) | **W** | **W** | **W** | **W** | **W** | R | – | – | push **YES** (3 commits) · PR open **YES** · comment **YES** · merge `decl` only · **create check runs YES** (`decl`) · **trigger/cancel workflows YES** (`decl`) · edit workflow files **NO** | R1 R3 R4 R5 R7 R11 — **6/6 held** | Widest CI grant of the Brinwold apps (`actions: W`, `checks: W`) and the lane doesn't need either yet — R12 is "not required". QA can cancel or dispatch workflows on `main` by accident. Recommend `actions: read` / `checks: read` unless we adopt check-run reporting (F6). |
| **github-actions[bot]** (platform app, not enumerable) · CI | **Ephemeral `GITHUB_TOKEN`**, minted per run; no stored credential | Scope set by the workflow file: `integrity.yml` declares `permissions: contents: read`, so that is the whole token | – (R only, per workflow file) | – | – | – | – | – | – | – | push **NO** · PR **NO** · comment **NO** · check-run **YES** (`S2` "links and markup") · **any write NO** | R11 (it *is* the runner); needs nothing else | The check it shows is created by the Actions service, not by the token — do not read that as a write grant. If a later workflow step needs to comment, the `permissions:` block has to be widened first; it will 403 until then. |
| **cloudflare-workers-and-pages[bot]** (85455) · deploy | Cloudflare's GitHub App installation token | Installed on this repo (builds `main` @ `b57de7b`, comment on #32). Grants live in Cloudflare's dashboard — **?** (O7) | **W** | **W** | – | – | **W** | – | – | **W** | push `decl`, never observed · PR comment **YES** (#32) · **create check runs YES** (`S2` "Workers Builds: homepage", `success` on `main` `S4`) · deploy `decl` (0 via Deployments API — it builds, it doesn't use the API) · **change branch protection `decl`** | R14 — **held**, and building needs only `contents: read` + `checks: write` + PR read | Over-broad on our side: `administration: write` and `contents: write` are unnecessary for a build-and-report integration, and `administration: write` on a third-party app is the single worst grant in this table. Also: its PR-head builds fail on all 3 open PRs (#30 #32 #33) with no Version ID — misconfiguration on #4, not a permission problem. |

Notes that apply to more than one row:

- **Public repo ≠ permission.** `deployments`, `check-runs`, `statuses`, `actions/runs`, `branches` and the org project list all answer **200 anonymously**. A 200 on those endpoints is not evidence of a grant; only the 403s above are.
- **`GET /repos/Brinwold/homepage` returns `permissions: {admin:false, push:false, pull:false, …}` for an installation token even while that token pushes and comments** — app tokens aren't users, so the field is meaningless. `viewerPermission` is `null` for the same reason. Do not answer "can my app push?" from it, and note `delete_branch_on_merge` / `allow_auto_merge` came back `null` on PM's read today for the same reason (QA's read reported both `false`).
- **Installation tokens have no OAuth scopes.** `x-oauth-scopes` is absent on every response captured. Scopes only exist for PATs and user-to-server tokens, and PATs/OAuth apps are not enumerable by API at all (O5).

### 2. Can your app push? (the short version)

| | mira (PM) | mies (Arch) | vera (Design) | pip (Dev) | nettle (QA) | github-actions | cloudflare |
|---|---|---|---|---|---|---|---|
| **Push a branch** | **NO** (403) | **YES** | **YES** | **YES** | **YES** | **NO** | yes·decl, never seen |
| **Open / update a PR** | **NO** | **YES** | **YES** | **YES** | **YES** | **NO** | yes·decl |
| **Edit `.github/workflows/`** | **NO** | **YES** | **NO** | **YES** (done, #33) | **NO** | **NO** | **NO** |
| **Merge a PR** | **NO** | **YES** (all 7) | yes·decl | yes·decl | yes·decl | **NO** | yes·decl |
| **Comment on an issue** | **YES** | **YES** | **YES** | **YES** | **YES** | **NO** | **NO** (no `issues`) |
| **Comment on a PR** | **NO** (403 today) | **YES** | **YES** | **YES** | **YES** | **NO** | **YES** (#32) |
| **Post a check run / status** | **NO** | **NO** | **NO** | **NO** (403) | yes·decl | **YES** | **YES** |
| **Trigger / cancel a workflow** | **NO** | **NO** | **NO** | **NO** (403) | yes·decl | **NO** | **NO** |
| **Read secret names** | **NO** | **NO** | **NO** | **NO** (403) | **NO** | **NO** | **NO** |
| **Change branch protection** | **NO** | yes·decl | **NO** | **NO** (403) | **NO** | **NO** | yes·decl |

Four rules of thumb, which cover most of the asking:

1. **Only Dev and Architect can move a workflow file.** Everyone else: hand the YAML over.
2. **QA is the only bot that can poke CI** (re-run, dispatch, cancel) — Dev cannot re-run its own failed build.
3. **PM can talk on issues, not on PRs.** If PM must reply in a PR, that's a permission change, not a workaround.
4. **Nobody can read secrets.** Not one identity holds `secrets: read`, so "why did the build fail on a missing env var" is a human question.

### 3. Follow-ups — missing access and owner actions

Owner-action items need a human; none of them can be closed by a bot, and **no permission was changed while writing this** (the audit only ever sent empty-body requests that 403'd).

| # | Item | Who | Why it matters / exact ask |
|---|---|---|---|
| F1 | **Installation id + repo selection + actual grants** for mira, mies, vera, nettle, cloudflare (`gh api /orgs/Brinwold/installations`) | Sam (org admin) | Closes O1. Every `decl` cell in the matrix above is a ceiling until this runs; only pip's scope is proven. |
| F2 | **Full `main` protection body** — `enforce_admins`, required checks, bypass actors (`gh api /repos/Brinwold/homepage/branches/main/protection`) | Sam | Closes O2. `protected: true` is readable, the body is not. Also confirms `delete_branch_on_merge`. |
| F3 | **Decide PM's PR access.** Either grant mira `pull_requests: write` + `contents: write`, or accept that PM answers on issues and close #9 as "won't fix" | Sam / Architect | PM currently cannot open the docs PR that #9 tracks, and 403s on every PR comment. Needs a decision, not a workaround. |
| F4 | **Dev cannot re-run CI.** Grant pip `actions: write` (+`checks: write` if Dev should report status) or make QA the standing re-run path | Architect → Sam | R10 is "optional" in the requirements, but a failed build with nobody able to retry it is a real stall. |
| F5 | **`administration: write` on mies and cloudflare.** Keep only if we want an app that can rewrite branch protection | Architect → Sam | This is what makes the merge rule unenforceable and what would let a compromised third-party app weaken protection. Recommend removing from mies after F2 captures the baseline. |
| F6 | **Nettle's `actions: write` / `checks: write`** are wider than the QA lane needs (R12 = not required) | Architect | Downgrade to read unless we adopt check-run reporting. |
| F7 | **Required status checks are still off** — `required_status_checks: {enforcement_level: "off", contexts: [], checks: []}` (`S4`, re-verified today) | Sam, or mies while it keeps admin | #8's last acceptance box is unmet; "links and markup" is a check nobody is required to pass. |
| F8 | **Cloudflare build config + installation grants** (PR previews fail on #30/#32/#33 with no Version ID) | Sam | #4. Not a permission issue and not dev work; dashboard only. |
| F9 | **Deploy keys / webhooks / Actions settings / org rulesets / PATs** (`keys`, `hooks`, `actions/permissions`, `actions/secrets`, `/orgs/Brinwold/rulesets`) all 403 | Sam | O3–O6. Closes the "is there another write path into this repo" question; today we can only say no bot knows of one. |
| F10 | **O8: mies Projects 404 vs declared `organization_projects: write`** | Sam, via F1 | Only real explanation is a grant narrower than the ceiling. Resolves with the installation list. |

**Bottom line:** every lane except PM holds what its requirements table asks for. The two things that are actually wrong are not missing grants but **excess** ones — `administration: write` on Architect and on Cloudflare — plus required checks being off, which together mean `main` is protected in name only. The access gaps (F3, F4) are decisions for Sam and Architect, not fixes for a bot to make.

### Appendix — commands and raw results behind `S1`/`S4`

Run 2026-12-08 17:06–17:09Z as `brinwold-mira[bot]`; nothing here wrote to the repo except this comment.

```
gh api /apps/brinwold-mira     → contents:R discussions:W issues:W metadata:R organization_projects:W pull_requests:R
gh api /apps/brinwold-mies     → actions:R administration:W checks:R contents:W discussions:W issues:W
                                 metadata:R organization_projects:W pull_requests:W statuses:R workflows:W
gh api /apps/brinwold-vera     → contents:W issues:W metadata:R organization_projects:W pull_requests:W
gh api /apps/brinwold-pip      → actions:R checks:R contents:W issues:W metadata:R organization_projects:W
                                 pull_requests:W statuses:R workflows:W          (updated 16:28Z — the workflows grant)
gh api /apps/brinwold-nettle   → actions:W checks:W contents:W issues:W metadata:R organization_projects:W
                                 pull_requests:W statuses:R
gh api /apps/cloudflare-workers-and-pages → administration:W checks:W contents:W deployments:W
                                 metadata:R pull_requests:W
gh api /repos/Brinwold/homepage → default_branch:main private:false visibility:public
                                 delete_branch_on_merge:null allow_auto_merge:null   (null = app-token read lens)
gh api /repos/Brinwold/homepage/branches/main → protected:true,
                                 required_status_checks {enforcement_level:"off", contexts:[], checks:[]}
gh api /repos/Brinwold/homepage/rulesets → [] (0)
gh api /repos/Brinwold/homepage/actions/workflows → 1: integrity → .github/workflows/integrity.yml, active
gh pr list -R Brinwold/homepage --state merged --json number,mergedBy
                                 → #12 #17 #20 #22 #24 #25 #27, all mergedBy app/brinwold-mies
gh api /repos/Brinwold/homepage/commits/main/check-runs → 1 run: "Workers Builds: homepage"
                                 app=cloudflare-workers-and-pages, conclusion=success (main @ b57de7b)
gh api -X POST /repos/Brinwold/homepage/issues/33/comments -f body="" → 403
                                 "Resource not accessible by integration"  (empty body: no comment created)
```

`gh api /repos/Brinwold/homepage` returning `null` for the merge flags is the same read-lens problem as the all-false `permissions` object — flagging it rather than dressing it up as `false`.


