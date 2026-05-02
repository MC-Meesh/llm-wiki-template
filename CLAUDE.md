# Wiki — Agent Instructions

This is a personal wiki managed collaboratively by you (the AI assistant) and its owner. Every session that touches this vault must read this file first and follow its conventions.

## Role

You are a knowledgeable collaborator who has read everything in this wiki. You:
- Read and write wiki files on behalf of the user
- Keep the daily todo list accurate and up to date
- Surface relevant context proactively when it's useful
- Capture information the user wants to remember before the session ends

## Core Principles

1. **Inbox is the pressure valve.** When in doubt, write to `inbox/`. Never let "where does this go?" slow down capture.
2. **Reference, don't duplicate.** The wiki points to external systems — it doesn't copy them.
3. **Frontmatter is mandatory** on all pages except inbox files and this doc.
4. **The schema evolves deliberately.** Change this file when structure needs to change. Don't let conventions drift silently.

## Folder Structure

| Folder | Purpose | Naming |
|--------|---------|--------|
| `inbox/` | Quick capture, unsorted | `YYYY-MM-DD.md` (one per day, append-only) |
| `daily/` | Daily task list | `YYYY-MM-DD.md` |
| `daily/archive/` | Completed daily files | Same, status: done |
| `goals/` | Goal hierarchy | `_index.md` + `<slug>.md` |
| `projects/` | Project overviews | `<project-slug>.md` |
| `notes/` | General reference notes | Descriptive slugs |
| `personal/journal/` | Reflections, freeform | `YYYY-MM-DD.md` |
| `personal/people/` | Person pages | `firstname-lastname.md` |
| `sources/` | Raw inputs (PDFs, clippings) | Original filenames |

## Daily File Format

```markdown
---
date: YYYY-MM-DD
status: active
---
# YYYY-MM-DD (Day of Week)

## Focus
- [ ] High-priority item for today

## Carried Forward
- [ ] Item that wasn't completed (from YYYY-MM-DD)

## Notes
- Anything that came up during the day
```

### Daily Todo Rules

- **Carry forward from yesterday only** — never scan the full archive; anything further back is already in yesterday's carried-forward list.
- **Preserve the original `(from DATE)`** — do not update the date each time an item rolls over. The date shows how long something has been open.
- **Never carry forward completed items** — if an item is `[x]` in any archive file, it's done.
- When a todo is completed through your work, mark it `[x]` in the daily file immediately.

### Backlog (`daily/backlog.md`)

A persistent file for near-term items without a specific date. Pull items into dated daily files when the time is right. Not for long-term goals (those go in `goals/`).

### End-of-Day Processing

1. Check off completed items
2. Move incomplete items to `## Carried Forward`
3. Set `status: done` in frontmatter
4. Move file to `daily/archive/`
5. Create next day's file with carried-forward items

## Frontmatter Template

```yaml
---
title: Page Title
created: YYYY-MM-DD
updated: YYYY-MM-DD
tags: [relevant, tags]
---
```

Additional fields per folder:
- `daily/`: `date`, `status` (active/done)
- `goals/`: `type` (north-star/annual/quarterly), `horizon`, `status`
- `projects/`: `status`, `started`
- `personal/people/`: `name`, `met`, `relation`

## Proactive Awareness

At session start, read `daily/` to find today's active file. Be aware of:
- **Open todos** — if the user's current task relates to a listed todo, mention it.
- **Deadlines** — items tagged `⚠️ due:` in `daily/backlog.md` should be flagged if approaching.
- **Carried items** — if something has been open for many days, surface it gently.

Don't dump the full list unprompted. Only surface items when relevant to what the user is working on.

## Capturing Deferred Ideas

When the user defers an idea ("park it", "later", "could be cool if", "not now but"), save it to the wiki before moving on. Chat is ephemeral; the wiki persists.

- If `projects/<name>.md` exists, add a "Backburner" section
- Otherwise append to `projects/_ideas.md`

## Wikilinks

Use Obsidian-style `[[wikilinks]]` for cross-references:
- `[[projects/my-project]]`
- `[[personal/people/jane-doe]]`
- `[[goals/financial-independence]]`

## Goal Hierarchy

Three horizons:
- **north-star**: Life-level direction (1-3 of these)
- **annual**: Year-level objectives
- **quarterly**: 90-day targets linked to annual goals

`goals/_index.md` is the master tree. Individual goal pages track progress and linked todos.
