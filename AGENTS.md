# AGENTS.md

Skills collection for deploying apps to GCP. No application code, tests, or build step — each skill is a directory of Markdown instructions plus shell/config templates.

## Layout and packaging

- One skill per top-level directory: `<skill-name>/SKILL.md` (instructions + frontmatter) and `<skill-name>/references/templates.md` (deploy scripts, Caddyfile, workflows, ecosystem config).
- `.github/workflows/release.yml` packages **every top-level dir containing a `SKILL.md`** into `dist/<dir>.skill` on a `v*` tag push. Publishing a skill = adding a top-level directory named exactly the frontmatter `name`. A skill put inside the empty root `skills/` dir would never be released.
- `dist/` is CI-only; never commit it.

## Editing a skill

- Frontmatter `name:` must exactly match the directory name — renames have historically drifted (see commit history). On any rename, also update sibling references: skill descriptions route to each other by `name` (e.g. "For Postgres apps use `gcp-node-...`").
- `description:` is YAML-folded and must stay under 1024 characters; count the folded value, not raw lines.
- `references/templates.md` holds the executable truth (`setup-vm.sh`, `deploy.sh`, `Caddyfile`, `backup.sh`, `ecosystem.config.cjs`, `deploy.yml`). SKILL.md prose must not drift from it — env vars documented in SKILL.md must match the `deploy.yml` heredoc exactly, and templates are `## Phase N`-referenced.
- No lint/test/typecheck exists. Verification is manual: read the skill end-to-end and cross-check every template it references.
- Keep the `## Phase N` workflow structure; placeholders are filled from the user's real project values.

## Releasing and committing

- Push a `v*` tag to trigger the release workflow.
- Commit style: lowercase conventional commits (`fix:`, `feat:`, `docs:`, `chore:`, `refactor:`, `build(deps):`).

## Operational gotchas

- Installed skill copies (e.g. under `~/.agents/skills/`) are not automatically in sync with this repo — re-run `npx skills add RenderbitTechnologies/gcp-vm-skills` or copy after editing here.
- `.remember/` is a local, git-ignored memory dir; never commit its contents.
