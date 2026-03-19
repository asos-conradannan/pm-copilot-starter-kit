# Your First AI PM Competency Artifact
### Setting up `copilot-instructions.md`

This file is where your context system starts. Five minutes. Done once. Copilot reads it automatically in every conversation from this point forward.

---

## What You're Building

| File | What it is | How Copilot uses it |
|------|-----------|---------------------|
| `.github/copilot-instructions.md` | Your permanent context — role, team, product, metrics, terminology | Auto-loaded in every Copilot Chat session |
| `2-project-[name].md` | One active initiative — goals, status, constraints, decisions | Attached manually with `#file` when you're working on it |

---

## Step 1 — Create Your Instructions File (once)

1. In any project folder you already work in, create: **`.github/copilot-instructions.md`**
2. Open `1-permanent-context.md` from this folder
3. Fill it in with your details, then paste the contents into your new instructions file
4. Save it — Copilot now has your permanent context in every conversation

> Keep it focused on what's always true about you and your work. No project-specific detail here.

---

## Step 2 — Create a Project Context File (one per initiative)

Copy `2-project-context.md` for each active project. One file per initiative.

```
my-pm-context/
├── .github/
│   └── copilot-instructions.md         ← permanent context, auto-loaded
├── 2-project-returns-summaries.md      ← attach with #file when working on this
├── 2-project-size-nudges.md
└── archive/
    └── 2-project-fit-ai-phase1.md      ← move here when shipped or paused
```

Archive a project file when it ships or pauses. Start a new one when a new initiative begins.

---

## Step 3 — Use It

Your permanent context loads automatically. For project context, attach it explicitly:

```
#file:2-project-returns-summaries.md
Write the hypothesis for the next phase of this experiment.
```

```
#file:2-project-returns-summaries.md
Draft a 3-bullet status update for my manager on where this stands.
```

```
#file:2-project-size-nudges.md
What are the biggest risks I should flag before we go into sprint planning?
```

---

## VS Code Quick Reference

| What | How | Best PM use |
|------|-----|-------------|
| Attach a file | `#file:filename.md` | Load project context into any conversation |
| Read open tab | `#editor` | Quickly include whatever you're looking at |
| Search codebase | `@workspace` | "Based on my context files, what open questions do I have?" |
| Explain anything | `/explain` | Paste a Databricks query or Optimizely config — get plain English back |

---

## Keeping It Current

**`copilot-instructions.md`** — update quarterly, or when your role, team, or priorities change.

**`2-project-[name].md`** — update after every significant decision, milestone, or constraint change. Treat it as a living document.

**Rule of thumb**: If you find yourself re-explaining something to Copilot that you've explained before, add it to the right file.

---

## Why This Matters Beyond the Tool

Your `copilot-instructions.md` is not just a config file. It's a record of how you think about your product — your metrics, your stakeholders, your priorities, your terminology.

The act of writing it forces clarity. PMs who build this artifact tend to prompt better, communicate more precisely, and onboard new team members faster.

This is your first core AI PM competency. The rest of the stack builds from here.

---

*AI PM Working Group · Session 1 · March 2026*
