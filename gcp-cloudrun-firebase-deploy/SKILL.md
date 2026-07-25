---
name: gcp-cloudrun-firebase-deploy
description: >
  Deploy a Docker/Python (or any containerized) backend to Google Cloud Run, wire up GitHub Actions
  for keyless CI/CD via Workload Identity Federation, and put a custom domain in front of it with
  Firebase Hosting. Use this skill whenever the user wants to: deploy a Dockerized app to Cloud Run,
  set up "gcloud run deploy" via GitHub Actions, move a container off a VM/VPS/Docker Compose setup
  onto serverless infrastructure, put a custom domain on a Cloud Run service, or asks anything like
  "deploy this to Cloud Run", "set up CI/CD for my Docker app on GCP", or "host this on Firebase but
  it's a backend not a static site" (Firebase Hosting's `run` rewrite target is exactly for this).
  Also use for troubleshooting an existing Cloud Run + GitHub Actions setup — WIF auth failures,
  a container that won't bind to Cloud Run's port, secrets not reaching the container, GitHub Actions
  variables that mysteriously vanished, or a push rejected for lacking the `workflow` OAuth scope.
  For a static frontend (Vite/React) instead, see `firebase-react-vite-deploy`; for a persistent VM
  instead of serverless, see `gcp-node-postgres-vm-deploy` / `gcp-node-mongodb-vm-deploy`.
---

# GCP Cloud Run + Firebase Hosting Deploy

Provisions Cloud Run (serverless containers), wires up GitHub Actions to build and deploy on every
push to `main` via keyless Workload Identity Federation, and puts Firebase Hosting in front for a
custom domain with automatic TLS.

Every phase below reflects a **real production deploy** and the actual failures hit along the way —
not just the happy path. Read the "Hard-won lesson" callouts closely; they exist because each one
cost real debugging time once already.

