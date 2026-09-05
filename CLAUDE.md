# Claude context — __CUSTOMER_NAME__

You are inside the __CUSTOMER_SLUG__ customer repo (Odoo __ODOO_VERSION__ __ODOO_EDITION__).

## Layout

- `addons/` — custom Odoo modules for this customer
- `drafts/` — spec/plan markdown produced by BA and PM agents (work-in-progress, often gitignored or kept on a dev branch)
- `.entro/customer.yml` — metadata (slug, Odoo version, Slack channel, staging URL)
- `.github/workflows/deploy-dev.yml` — pushes to `dev` branch auto-deploy to staging

## Conventions

- Each new feature → own module under `addons/{module_name}/`, depends on standard Odoo addons via `__manifest__.py`
- One Dev task → one branch `feat/T-<task_id>-<slug>` → one PR. This holds for `dev`/staging too: the PR is where the Reviewer subagent and CI report, so a direct commit skips both
- Tests live in `addons/{module}/tests/`, run via `pytest` or `odoo-bin --test-tags`
- Vietnamese OK for user-facing strings (`name`, `description` of records); code identifiers + docstrings in English

## How to find things

- "Add field X to model Y" → `Grep "_name = '\\bY\\b'" addons/` then edit the matching `.py`
- "How does feature Z work" → `Grep` then `Read`; if multi-file, follow imports from `__manifest__.py`
- "Why this addon depends on Z" → check `addons/{addon}/__manifest__.py` `'depends'` list

## Deploy flow

```
git checkout -b feat/T-<task_id>-<slug> dev
# make changes
git commit -m "feat: ..."
git push origin feat/T-<task_id>-<slug>
# open a PR into dev → Reviewer + CI run on it
# a human merges the PR → GH Actions deploy-dev.yml fires
#   → SSH staging → git pull → restart Odoo
```

For prod: a human merges `dev` → `main` after review; CI-prod deploys main.
Nothing in this repo merges into `main` on your behalf.

## Out of scope for Claude

- Reaching the prod server any way other than `mcp__entro__ssh_prod`, which
  gates the command, checks the admin allowlist and writes the audit trail.
  Read-only inspection through that tool is fine and expected; writes there
  need an admin.
- Committing secrets (`.env`, credentials)
- Modifying `.github/workflows/*` without an explicit human request
