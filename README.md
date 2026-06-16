# `/wp-task` — Read-only WordPress maintenance analysis (Claude Code skill)

A Claude Code skill that **reads** a ClickUp task and the code of a WordPress site
and returns an **action plan** telling you **what to do and where**, respecting how
that specific site was built (Elementor, Gutenberg/blocks, ACF, page builders,
classic theme, etc.).

It does **not** edit anything — it just hands you the plan. Ask for the changes
afterward, in a separate step.

## What it does

1. Reads the ClickUp task (title, description, comments, custom fields) via the
   ClickUp MCP — **read-only**, it never changes the task.
2. Detects the site's build stack (theme/child theme, builder vs blocks vs PHP
   templates, where the custom logic lives).
3. Maps the task to the exact files/lines where the change should happen.
4. Outputs a structured plan: stack, action steps, risks, validation, open
   questions.

## Installation

This is a standard Claude Code skill — it lives in a `.claude/skills/` folder.
Clone it into one of two places:

**Per-project** (available only when you start Claude in that project):

```bash
git clone https://github.com/<you>/wp-task .claude/skills/wp-task
```

**Global** (available in every project):

```bash
git clone https://github.com/<you>/wp-task ~/.claude/skills/wp-task
```

### Where you start Claude matters

Claude Code discovers project skills in `.claude/skills/` at the **root of the repo
you open Claude from** (and its parent folders, up to that repo root). The site
path you pass as the second argument is resolved relative to that working
directory.

So put the skill at the root from which you manage your sites, and start Claude
there. For example, if you keep many sites under one parent folder:

```
my-sites/                  ← start Claude here; skill installed here
├── .claude/skills/wp-task/
├── d03/sitea.com/
└── d04/siteb.com/
```

then `d03/sitea.com` (the second argument) resolves correctly. The `d03/d04`
layout is just an example convention — replace it with whatever path structure you
use. (Global install in `~/.claude/skills/` works regardless of where you start.)

## Usage

```
/wp-task <task-link-or-id> <repo/site-folder> [optional additional context]
```

Examples:

```
/wp-task https://app.clickup.com/t/abc123 d03/sitea.com
/wp-task abc123 d04/siteb.com prioritize mobile, the client already approved the new copy
```

- **1st argument**: ClickUp task link or ID.
- **2nd argument**: `repo/site` path to the site folder (e.g. `d03/sitea.com`).
- **Rest (optional)**: free-form text added as context beyond what is in the task.
  No quotes needed — everything after the site folder is treated as your context,
  and takes priority over the task content.

## Prerequisites

- **ClickUp MCP** configured and active in Claude Code.
- The site folder you point to must be present on disk under your working
  directory (the `repo/site` path is a convention you choose — adjust it freely).

## Security & privacy

- **No secrets in this repo.** The skill contains no credentials. The ClickUp token
  lives in your Claude Code MCP configuration, not in these files — so this skill
  is safe to publish publicly.
- **Do not commit client sites alongside it.** Keep this skill in its own
  repository (this one). Don't add your sites' folders (`d03/`, `d04/`…) to it.

## Customization

- **Teach it your conventions**: edit `reference/wp-stack-detection.md` or add new
  `.md` files under `reference/` and reference them from `SKILL.md`. Good
  candidates: your agency's folder structure, plugins you always use, your child
  theme pattern.
- **Change the plan format**: edit the "Step 4" section of `SKILL.md`.

## License

MIT — see [LICENSE](LICENSE).
