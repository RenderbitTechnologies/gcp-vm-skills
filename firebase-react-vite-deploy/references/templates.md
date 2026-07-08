# Deploy File Templates

All templates use `{{PLACEHOLDER}}` syntax. Find-and-replace every placeholder with real values
collected in Phase 0 of SKILL.md. These already bake in the hardening a real deploy's PR review
surfaced after the fact (SHA-pinned action, `node-version-file`, fail-fast secret check) — no
follow-up review round-trip should be needed if these are used as-is.

---

## firebase.json

The catch-all rewrite is what makes a history-API router (`react-router`'s `BrowserRouter`,
`createBrowserRouter`, etc.) survive a hard refresh on a deep route — without it, Firebase 404s
on anything but `/`. The cache header assumes Vite's default content-hashed filenames
(`assets/index-<hash>.js`) which are safe to cache forever since a new build produces new hashes.

```json
{
  "hosting": {
    "public": "{{FRONTEND_DIR}}/{{BUILD_OUTPUT}}",
    "ignore": ["firebase.json", "**/.*", "**/node_modules/**"],
    "rewrites": [{ "source": "**", "destination": "/index.html" }],
    "headers": [
      {
        "source": "assets/**",
        "headers": [{ "key": "Cache-Control", "value": "public, max-age=31536000, immutable" }]
      }
    ]
  }
}
```
Omit `{{FRONTEND_DIR}}/` (just use `{{BUILD_OUTPUT}}`) if the Vite app is at the repo root rather
than a monorepo subdirectory.

---

## .firebaserc

```json
{
  "projects": {
    "default": "{{PROJECT_ID}}"
  }
}
```
Use the **actual** project ID Firebase assigned in Phase 2 — if the requested ID was taken, this
is the suffixed one, not the originally-requested string.

---

## .github/workflows/firebase-hosting-merge.yml

```yaml
name: Deploy Frontend to Firebase (live)

on:
  push:
    branches: [main]
    paths:
      - '{{FRONTEND_DIR}}/**'
      - 'firebase.json'
      - '.firebaserc'
      - '.github/workflows/firebase-hosting-merge.yml'
  workflow_dispatch:

concurrency:
  group: firebase-hosting-live
  cancel-in-progress: false

jobs:
  build_and_deploy:
    runs-on: ubuntu-latest
    timeout-minutes: 10
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version-file: {{FRONTEND_DIR}}/.nvmrc
          cache: npm
          cache-dependency-path: {{FRONTEND_DIR}}/package-lock.json
      - run: npm ci
        working-directory: {{FRONTEND_DIR}}
      - name: Verify required build secrets are set
        env:
          VITE_API_BASE_URL: ${{ secrets.VITE_API_BASE_URL }}
          VITE_IMAGE_BASE_URL: ${{ secrets.VITE_IMAGE_BASE_URL }}
        run: |
          if [ -z "$VITE_API_BASE_URL" ] || [ -z "$VITE_IMAGE_BASE_URL" ]; then
            echo "::error::VITE_API_BASE_URL and VITE_IMAGE_BASE_URL must be set as repo secrets — otherwise the build silently falls back to localhost."
            exit 1
          fi
      - run: npm run build
        working-directory: {{FRONTEND_DIR}}
        env:
          VITE_API_BASE_URL: ${{ secrets.VITE_API_BASE_URL }}
          VITE_IMAGE_BASE_URL: ${{ secrets.VITE_IMAGE_BASE_URL }}
          # ...add every other VITE_* var the Phase 0 grep audit found...
      - uses: FirebaseExtended/action-hosting-deploy@{{ACTION_SHA}} # v0
        with:
          repoToken: ${{ secrets.GITHUB_TOKEN }}
          firebaseServiceAccount: ${{ secrets.FIREBASE_SERVICE_ACCOUNT }}
          channelId: live
          projectId: {{PROJECT_ID}}
```

Resolve `{{ACTION_SHA}}` once, don't guess it:
```bash
gh api repos/FirebaseExtended/action-hosting-deploy/commits/v0 --jq '.sha'
```
Pin to whatever SHA this returns — a floating major-version tag like `@v0` is a legitimate
supply-chain concern (an automated reviewer flagged this in a real deploy), and re-resolving the
tag to its current commit is cheap enough to do every time this template is used.

---

## .github/workflows/firebase-hosting-pull-request.yml

The `if:` guard skips PRs from external forks (they can't see repo secrets, so a build would
just fail) but **not** Dependabot PRs — those are same-repo branches, not forks.

```yaml
name: Deploy Frontend Preview (PR)

on:
  pull_request:
    paths:
      - '{{FRONTEND_DIR}}/**'
      - 'firebase.json'
      - '.firebaserc'
      - '.github/workflows/firebase-hosting-pull-request.yml'

permissions:
  checks: write
  contents: read
  pull-requests: write

jobs:
  build_and_preview:
    if: ${{ github.event.pull_request.head.repo.full_name == github.repository }}
    runs-on: ubuntu-latest
    timeout-minutes: 10
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version-file: {{FRONTEND_DIR}}/.nvmrc
          cache: npm
          cache-dependency-path: {{FRONTEND_DIR}}/package-lock.json
      - run: npm ci
        working-directory: {{FRONTEND_DIR}}
      - name: Verify required build secrets are set
        env:
          VITE_API_BASE_URL: ${{ secrets.VITE_API_BASE_URL }}
          VITE_IMAGE_BASE_URL: ${{ secrets.VITE_IMAGE_BASE_URL }}
        run: |
          if [ -z "$VITE_API_BASE_URL" ] || [ -z "$VITE_IMAGE_BASE_URL" ]; then
            echo "::error::VITE_API_BASE_URL and VITE_IMAGE_BASE_URL must be set as repo secrets — otherwise the build silently falls back to localhost."
            exit 1
          fi
      - run: npm run build
        working-directory: {{FRONTEND_DIR}}
        env:
          VITE_API_BASE_URL: ${{ secrets.VITE_API_BASE_URL }}
          VITE_IMAGE_BASE_URL: ${{ secrets.VITE_IMAGE_BASE_URL }}
      - uses: FirebaseExtended/action-hosting-deploy@{{ACTION_SHA}} # v0
        with:
          repoToken: ${{ secrets.GITHUB_TOKEN }}
          firebaseServiceAccount: ${{ secrets.FIREBASE_SERVICE_ACCOUNT }}
          projectId: {{PROJECT_ID}}
```
Preview channels auto-expire after 7 days by default — add `expires: 30d` under the deploy
action's `with:` block if the user wants longer-lived previews.

---

## {{FRONTEND_DIR}}/.nvmrc

```
{{NODE_VERSION}}
```
If a sibling backend already exists (deployed via `gcp-node-postgres-vm-deploy` / `gcp-node-mongodb-vm-deploy`),
match its Node version rather than picking a fresh default — check that skill's VM bootstrap
script or `.nvmrc` for the number actually in use.
