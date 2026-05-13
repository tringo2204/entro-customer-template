# __CUSTOMER_NAME__ — Odoo customizations

Custom Odoo addons + deployment for **__CUSTOMER_NAME__**.

| | |
|---|---|
| Slug | `__CUSTOMER_SLUG__` |
| Odoo | __ODOO_VERSION__ __ODOO_EDITION__ |
| Staging | __STAGING_URL__ |
| Slack | `__SLACK_CHANNEL_NAME__` |

## Quick start (dev)

```bash
git clone git@github.com:__GITHUB_OWNER__/__CUSTOMER_SLUG__.git
cd __CUSTOMER_SLUG__
# Branch model: `dev` auto-deploys to staging; `main` to prod after human review
git checkout dev
```

## Repo layout

```
addons/                    # Custom Odoo modules (1 dir per module)
drafts/                    # Spec + plan markdown (BA/PM agent output)
.entro/customer.yml        # Metadata for Entro agents
.github/workflows/         # CI: deploy-dev.yml runs on push to dev
CLAUDE.md                  # Context Claude reads when it enters this repo
requirements.txt           # Extra Python deps for custom addons
```

## Agent workflow (via Slack)

Post a requirement in `__SLACK_CHANNEL_NAME__` Slack channel. The Entro
orchestrator (a Claude CLI session) will:

1. **BA** drafts a spec to `drafts/spec-YYYY-MM-DD-{slug}.md`
2. You approve in the thread
3. **PM** breaks it into tasks (`drafts/plan-...json`)
4. **Dev** codes each task on `dev` branch, pushes → staging auto-deploys
5. **QA** runs E2E on staging URL
6. You review on staging → merge `dev → main` when ready

## Manual deployment

Push to `dev` → staging redeploys automatically (`.github/workflows/deploy-dev.yml`).

Prod deploys are gated behind a manual PR merge `dev` → `main`.

---

Generated from [entro-customer-template](https://github.com/tringo2204/entro-customer-template) v__TEMPLATE_VERSION__.
