# PM Copilot Starter Kit

Templates and prompts to set up a GitHub Copilot context system for Product Managers. Built for PMs who want AI that already knows their product, team, and priorities — without re-explaining every conversation.

## Quick Start

1. **Create your permanent context** — Copy `1-permanent-context.md` into `.github/copilot-instructions.md` in any project folder. Fill it in with your details. Copilot reads this automatically in every conversation.

2. **Create a project context file** — Copy `2-project-context.md` for each active initiative. Attach it in Copilot Chat with `#file:2-project-[name].md` when working on that project.

3. **Use the prompts to fill it in faster** — `3-build-with-copilot-prompts.md` has copy-paste prompts that use Copilot itself to draft each section. You review and correct — not write from scratch.

## What's Inside

| File | What it is |
|------|-----------|
| [0-how-to-use.md](0-how-to-use.md) | Full setup walkthrough with folder structure and VS Code tips |
| [1-permanent-context.md](1-permanent-context.md) | Template for your permanent PM context — role, team, metrics, stakeholders, terminology |
| [2-project-context.md](2-project-context.md) | Template for per-project context — goals, status, constraints, decisions, open questions |
| [3-build-with-copilot-prompts.md](3-build-with-copilot-prompts.md) | 6 copy-paste prompts to fill your context files using Copilot |

## Who This Is For

Product Managers who use VS Code and GitHub Copilot (or Copilot Chat) and want to stop re-explaining their product area in every conversation.

## Folder Structure

```
your-pm-workspace/
├── .github/
│   └── copilot-instructions.md         ← permanent context (auto-loaded)
├── 2-project-returns-summaries.md      ← attach with #file when needed
├── 2-project-size-nudges.md
└── archive/
    └── 2-project-fit-ai-phase1.md      ← move here when shipped
```

---

*AI PM Working Group · March 2026*