**Stack (opinionated defaults, all overridable):**
- Compute: Cloud Run (fully managed, scales to zero, no VM to patch)
- Registry: Google Artifact Registry (Cloud Run's native deploy source)
- Secrets: Google Secret Manager, mounted via `--set-secrets`
- CD: GitHub Actions, keyless auth via Workload Identity Federation (no long-lived JSON keys)
- Domain: Firebase Hosting `run` rewrite (proxies a custom domain to the Cloud Run service, free TLS)
- Rollout: automatic traffic promotion on deploy (Cloud Run's default health-check gating is enough
  for most apps; see Phase 9 for rollback if a bad revision ever gets through)

---

## Phase 0 — Gather information (don't skip the code/Dockerfile audit)

Ask for anything not obvious from context:

| Variable | Example | Notes |
|---|---|---|
| `GCP_PROJECT_ID` | `myapp-prod` | New or existing project. If new, confirm billing account (Phase 2) |
| `GCP_REGION` | `asia-south1` | Cloud Run + Artifact Registry region — pick one near most users |
| `AR_REPO` | `myapp` | Artifact Registry Docker repo name |
| `SERVICE_NAME` | `myapp-api` | Cloud Run service name |
| `GITHUB_REPO` | `org/repo` | `owner/name`, from `git remote -v` |
| `CUSTOM_DOMAIN` | `api.example.com` | Optional |
| `ENV_SECRETS` | `GEMINI_API_KEY`, `DATABASE_URL` | Every secret the container needs at runtime |

**Read the Dockerfile before anything else.** The single most common blocker in this whole
deploy is a container that doesn't listen on the port Cloud Run actually gives it. Cloud Run
injects a `PORT` environment variable (commonly `8080`, but never hardcode that assumption either
— always read it from the env) and health-checks the container on that port. Check:

- Does the app's server (uvicorn/gunicorn/Express/etc.) bind to `process.env.PORT` /
  `os.environ["PORT"]`, or is the port hardcoded?
- Is the Dockerfile's `CMD` in **exec form** (`CMD ["uvicorn", "app:app", "--port", "8000"]`)? Exec
  form is a literal argv array — the container runtime does **not** invoke a shell, so `$PORT`
  never expands and the app always binds to the hardcoded `8000` no matter what Cloud Run sets.
  This fails silently in a specific way: the container starts fine, logs look normal, and the
  deploy just times out waiting for a health check that can never succeed. See Phase 1 for the fix.

**Check `docker-compose.yml` and any deploy docs** for hardcoded registry references (an old GHCR
path, a different cloud) that should be updated once Artifact Registry is the new source of truth.

**Check for an existing `.github/workflows/*.yml`.** If CI already publishes an image somewhere
(GHCR, Docker Hub), the natural move is usually to add Artifact Registry as a second push target
rather than replace the existing one — ask if the user wants to keep the old registry as a
self-host fallback.

**Confirm the billing situation up front** (`gcloud billing accounts list`). If there's more than
one open billing account, ask which one to link — don't guess on real money. If there's a project
already, `gcloud services list --project={{GCP_PROJECT_ID}}` shows what's already enabled so
Phase 2 doesn't redundantly re-enable APIs.

---

## Phase 1 — Fix the Dockerfile to honor Cloud Run's `$PORT`

**Read `references/templates.md`** for the exact per-framework patterns (uvicorn, gunicorn,
Node/Express, Go). The core fix is almost always this simple — switch `CMD` from exec form to
shell form so the shell expands the variable at container start:

```dockerfile
EXPOSE 8080
# shell form so $PORT expands (Cloud Run injects PORT; default below keeps local/compose usage working)
CMD uvicorn app:app --host 0.0.0.0 --port ${PORT:-8080}
```

Keep `EXPOSE` for documentation — Cloud Run ignores it, but Compose and humans reading the
Dockerfile still benefit. Only reach for a shell entrypoint script instead of inline shell-form
`CMD` if the app has real shutdown logic worth an `exec` handoff for signal propagation (graceful
DB connection draining, etc.) — most small services don't, and a script is unnecessary ceremony
for them.

**If the app is already `PORT`-aware, don't touch the Dockerfile.** Not every app needs this fix —
plenty of Node/Express apps already do `process.env.PORT || 3000` and use exec-form `CMD` with a
plain script entrypoint (`CMD ["node", "server.js"]`), which is fine since the port logic lives in
JS, not the shell. Changing a Dockerfile that doesn't need it is exactly the kind of unrequested
edit to avoid — verify the actual failure mode applies before "fixing" it.

Verify locally before touching any cloud infrastructure:
```bash
docker build -t {{APP_NAME}}-local .
docker run --rm -p 8080:8080 -e PORT=8080 {{APP_NAME}}-local   # Cloud Run-style
curl localhost:8080/health   # or whatever the app's health endpoint is
```

---

## Phase 2 — One-time GCP project setup

```bash
# New project only — skip if deploying into an existing one
gcloud projects create {{GCP_PROJECT_ID}} --name="{{DISPLAY_NAME}}"

# Billing — list accounts, ask the user which to use if more than one is open
gcloud billing accounts list
gcloud billing projects link {{GCP_PROJECT_ID}} --billing-account=<ACCOUNT_ID>

gcloud services enable run.googleapis.com artifactregistry.googleapis.com \
  secretmanager.googleapis.com iamcredentials.googleapis.com \
  cloudbuild.googleapis.com firebase.googleapis.com \
  --project={{GCP_PROJECT_ID}}

gcloud artifacts repositories create {{AR_REPO}} \
  --repository-format=docker --location={{GCP_REGION}} \
  --project={{GCP_PROJECT_ID}} \
  --description="{{APP_NAME}} images"
```

**Hard-won lesson — pass `--project` explicitly on every command.** If `gcloud` is already
configured for a different project (a sibling service, an earlier deploy), the active default
will silently point commands at the wrong project. Don't `gcloud config set project` either —
that mutates state the user didn't ask to change. Pass `--project` every time instead.

---

## Phase 3 — Secrets in Secret Manager

For each runtime secret (API keys, DB URLs), create it in Secret Manager rather than baking it
into the image or a GitHub secret that the container never sees:

```bash
echo -n "<the-secret-value>" | gcloud secrets create {{SECRET_NAME}} \
  --project={{GCP_PROJECT_ID}} --data-file=-
```

**If the secret is a provider API key you can create programmatically** (e.g. a Gemini API key
via `apikeys.googleapis.com`), never print the raw key to the terminal or chat — pipe it straight
into Secret Manager:

```bash
gcloud services enable apikeys.googleapis.com --project={{GCP_PROJECT_ID}}
gcloud services api-keys create --project={{GCP_PROJECT_ID}} \
  --display-name="{{APP_NAME}} key" \
  --api-target=service={{TARGET_API}}
KEY_NAME=$(gcloud services api-keys list --project={{GCP_PROJECT_ID}} \
  --filter="displayName={{APP_NAME}} key" --format="value(name)")
gcloud services api-keys get-key-string "$KEY_NAME" --format="value(keyString)" \
  | gcloud secrets create {{SECRET_NAME}} --project={{GCP_PROJECT_ID}} --data-file=-
```
`api-keys create`'s own response embeds the raw key string in its JSON output — that's
unavoidable, the subcommand has no value-only format flag. Never echo, log, or repeat that output;
the `get-key-string --format="value(keyString)" | gcloud secrets create ... --data-file=-` pipe is
what keeps the plaintext from ever landing in a terminal transcript a second time.

**Hard-won lesson — two identities need read access to the same secret, not one.** It's easy to
grant the CI deploy service account (Phase 4) access and stop there, but that account only
*deploys* — it's Cloud Run's own **runtime** service account that reads the secret when the
container actually starts. Grant both:

```bash
gcloud secrets add-iam-policy-binding {{SECRET_NAME}} --project={{GCP_PROJECT_ID}} \
  --member="serviceAccount:{{CI_SA}}@{{GCP_PROJECT_ID}}.iam.gserviceaccount.com" \
  --role="roles/secretmanager.secretAccessor"

PROJECT_NUMBER=$(gcloud projects describe {{GCP_PROJECT_ID}} --format="value(projectNumber)")
gcloud secrets add-iam-policy-binding {{SECRET_NAME}} --project={{GCP_PROJECT_ID}} \
  --member="serviceAccount:${PROJECT_NUMBER}-compute@developer.gserviceaccount.com" \
  --role="roles/secretmanager.secretAccessor"
```
(`{{PROJECT_NUMBER}}-compute@developer.gserviceaccount.com` is Cloud Run's default runtime
identity unless the service was created with a custom runtime service account — check
`gcloud run services describe {{SERVICE_NAME}} --format="value(spec.template.spec.serviceAccountName)"`
on an existing service rather than assuming.)

---

## Phase 4 — CI deploy identity + Workload Identity Federation

```bash
gcloud iam service-accounts create {{CI_SA}} \
  --project={{GCP_PROJECT_ID}} --display-name="{{APP_NAME}} CI/CD deployer"
```
**Hard-won lesson — service account IDs are capped at 30 characters.** A descriptive name like
`github-actions-<full-app-name>-deployer` easily blows past this and fails outright. Prefer
something short and collision-resistant instead — count the characters before proposing
`{{CI_SA}}`, don't discover the limit from an error.
```bash

for ROLE in roles/run.admin roles/artifactregistry.writer roles/iam.serviceAccountUser; do
  gcloud projects add-iam-policy-binding {{GCP_PROJECT_ID}} \
    --member="serviceAccount:{{CI_SA}}@{{GCP_PROJECT_ID}}.iam.gserviceaccount.com" --role="$ROLE"
done

gcloud iam workload-identity-pools create github-pool --location="global" \
  --project={{GCP_PROJECT_ID}} --display-name="GitHub Actions Pool"

gcloud iam workload-identity-pools providers create-oidc github-provider \
  --location="global" --workload-identity-pool="github-pool" --project={{GCP_PROJECT_ID}} \
  --issuer-uri="https://token.actions.githubusercontent.com" \
  --attribute-mapping="google.subject=assertion.sub,attribute.repository=assertion.repository" \
  --attribute-condition="assertion.repository=='{{GITHUB_REPO}}'"

PROJECT_NUMBER=$(gcloud projects describe {{GCP_PROJECT_ID}} --format="value(projectNumber)")
gcloud iam service-accounts add-iam-policy-binding \
  {{CI_SA}}@{{GCP_PROJECT_ID}}.iam.gserviceaccount.com \
  --role="roles/iam.workloadIdentityUser" \
  --member="principalSet://iam.googleapis.com/projects/${PROJECT_NUMBER}/locations/global/workloadIdentityPools/github-pool/attribute.repository/{{GITHUB_REPO}}"

WIF_PROVIDER=$(gcloud iam workload-identity-pools providers describe github-provider \
  --location=global --workload-identity-pool=github-pool --project={{GCP_PROJECT_ID}} \
  --format="value(name)")
```

**Why WIF instead of a downloaded JSON key:** a service account key is a long-lived credential
that has to be stored as a GitHub secret and rotated forever; WIF lets GitHub's own OIDC token
prove identity per-run, scoped to exactly `{{GITHUB_REPO}}` via the attribute condition above —
nothing to leak, nothing to rotate.

**Hard-won lesson — verify bindings actually landed, don't trust truncated CLI output.**
`gcloud iam service-accounts get-iam-policy` output can be truncated in a terminal in a way that
looks complete but isn't. Re-check with an explicit filter before moving on:
```bash
gcloud iam service-accounts get-iam-policy {{CI_SA}}@{{GCP_PROJECT_ID}}.iam.gserviceaccount.com \
  --project={{GCP_PROJECT_ID}} --format=json \
  --flatten="bindings[].members" --filter="bindings.role:roles/iam.workloadIdentityUser"
```
An auth failure three phases later, from a binding that silently didn't take, is much more
expensive to debug than a 10-second check now.

---

## Phase 5 — Scaffold the GitHub Actions workflow

**Read `references/templates.md`** for the full workflow YAML. Key structural points, not just
copy-paste:

- Two jobs: `docker` (build + push) then `deploy` (`needs: docker`), so a build failure can't
  produce a false-success deploy.
- Auth via `google-github-actions/auth@v2` reading three **repo Variables** (`vars.GCP_PROJECT_ID`,
  `vars.GCP_WORKLOAD_IDENTITY_PROVIDER`, `vars.GCP_SERVICE_ACCOUNT`) — Variables, not Secrets,
  because WIF means none of these three values are sensitive on their own (no key material).
- `docker/build-push-action@v6` with `cache-from: type=gha` / `cache-to: type=gha,mode=max` —
  GitHub's native Actions cache backend, no extra registry or secrets needed. `mode=max` caches
  every intermediate layer (not just the final image), which matters most for the `pip
  install`/`npm ci` layer — the expensive one to redo, and it only invalidates when the
  dependency manifest actually changes.
- Deploy via `google-github-actions/deploy-cloudrun@v2`, image pinned to the just-built `github.sha`
  tag (not `:latest` — a floating tag deploying whatever happened to be pushed most recently is
  exactly the kind of race a CD pipeline should avoid), with `secrets: {{ENV_VAR_NAME}}={{SECRET_NAME}}:latest`.

Set the three repo Variables via `gh` (this is the *only* place these values need to exist —
they're read by the workflow, not embedded in it):
```bash
gh variable set GCP_PROJECT_ID --repo {{GITHUB_REPO}} --body "{{GCP_PROJECT_ID}}"
gh variable set GCP_WORKLOAD_IDENTITY_PROVIDER --repo {{GITHUB_REPO}} --body "$WIF_PROVIDER"
gh variable set GCP_SERVICE_ACCOUNT --repo {{GITHUB_REPO}} --body "{{CI_SA}}@{{GCP_PROJECT_ID}}.iam.gserviceaccount.com"
```

**Hard-won lesson — `gh variable list` can lie, verify via the API directly.** GitHub Actions
variables can get silently wiped — most commonly when an org admin toggles Actions off and back on
for the repo to apply an org-wide policy change (see Phase 8's troubleshooting). If a later CI run
fails with an auth step whose resolved `with:` block looks emptied out, don't just re-run — confirm
the variables actually exist first:
```bash
gh api repos/{{GITHUB_REPO}}/actions/variables
```
`total_count: 0` when you know you set them means they're gone, not that something else is wrong —
recreate them with explicit `--repo` flags and re-check the API response before re-triggering CI.

---

## Phase 6 — Bootstrap: first manual deploy (before CI takes over)

CI can't deploy a service that doesn't exist yet, and it can't fix its own auth if the very first
run is also the first thing to touch Cloud Run. Do one manual deploy first:

```bash
docker build -t {{GCP_REGION}}-docker.pkg.dev/{{GCP_PROJECT_ID}}/{{AR_REPO}}/{{APP_NAME}}:bootstrap .
gcloud auth configure-docker {{GCP_REGION}}-docker.pkg.dev --project={{GCP_PROJECT_ID}}
docker push {{GCP_REGION}}-docker.pkg.dev/{{GCP_PROJECT_ID}}/{{AR_REPO}}/{{APP_NAME}}:bootstrap

gcloud run deploy {{SERVICE_NAME}} \
  --image={{GCP_REGION}}-docker.pkg.dev/{{GCP_PROJECT_ID}}/{{AR_REPO}}/{{APP_NAME}}:bootstrap \
  --region={{GCP_REGION}} --platform=managed --allow-unauthenticated \
  --set-secrets={{ENV_VAR_NAME}}={{SECRET_NAME}}:latest --memory=512Mi --min-instances=0 \
  --project={{GCP_PROJECT_ID}}
```

**Hard-won lesson — Docker Desktop's daemon lifecycle is not instant, and `docker info` doesn't
fail fast while it's mid-startup.** If `docker build`/`push` fails with an `npipe`/socket
connection error, Docker Desktop isn't running yet. Starting it and then immediately running
`docker info` to check readiness can hang indefinitely rather than erroring — poll with a timeout
or a short retry loop instead of a single blocking check.

**Hard-won lesson — `docker-credential-gcloud` and `gcloud` itself may not be resolvable on
`PATH`** in whatever shell is running the build (especially on Windows, especially in a tool
sandboxed to its own environment per invocation). If `docker push`/`login` fails with `executable
file not found in %PATH%` or `gcloud: command not found`, locate the SDK's `bin` directory and
export it explicitly for that shell invocation — don't assume a PATH fix in one command persists
to the next one.

**Hard-won lesson — large-layer `docker push` failures over a flaky connection are usually just
transient.** A `broken pipe` / `use of closed network connection` error on a big layer (a Python
venv, `node_modules`, etc.) is common through Docker Desktop's internal proxy and almost always
resolves by simply retrying — Docker resumes from whatever layers already landed rather than
starting over. Retry a few times before treating it as a real failure.

**Hard-won lesson — `gcloud run deploy` saying "Image not found" right after a push that looked
done means check the push's actual exit code, not the deploy error.** A partially-failed `docker
push` (the broken-pipe case above, or anything else that fails silently mid-stream) can leave the
shell looking like it moved on normally, so the first visible error shows up one step later, at
`gcloud run deploy`, complaining the image tag doesn't exist. Re-run the push and confirm it
actually reports every layer pushed (or `Layer already exists`) before re-diagnosing the deploy
step itself.

---

## Phase 7 — Firebase Hosting for the custom domain

Firebase Hosting can proxy a custom domain straight to a Cloud Run service via a `run` rewrite —
no separate load balancer needed:

```json
{
  "hosting": {
    "public": "public",
    "rewrites": [
      { "source": "**", "run": { "serviceId": "{{SERVICE_NAME}}", "region": "{{GCP_REGION}}" } }
    ]
  }
}
```
```json
{ "projects": { "default": "{{GCP_PROJECT_ID}}" } }
```

**Hard-won lesson — Firebase Hosting requires a `public` directory to exist even when the `"**"`
rewrite intercepts every request before static files would ever be served.** Create an empty
placeholder (`public/.gitkeep`) rather than skipping this — `firebase deploy` refuses to run
without it.

```bash
firebase projects:addfirebase {{GCP_PROJECT_ID}}
firebase deploy --only hosting --project {{GCP_PROJECT_ID}}
```

Custom domain itself has no full CLI equivalent — it's a Console step, and DNS records must be
added by whoever manages the domain's zone regardless:
1. Firebase Console → Hosting → **Add custom domain** → enter `{{CUSTOM_DOMAIN}}`.
2. Firebase shows a **TXT** record (ownership verification) first, then **A** records once verified.
3. SSL auto-provisions after DNS verifies — status moves Pending → Connected (minutes to ~24h).
4. Once connected, verify the *whole* chain, not just the Firebase-reported status: DNS resolution,
   TLS validity, and an actual request through to the container —
   `curl -I https://{{CUSTOM_DOMAIN}}/health` should return the app's real response, not just a
   200 from Firebase's edge. "Console says Connected" and "the app is actually reachable" are two
   different claims; verify both.

---

## Phase 8 — Push code, watch CI, fix what breaks

```bash
git push origin main
gh run watch $(gh run list --repo {{GITHUB_REPO}} --limit 1 --json databaseId -q '.[0].databaseId') \
  --repo {{GITHUB_REPO}}
```

**Hard-won lesson — a push touching `.github/workflows/*.yml` needs the `workflow` OAuth scope,
and plenty of ambient tokens don't have it.** If `git push` is rejected specifically for touching
a workflow file (not a generic auth failure — read the actual error), the fix is a token with that
scope, not a retry. If an SSH remote/key is already set up and authenticated
(`ssh -T git@github.com`), pushing over SSH sidesteps OAuth scopes entirely and is often the
fastest unblock — but always ask before switching push transport, since it's changing how the
repo authenticates rather than just retrying the same thing.

**Hard-won lesson — zero workflow runs triggered despite a successful push usually means an
org-level Actions policy, not a repo-level one.** Check repo-level first
(`gh api repos/{{GITHUB_REPO}}/actions/permissions`), but if that shows enabled and still nothing
runs, the block is very likely at the organization level
(`gh api orgs/{{ORG}}/actions/permissions`) — and inspecting or changing that requires org-admin
access you may not have. Report this clearly rather than guessing further; it needs a human with
org access to flip.

**Hard-won lesson — an org admin toggling Actions off/on to apply a policy change can silently
wipe the repo Variables from Phase 5.** If CI starts failing right after such a change with an
auth step whose `with:` block is empty, re-read Phase 5's troubleshooting note — recreate the
variables and verify via the API before re-running.

**Hard-won lesson — "job was not acquired by Runner of type hosted even after multiple attempts"
is GitHub-side infrastructure flakiness, not a config bug.** Don't start editing the workflow in
response to this specific error; rerun the failed job first (`gh run rerun <id> --failed`) —
it typically succeeds on retry with zero changes.

---

## Phase 9 — Verify end-to-end, and rollback

```bash
gcloud run services describe {{SERVICE_NAME}} --region={{GCP_REGION}} \
  --project={{GCP_PROJECT_ID}} --format="value(status.url)"
curl <that-url>/health
```
Then the Firebase Hosting URL (`<project-id>.web.app/health`), then the custom domain once DNS
has cut over. All three should return the same response — confirms the full DNS → Firebase
Hosting → Cloud Run → app chain, not just that Cloud Run itself is up.

**Rollback**, if a bad revision gets through:
```bash
gcloud run services update-traffic {{SERVICE_NAME}} --region={{GCP_REGION}} \
  --project={{GCP_PROJECT_ID}} --to-revisions=<PREVIOUS_REVISION>=100
```
Firebase Hosting has its own independent rollback (Console → Hosting → release history) if a
`firebase.json` change breaks the rewrite specifically.

---

## Troubleshooting quick reference

| Symptom | Cause | Fix |
|---|---|---|
| Cloud Run deploy times out / health check never passes | `CMD` in exec form with a hardcoded port | Phase 1: shell-form `CMD` with `${PORT:-default}` |
| `Authenticate to GCP` step's resolved inputs are empty | Repo Variables missing or wiped | Phase 5/8: recreate via `gh variable set`, verify with `gh api .../actions/variables` |
| `must specify exactly one of workload_identity_provider or credentials_json` | Same as above — `auth@v2` got no variables at all | Same fix |
| Container starts but Secret Manager value isn't there | Only the CI service account, not Cloud Run's runtime SA, was granted access | Phase 3: bind both identities |
| `docker push`/`login`: `executable file not found in %PATH%` | `gcloud`/`docker-credential-gcloud` not on this shell's PATH | Phase 6: export the SDK bin dir explicitly per invocation |
| `docker push` fails mid-layer with broken pipe | Transient proxy/network flakiness | Phase 6: retry — layers already pushed are resumed, not restarted |
| `gcloud run deploy` says "Image not found" right after a push that looked done | `docker push` actually failed partway, silently | Phase 6: re-check the push's real exit code before treating this as a deploy bug |
| `git push` rejected touching `.github/workflows/*.yml` | Token lacks `workflow` OAuth scope | Get a scoped token, or push via SSH (ask first) |
| Push succeeds but zero workflow runs appear | Actions disabled at the **org** level | Check `orgs/{{ORG}}/actions/permissions`; needs org-admin to fix |
| CI job: "job was not acquired by Runner of type hosted" | Transient GitHub infra flakiness | `gh run rerun <id> --failed` — no config change needed |
| Firebase `deploy --only hosting` refuses to run | No `public/` directory exists | Phase 7: create `public/.gitkeep` even though the rewrite intercepts everything |
| Firebase Console shows domain "Connected" but app seems down | Console status isn't proof of the full request chain | Phase 9: `curl` the actual domain and compare to the Cloud Run URL's response |
