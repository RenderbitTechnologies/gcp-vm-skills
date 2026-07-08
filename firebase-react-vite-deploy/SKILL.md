---
name: firebase-react-vite-deploy
description: >
  Deploy a Vite + React (or any Vite-based) frontend to Firebase Hosting, with GitHub Actions
  auto-deploy on every push to main plus ephemeral preview deploys for every pull request
  (including Dependabot PRs), and an optional custom domain. Use this skill whenever the user
  wants to deploy a Vite/React frontend to Firebase Hosting, set up "firebase deploy" via GitHub
  Actions, add PR preview channels for a frontend, wire up a custom domain on Firebase Hosting, or
  asks to "put my frontend on Firebase" / "deploy this Vite app" / "set up firebase hosting".
  Also use when the app lives in a monorepo subdirectory (e.g. `frontend/` next to a `backend/`),
  when env vars are consumed via `import.meta.env` / `VITE_*` (these are inlined at **build
  time**, not read at runtime — a common source of "why is it hitting localhost in production"
  bugs), or when troubleshooting an existing Firebase Hosting + GitHub Actions setup (preview
  deploys failing for Dependabot PRs, SPA routes 404ing on refresh, secrets not reaching the
  build). For deploying the backend/API half of the same monorepo to a VM instead, see
  `gcp-node-postgres-vm-deploy` / `gcp-node-mongodb-vm-deploy`.
---

# Firebase + Vite/React Frontend Deploy

Provisions a Firebase Hosting project, scaffolds the SPA-aware hosting config, and wires up
GitHub Actions for a live deploy on every push to `main` plus an ephemeral preview channel for
every pull request — including Dependabot's.

