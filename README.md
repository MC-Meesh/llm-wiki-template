# llm-wiki-template

Starter schema for [llm-wiki](https://github.com/MC-Meesh/llm-wiki) — a self-hosted AI-managed personal wiki.

## Getting Started

Click **Use this template** on GitHub to create your own wiki repo, then follow the [llm-wiki setup guide](https://github.com/MC-Meesh/llm-wiki#setup).

## Structure

```
wiki/
├── CLAUDE.md              # AI instructions — read this first
├── daily/                # Daily task lists
│   ├── YYYY-MM-DD.md
│   ├── backlog.md        # Undated near-term items
│   └── archive/          # Completed daily files
├── goals/                # Goal hierarchy (north-star → annual → quarterly)
├── projects/             # Project overviews and notes
├── notes/                # General reference notes
├── inbox/                # Quick capture, triaged later
├── personal/
│   ├── journal/          # Freeform reflections
│   └── people/           # Person pages (CRM-lite)
└── sources/              # Raw inputs (PDFs, clippings)
```

## How It Works

`CLAUDE.md` is loaded as system context at the start of every AI session. It tells the assistant:
- What each folder is for
- How to format daily files
- How to carry forward incomplete todos
- When to proactively surface information

Your wiki grows with you. The AI writes to it, reads from it, and keeps it consistent across sessions — without you having to re-explain your life every time.

## Compatibility

Works with any LLM that accepts a system prompt. `CLAUDE.md` is provider-agnostic. Named `CLAUDE.md` by default; rename to `CLAUDE.md`, `SYSTEM.md`, etc. to match your tooling.
