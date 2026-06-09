# Lumen Ready — Paperclip company package

A portable [Agent Companies](https://agentcompanies.io/specification) package for Paperclip.
It defines a DTC headlamp brand positioned as **"rugged, rechargeable, reliable headlamps you can
trust outdoors and in an emergency"** and seeds the work to (1) build a buyer-education
knowledgebase and (2) produce a go-to-market marketing strategy.

## Structure

```
COMPANY.md                         Mission + 2 goals + positioning
agents/
  gm/AGENT.md                      General Manager (reports to the human board)
  category-researcher/AGENT.md     Sourced category & market dossier
  knowledgebase-lead/AGENT.md      Buyer-education content
  cmo/AGENT.md                     Positioning, GTM, SEO/growth
projects/
  headlamp-knowledgebase/PROJECT.md
  go-to-market/PROJECT.md
tasks/
  category-research-dossier/TASK.md   (researcher)  ← unblocks everything
  kb-taxonomy/TASK.md                 (kb-lead)
  kb-cornerstone-articles/TASK.md     (kb-lead)
  positioning-and-brand-names/TASK.md (cmo)
  gtm-strategy/TASK.md                (cmo)
  seo-keyword-map/TASK.md             (cmo)
```

Org chart: `gm` → { `category-researcher`, `knowledgebase-lead`, `cmo` }.

## Load it into Paperclip

**Option A — import from GitHub (recommended):**
```sh
# inside the paperclip container, once the CLI is authenticated to the instance
paperclipai company import <github-url-of-this-repo> --target new --dry-run   # preview
paperclipai company import <github-url-of-this-repo> --target new --yes       # apply
```

**Option B — import from a local folder** (if the files are on the container):
```sh
paperclipai company import /path/to/this-folder --target new --dry-run
paperclipai company import /path/to/this-folder --target new --yes
```

**Option C — build in the UI** using these files as the blueprint (New Company → goals → 4 agents
with the AGENT.md bodies as their prompts → 2 projects → 6 tasks).

## After import
- Set each agent's adapter to **`claude_local`** and add `CLAUDE_CODE_OAUTH_TOKEN` to the agent (or
  project) **env** so they run on your Claude subscription. (Server/Coolify env vars are NOT passed
  to agent processes — it must be in the agent/project env.)
- Set **per-agent monthly budgets** so usage can't run away.
- Brand name is intentionally a working title ("Lumen Ready") — the CMO's first task generates
  options for you to choose.