Every step below reflects a **real production deploy** and the actual issues hit along the way
(an automated PR reviewer's feedback among them) — not just the happy path. Read the "Hard-won
lesson" callouts closely.

**Stack (opinionated defaults, all overridable):**
- Hosting: Firebase Hosting (static `dist/` upload, global CDN, free TLS)
- Build: `vite build` run in CI, not committed — `VITE_*` env vars supplied as GitHub secrets
- CD: `FirebaseExtended/action-hosting-deploy`, pinned to a commit SHA (not a floating tag)
- Live deploy on push to `main` (path-filtered for monorepos), preview channel per PR
- Secrets duplicated into **both** the repo Actions store and the Dependabot store

---

## Phase 0 — Gather information (don't skip the code audit)

Ask for anything not obvious from context:

| Variable | Example | Notes |
|---|---|---|
| `PROJECT_ID` | `myapp-hosting` | Desired Firebase project ID — **globally unique across all of Firebase**; if taken, `firebase projects:create` auto-suggests a suffixed ID. Confirm the *actual* assigned ID before writing any files, don't assume the requested one stuck. |
| `FRONTEND_DIR` | `frontend` | Only for monorepos — where the Vite app lives; omit if it's at the repo root |
| `BUILD_OUTPUT` | `dist` | Vite's default; check `vite.config.js` for a `build.outDir` override |
| `GITHUB_REPO` | `org/repo` | `owner/name` slug, from `git remote -v` |
| `CUSTOM_DOMAIN` | `app.example.com` | Optional |
| `BACKEND_URL` | `https://api.example.com` | If a sibling backend already exists |

**Read `package.json` and `vite.config.js` first.** Confirm the exact build command (usually
`vite build`, but check for custom scripts), the output directory (`build.outDir`, default
`dist`), and whether `base` is set to anything other than `/` (matters for asset paths on a
non-root hosting path).

**Grep for `import.meta.env` across `src/`.** Every `VITE_*` variable referenced this way must
become a GitHub secret, because Vite **inlines these at build time** — they are baked into the
static JS bundle, not read from the environment when the page loads. This is the single most
important fact in this whole skill: if a `VITE_*` var is missing or empty when `vite build` runs
in CI, the app doesn't fail to build — it silently falls back to whatever default the code has
(often `http://localhost:3000`), and the deploy "succeeds" while quietly pointing at nothing.
Check `.env` / `.env.example` for the full list, but trust the grep over the example file — cross
check every hit.

**Check the router.** `grep -rn "BrowserRouter\|createBrowserRouter"` — if the app uses
`react-router`'s history-API router (as opposed to `HashRouter`), Firebase Hosting needs a
catch-all rewrite to `index.html` or a hard refresh on any non-root route 404s. This is true for
nearly every modern React SPA; treat "no rewrite" as the exception, not the default.

**Check for a monorepo layout and Node version parity.** If the frontend lives in a subdirectory
next to a backend that's *already* deployed (e.g. via `gcp-node-postgres-vm-deploy`), check what Node
version that backend pins (its `.nvmrc` or VM bootstrap script) and match it here — an
unnecessary Node version mismatch between the two halves of one app is a common source of "works
on the backend CI, fails on the frontend CI" confusion for no real reason.

**Check whether Firebase is already configured** — `firebase.json`, `.firebaserc`, or a
`firebase-tools` dependency anywhere. Don't overwrite an existing hosting config without reading
it first.

Also confirm: does the repo already have a backend deploy workflow under `.github/workflows/`
and a `.github/dependabot.yml`? If dependabot is configured for this repo (even just for the
backend), the PR-preview workflow below needs the Dependabot secret store (Phase 4) — set this
expectation now.

---

## Phase 1 — Scaffold deploy files

**Read `references/templates.md`** for the full content of each file. Every template uses
`{{PLACEHOLDER}}` syntax — replace all placeholders with real values discovered in Phase 0.

| File | Purpose |
|---|---|
| `firebase.json` | Hosting config: public dir, SPA catch-all rewrite, asset cache headers |
| `.firebaserc` | Default project mapping |
| `.github/workflows/firebase-hosting-merge.yml` | Live deploy on push to `main` |
| `.github/workflows/firebase-hosting-pull-request.yml` | Per-PR preview deploy |
| `{{FRONTEND_DIR}}/.nvmrc` | Pin the Node version (match the sibling backend's if one exists) |

**Hard-won lesson — path-filter both workflows in a monorepo.** Without a `paths:` filter, every
backend-only commit triggers a pointless frontend rebuild-and-redeploy (and vice versa). Scope
both workflows' triggers to `{{FRONTEND_DIR}}/**`, `firebase.json`, `.firebaserc`, and the
workflow file itself.

**Hard-won lesson — verify the build locally before committing anything.** Run the actual build
command with the real production env vars set, then grep the output bundle for both the expected
production URL and the *absence* of any hardcoded fallback (e.g. `localhost:3000`):
```bash
cd {{FRONTEND_DIR}}
VITE_API_BASE_URL="{{BACKEND_URL}}/api" VITE_IMAGE_BASE_URL="{{BACKEND_URL}}" npm run build
grep -rl "{{BACKEND_URL}}" dist/assets/*.js   # should find it
grep -rl "localhost" dist/assets/*.js         # should find nothing
```
This one check would have caught, before any deploy, the exact class of bug the "Hard-won lesson"
above warns about — an empty secret silently building a localhost-pointed bundle.

After writing all files:
```bash
git checkout -b <branch-name>
git add firebase.json .firebaserc .github/workflows/firebase-hosting-*.yml {{FRONTEND_DIR}}/.nvmrc
git commit -m "ci({{FRONTEND_DIR}}): add firebase hosting deploy and pr preview workflows"
```
Don't push yet — the PR-preview workflow will fail until the secrets in Phase 4 exist. Provision
the Firebase project and secrets first (Phases 2–4), *then* push and open the PR (Phase 5).

---

## Phase 2 — Create the Firebase project

```bash
npm install -g firebase-tools   # if not already installed
firebase login                  # interactive browser OAuth — the user must run this themselves
firebase projects:create {{PROJECT_ID}} --display-name "{{DISPLAY_NAME}}"
```
Then enable Hosting via the console (Build → Hosting → Get started) or `firebase init hosting`
locally. **Note the project ID Firebase actually assigned** — if `{{PROJECT_ID}}` was taken, it
comes back suffixed (e.g. `myapp-hosting-a1b2c`). Use the real ID everywhere downstream:
`.firebaserc`, both workflows' `projectId:` field, and every `gcloud` command below.

---

## Phase 3 — Create a least-privilege deploy service account

**Hard-won lesson — pass `--project` explicitly, don't rely on `gcloud`'s active default.** If
the user already has `gcloud` configured for a different project (e.g. the one hosting a sibling
backend VM), `gcloud config get-value project` will silently point there instead of at the new
Firebase project. Don't run `gcloud config set project` either — that mutates global state the
user didn't ask to change and could disrupt other work in progress. Pass `--project={{PROJECT_ID}}`
on every command instead:

```bash
gcloud iam service-accounts create {{SA_NAME}} \
  --project={{PROJECT_ID}} \
  --display-name="GitHub Actions Firebase Hosting Deployer"
```

**Hard-won lesson — GCP service account IDs are capped at 30 characters.** A descriptive name
like `github-actions-<full-app-name>-deployer` easily blows past this and fails outright. Prefer
something short and collision-resistant instead, e.g. `github-actions-<short-app-name>` — count
the characters before proposing a name, don't discover the limit from an error.

```bash
gcloud projects add-iam-policy-binding {{PROJECT_ID}} \
  --member="serviceAccount:{{SA_NAME}}@{{PROJECT_ID}}.iam.gserviceaccount.com" \
  --role="roles/firebasehosting.admin" --condition=None

gcloud projects add-iam-policy-binding {{PROJECT_ID}} \
  --member="serviceAccount:{{SA_NAME}}@{{PROJECT_ID}}.iam.gserviceaccount.com" \
  --role="roles/firebase.viewer" --condition=None
```
These two roles are sufficient for CI deploys — resist the temptation to grant `roles/owner` or
`roles/editor` just to "make it work."

```bash
gcloud iam service-accounts keys create <scratch-dir>/firebase-sa.json \
  --iam-account={{SA_NAME}}@{{PROJECT_ID}}.iam.gserviceaccount.com \
  --project={{PROJECT_ID}}
```
Write the key to a scratch/temp directory, **never into the repo**. It gets consumed once in
Phase 4 and then deleted — it should never be committed, echoed to a log, or left on disk after.

---

## Phase 4 — Set GitHub secrets in *both* stores

```bash
REPO={{GITHUB_REPO}}
SA_KEY=<scratch-dir>/firebase-sa.json

gh secret set VITE_API_BASE_URL   --repo "$REPO" --body "{{BACKEND_URL}}/api"
gh secret set VITE_IMAGE_BASE_URL --repo "$REPO" --body "{{BACKEND_URL}}"
gh secret set FIREBASE_SERVICE_ACCOUNT --repo "$REPO" < "$SA_KEY"

gh secret set VITE_API_BASE_URL   --app dependabot --repo "$REPO" --body "{{BACKEND_URL}}/api"
gh secret set VITE_IMAGE_BASE_URL --app dependabot --repo "$REPO" --body "{{BACKEND_URL}}"
gh secret set FIREBASE_SERVICE_ACCOUNT --app dependabot --repo "$REPO" < "$SA_KEY"

rm -f "$SA_KEY"
gh secret list --repo "$REPO"
gh secret list --app dependabot --repo "$REPO"
```

**Hard-won lesson — this repo's `dependabot.yml` is exactly why the second store exists.**
GitHub withholds repository ("Actions") secrets from workflow runs triggered by Dependabot, for
the obvious reason that a Dependabot PR bumps a dependency and could theoretically be malicious.
The **Dependabot secret store** (`gh secret set --app dependabot`) is the sanctioned way around
this: GitHub automatically resolves `secrets.*` against it instead, when the triggering actor is
`dependabot[bot]`. Skip this and the PR-preview workflow (Phase 1's second file) will fail — or
worse, silently build with empty secrets — on every Dependabot PR that touches the frontend.

**Hard-won lesson — don't loop over `--app dependabot` with the flag inside a shell variable.**
A pattern like `for f in "" "--app dependabot"; do gh secret set NAME $f ...; done` can fail with
`unknown flag: --app dependabot` — the shell fuses the flag and its value into one token in a way
`gh`'s parser rejects, even though it looks like ordinary word-splitting. Write the six `gh secret
set` calls out explicitly (as above) rather than looping when the flag *value* matters, not just
the flag's presence.

**Note on the PR-preview workflow's fork guard.** If the workflow has a condition like
`if: github.event.pull_request.head.repo.full_name == github.repository` to skip external fork
PRs (which can't see secrets anyway and would just fail), verify this does **not** also skip
Dependabot — it won't, because Dependabot PRs are same-repo branches
(`dependabot/npm_and_yarn/...`), not forks. If an automated reviewer flags the fork guard as
blocking Dependabot, that's usually a false positive worth pushing back on rather than "fixing" —
see Troubleshooting.

---

## Phase 5 — Push, open the PR, verify the preview

```bash
git push -u origin <branch-name>
gh pr create --repo {{GITHUB_REPO}} --title "..." --body "..."
```

Once the preview-deploy workflow completes, a bot comment on the PR contains the preview URL. Do
not treat this comment as a review finding needing a fix — it's the Firebase Action's own
automated status comment. Verify the deploy actually works before reporting success:

```bash
# root and a deep client-side route should both 200 with identical content —
# that confirms the SPA catch-all rewrite is serving index.html for every path
curl -sI "$PREVIEW_URL/"              | head -3
curl -sI "$PREVIEW_URL/some/deep/route" | head -3
```
(If `curl`/`wget` are unavailable or intercepted in the current tool environment, use an
equivalent HTTP fetch — the check itself, not the specific tool, is what matters.)

---

## Phase 6 — Merge and verify the live deploy

Once the PR is approved and its checks are green, merging to `main` triggers the live-deploy
workflow (`channelId: live`). Confirm the run goes green, then repeat the root + deep-route check
against the production `*.web.app` URL (and the custom domain, once Phase 7 is done).

---

## Phase 7 — Custom domain and CORS (manual, external)

1. Firebase Console → Hosting → **Add custom domain** → enter `{{CUSTOM_DOMAIN}}`.
2. Firebase shows a **TXT** record (ownership verification) and, after verification, **A**
   records pointing at Firebase's IPs. Hand these to whoever administers the domain's DNS zone.
3. SSL is auto-provisioned once DNS verifies — no manual certificate step. Status moves
   Pending → Connected; this can take from minutes to longer depending on DNS propagation.
4. **Update the backend's CORS allow-list** (e.g. a `CLIENT_URL` secret on the backend's own
   deploy) to include the new frontend origin. A frontend that deploys cleanly but can't
   actually call its API because of CORS looks like success until someone opens the app — flag
   this explicitly rather than assuming someone will remember it.

---

## Troubleshooting

**Deploy succeeds but the live site calls `localhost`** → A `VITE_*` secret was empty or unset
when `vite build` ran in CI, and the code's fallback silently took over. Add (or verify) a
fail-fast step before the build:
```yaml
- name: Verify required build secrets are set
  env:
    VITE_API_BASE_URL: ${{ secrets.VITE_API_BASE_URL }}
    VITE_IMAGE_BASE_URL: ${{ secrets.VITE_IMAGE_BASE_URL }}
  run: |
    if [ -z "$VITE_API_BASE_URL" ] || [ -z "$VITE_IMAGE_BASE_URL" ]; then
      echo "::error::required VITE_* secrets are unset"; exit 1
    fi
```

**PR preview workflow doesn't run (or fails) on a Dependabot PR** → The Dependabot secret store
(Phase 4) wasn't populated, or was populated with different values than the Actions store. Check
`gh secret list --app dependabot --repo <repo>` against `gh secret list --repo <repo>` — they
should list the same secret *names* (values are, of course, opaque from the CLI).

**Refreshing any non-root route on the deployed site 404s** → `firebase.json` is missing the
catch-all rewrite (`"rewrites": [{"source": "**", "destination": "/index.html"}]`), or it's
present but shadowed by an earlier, more specific rule.

**`gcloud iam service-accounts create` fails with an ID-length error** → The chosen service
account name exceeds 30 characters. Shorten it (see Phase 3) rather than guessing at truncation.

**An automated PR reviewer (Copilot, etc.) flags something** → Evaluate each comment on its
merits rather than reflexively implementing all of them. Some are genuinely worth fixing (pin
third-party Actions to a commit SHA instead of a floating tag; derive the Node version from
`.nvmrc` via `node-version-file` instead of duplicating the number in the workflow; add the
fail-fast secret check above). Others reflect a stale assumption a well-configured repo has
already solved — the classic false positive here is "Dependabot PRs won't have secrets," which
is exactly what the Dependabot secret store from Phase 4 exists to prevent. When pushing back,
reply with the actual reasoning (and resolve the review thread) rather than either silently
ignoring the comment or implementing an unnecessary change to appease it.

**Resolving review threads after replying** → GitHub's REST API can post a reply to an inline PR
comment (`POST /repos/{owner}/{repo}/pulls/{pull_number}/comments/{comment_id}/replies`), but
*resolving* the thread requires the GraphQL API (`resolveReviewThread` mutation) — REST has no
equivalent. Look up the thread ID via a `reviewThreads` GraphQL query keyed on the comment's
`databaseId` first.
