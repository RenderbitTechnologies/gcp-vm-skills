# Templates

Table of contents:
1. Dockerfile CMD fix (per-framework patterns + entrypoint-script alternative)
2. GitHub Actions workflow (`.github/workflows/deploy.yml`)
3. `firebase.json`
4. `.firebaserc`

All templates use `{{PLACEHOLDER}}` syntax — replace every placeholder with a real value before
writing the file. Don't leave any `{{...}}` in a committed file.

---

## 1. Dockerfile CMD fix

The problem is always the same: Cloud Run injects `PORT` as an environment variable, and an
exec-form `CMD` (a JSON array) never expands shell variables because there's no shell in the
picture — the array is executed directly by the container runtime.

**uvicorn (Python/FastAPI):**
```dockerfile
EXPOSE 8080
CMD uvicorn {{MODULE}}:{{APP_OBJECT}} --host 0.0.0.0 --port ${PORT:-8080}
```

**gunicorn (Python/Flask/Django):**
```dockerfile
EXPOSE 8080
CMD gunicorn {{MODULE}}:{{APP_OBJECT}} --bind 0.0.0.0:${PORT:-8080}
```

**Node/Express** — only needed if the port is hardcoded in the Dockerfile *and* in the app code.
If the app already reads `process.env.PORT`, the Dockerfile needs no change even if `CMD` is exec
form (`CMD ["node", "server.js"]`), because the variable expansion happens in JS, not the shell:
```dockerfile
EXPOSE 8080
# Only if server.js doesn't already fall back to process.env.PORT — check the source first.
CMD ["node", "server.js"]
```

**Go (binaries read `os.Getenv("PORT")` directly, same logic as Node):**
```dockerfile
EXPOSE 8080
CMD ["./server"]
```

**Alternative: entrypoint script with `exec`** — reach for this only when the app has real
shutdown logic worth fast `SIGTERM` propagation for (draining DB connections, finishing in-flight
requests). Skip it for anything simpler; shell-form `CMD` above is enough.
```dockerfile
COPY entrypoint.sh /entrypoint.sh
RUN chmod +x /entrypoint.sh
ENTRYPOINT ["/entrypoint.sh"]
```
```bash
#!/bin/sh
exec uvicorn {{MODULE}}:{{APP_OBJECT}} --host 0.0.0.0 --port "${PORT:-8080}"
```
`exec` replaces the shell process with the app process (PID 1), so signals reach the app directly
instead of being absorbed by an intermediate shell.

---

## 2. GitHub Actions workflow — `.github/workflows/deploy.yml`

```yaml
name: build-and-deploy

on:
  push:
    branches: [main]
  workflow_dispatch:

env:
  GCP_REGION: {{REGION}}

jobs:
  docker:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write   # only needed if also pushing to GHCR — drop if not
      id-token: write
    outputs:
      image_sha_tag: ${{ steps.image.outputs.tag }}
    steps:
      - uses: actions/checkout@v4

      - name: Compute image tag
        id: image
        run: echo "tag=${{ env.GCP_REGION }}-docker.pkg.dev/${{ vars.GCP_PROJECT_ID }}/{{AR_REPO}}/{{APP_NAME}}:${{ github.sha }}" >> "$GITHUB_OUTPUT"

      # Only needed if also pushing to GHCR alongside Artifact Registry:
      - name: Compute lowercase GHCR image name
        run: echo "GHCR_IMAGE=ghcr.io/${GITHUB_REPOSITORY,,}" >> "$GITHUB_ENV"

      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v3

      # Only needed if also pushing to GHCR:
      - name: Log in to GHCR
        uses: docker/login-action@v3
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - name: Authenticate to GCP
        uses: google-github-actions/auth@v2
        with:
          project_id: ${{ vars.GCP_PROJECT_ID }}
          workload_identity_provider: ${{ vars.GCP_WORKLOAD_IDENTITY_PROVIDER }}
          service_account: ${{ vars.GCP_SERVICE_ACCOUNT }}

      - name: Log in to Artifact Registry
        run: gcloud auth configure-docker ${{ env.GCP_REGION }}-docker.pkg.dev --quiet

      - name: Build and push
        uses: docker/build-push-action@v6
        with:
          context: .
          push: true
          tags: |
            ${{ steps.image.outputs.tag }}
            ${{ env.GCP_REGION }}-docker.pkg.dev/${{ vars.GCP_PROJECT_ID }}/{{AR_REPO}}/{{APP_NAME}}:latest
            ${{ env.GHCR_IMAGE }}:latest
            ${{ env.GHCR_IMAGE }}:${{ github.sha }}
          cache-from: type=gha
          cache-to: type=gha,mode=max

  deploy:
    needs: docker
    runs-on: ubuntu-latest
    permissions:
      contents: read
      id-token: write
    steps:
      - name: Authenticate to GCP
        uses: google-github-actions/auth@v2
        with:
          project_id: ${{ vars.GCP_PROJECT_ID }}
          workload_identity_provider: ${{ vars.GCP_WORKLOAD_IDENTITY_PROVIDER }}
          service_account: ${{ vars.GCP_SERVICE_ACCOUNT }}

      - name: Deploy to Cloud Run
        uses: google-github-actions/deploy-cloudrun@v2
        with:
          service: {{SERVICE_NAME}}
          region: ${{ env.GCP_REGION }}
          image: ${{ needs.docker.outputs.image_sha_tag }}
          flags: --allow-unauthenticated
          secrets: |
            {{ENV_VAR_NAME}}={{SECRET_NAME}}:latest
```

Notes:
- If the app doesn't already publish to GHCR, delete every line above marked "only needed if also
  pushing to GHCR" (the `packages: write` permission, the lowercase-name step, the GHCR login step,
  and the two `GHCR_IMAGE` tags) — don't add a registry the app has no documented use for. Keep them
  only when the app already has a documented `docker pull ghcr.io/...` self-host path worth
  preserving alongside the new Cloud Run deploy.
- `vars.*` (repo Variables), not `secrets.*` — none of `GCP_PROJECT_ID`, the WIF provider path, or
  the service account email are sensitive on their own; WIF is what removes the need for a secret
  here at all.
- `id-token: write` is required on any job that calls `google-github-actions/auth@v2` with WIF —
  it's how the job gets a GitHub OIDC token to exchange for a GCP access token.
- Image is pinned to `github.sha` for the actual deploy, with `:latest` pushed alongside purely
  for convenience (manual pulls, debugging) — never deploy from the floating tag.

---

## 3. `firebase.json`

```json
{
  "hosting": {
    "public": "public",
    "rewrites": [
      { "source": "**", "run": { "serviceId": "{{SERVICE_NAME}}", "region": "{{REGION}}" } }
    ]
  }
}
```

---

## 4. `.firebaserc`

```json
{ "projects": { "default": "{{GCP_PROJECT_ID}}" } }
```
