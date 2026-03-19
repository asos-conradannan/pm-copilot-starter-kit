# Build Your Context File Using Copilot
### Copy-paste prompts to fill in `1-permanent-context.md` section by section

Don't fill it in from scratch. Use Copilot to do the heavy lifting — then edit what it gets wrong.

The pattern is the same for every section:
**Give Copilot what you already know → ask it to format it → review and correct.**

---

## Prompt 1 — Your Product Area

Use this to get your "What I own" and "core problem" sections written fast.

```
I'm a Product Manager at ASOS. I own [describe your product area in one sentence —
e.g. "the returns experience on the product detail page for the iOS app"].

Write me two things:
1. A one-sentence description of what I own (product scope)
2. A 2-sentence description of the core problem my team solves —
   written from the perspective of both the customer and the business

Be specific to ASOS as a fashion retailer. Use plain language, not corporate speak.
```

---

## Prompt 2 — Your Key Metrics

Use this if you know your metrics but aren't sure how to describe them clearly.

```
I'm a PM at ASOS. My primary success metric is [metric name — e.g. "14-day unit return rate"].

Help me write a clear one-line definition of this metric that would make sense to:
- A new engineer joining my team
- A senior stakeholder who doesn't know the details

Also suggest 2 sensible secondary metrics and 1 guardrail metric for a PM working
in [your product area] at a large fashion e-commerce company.
```

---

## Prompt 3 — Your Stakeholders

Use this to get the stakeholder table populated. Paste in names and roles — Copilot fills in the "what they care about" column.

```
I'm a PM at ASOS. Here are my key stakeholders:

- [Name], [Role] — e.g. "Sarah, VP Digital Product"
- [Name], [Role]
- [Name], [Role]

For each person, based on their role at a large UK fashion retailer, write a short
description (one line) of what they are most likely to care about when I'm presenting
product work to them.

Format it as a markdown table with columns: Name | Role | What they care about
```

---

## Prompt 4 — Your Terminology

Use this to capture domain-specific terms in a way that's useful for AI context.

```
I work in [your product area] at ASOS. Here are some terms that are specific to
my domain that I want to define clearly for an AI assistant:

[List your terms — e.g. "Return Rate, MDE, SRM, Optimizely, feature flag, variant, holdout"]

For each term, write a one-sentence definition that:
- Is accurate for ASOS's context (UK fashion e-commerce)
- Avoids jargon where possible
- Includes how it's used in my day-to-day work

Format as a markdown table: Term | Definition
```

---

## Prompt 5 — Your Priorities

Use this to turn a messy brain dump into a clean, structured priorities list.

```
Here are the things I'm currently working on — help me turn these into 3 clear,
specific priority statements:

[Paste in your current initiatives, sprint goals, or just a brain dump of what's
on your plate right now]

Each priority should:
- Start with a strong verb (Launch, Deliver, Resolve, Define)
- Include the outcome we're driving toward, not just the activity
- Be one sentence

I'll use these as the "Current Top Priorities" section in my AI context file.
```

---

## Prompt 6 — Your Working Preferences

Use this to tell Copilot how you like to work — so it adjusts its outputs to your style.

```
Based on what you know about me from this conversation, write a short set of
"working preferences" for my AI context file.

These should tell an AI assistant:
- What kind of outputs I prefer (tone, length, format)
- What I don't want (over-explanation, generic advice, excessive caveats)
- Any ASOS-specific context it should always assume

Keep it to 5-6 bullet points. Plain, direct language.
```

---

## Putting It Together

Once you've run through the prompts, paste the outputs into the right sections of `1-permanent-context.md`.

Then do a quick review — ask Copilot to check it:

```
Here is my completed PM context file:

[paste the full contents]

Review this and tell me:
1. Anything that's vague or could be more specific
2. Any section that looks incomplete
3. Whether this gives an AI assistant enough context to produce
   useful PM outputs without further explanation
```

Then copy the final version into `.github/copilot-instructions.md`. Done.

---

## For Your Project Context File (`2-project-[name].md`)

Same approach. One prompt to bootstrap the whole file:

```
I'm a PM at ASOS working on [project name]. Here's what I know about it:

[Paste in whatever you have — a Confluence page, a brief, a few bullet points,
even a rough description. Doesn't matter how messy.]

Using this, fill in the following sections for my project context file:
- One-liner description
- The problem we're solving (2-3 sentences)
- Goals and success metrics (as a table: Metric | Baseline | Target | How Measured)
- Current status (1 paragraph — where we are, what's in flight, next milestone)
- Key constraints and decisions made so far (as a table)
- Open questions (as a checklist)

Be specific. Use the information I've given you. Where you don't have information,
mark it as [TBC] so I know what to fill in.
```

---

## What This Unlocks — Use Cases That Weren't Possible Before

Once your context system is in place, a whole category of PM work shifts from "effort" to "instant." These aren't theoretical — they're use cases that become genuinely fast only when the AI already knows your product.

---

### Instant Situational Awareness

**Before**: Writing a status update meant re-reading notes, checking the board, drafting from scratch.

**After**:
```
#file:2-project-returns-summaries.md
Write a 3-bullet status update for my manager. Focus on progress, blockers, and next milestone.
```
Output in 10 seconds. You edit, not write.

---

### Stakeholder Communication That Matches the Room

**Before**: Every exec update required manually calibrating tone, framing, and level of detail.

**After**: Because your context file includes who your stakeholders are and what they care about, Copilot can tailor output without being told:
```
Draft a Slack message to [VP name] about a 2-week delay to the experiment launch.
Frame it around business impact, not technical reasons.
```
It knows who that person is and what framing lands with them.

---

### Hypothesis and Experiment Design in Minutes

**Before**: Writing a well-formed experiment hypothesis required pulling together metric definitions, baseline data, and ASOS format conventions — mentally or from scattered docs.

**After**:
```
#file:2-project-returns-summaries.md
Write the hypothesis for a follow-up experiment if Phase 1 shows a 2% return rate reduction.
Use the ASOS If/Then/Because format. Reference the same primary metric.
```
Copilot knows your metric, your baseline, and your format. You get a draft that's 80% there.

---

### Sprint Planning That Starts With Context

**Before**: Kicking off sprint planning meant re-establishing what the team was working on and why.

**After**:
```
#file:2-project-returns-summaries.md
Based on the current status and open questions, suggest 5 sprint goals for the next 2 weeks.
Prioritise by business impact. Flag anything that needs a decision before work can start.
```
You walk into planning with a pre-shaped agenda, not a blank page.

---

### Onboarding New Team Members

**Before**: Getting a new engineer, analyst, or designer up to speed on your product area took days of meetings and reading.

**After**: Your `copilot-instructions.md` file becomes a living onboarding doc. Point new joiners at it — and at Copilot:
```
Read the context file and tell me: what is this product, what problem does it solve,
what are the key metrics, and what are we currently trying to achieve?
```
Copilot synthesises your context into an instant briefing. You refine it as you go.

---

### Decisions That Don't Lose Their History

**Before**: By the time you revisited a decision made 3 sprints ago, the rationale had evaporated.

**After**: Every significant decision gets added to the project context file when you make it. Next time you need to explain why you chose a particular approach:
```
#file:2-project-returns-summaries.md
Why did we choose iOS-only for Phase 1? Summarise the rationale in 2 sentences for a new stakeholder.
```
The decision and its rationale are retrievable instantly.

---

### Rapid First Drafts of Any PM Artefact

Once context is loaded, the gap between "thinking about a thing" and "having a draft" collapses:

| Artefact | Time without context | Time with context |
|----------|---------------------|-------------------|
| PRD section | 45–60 min | 5 min + review |
| Experiment hypothesis | 30 min | 2 min + review |
| Stakeholder update | 20 min | 1 min + review |
| Risk register | 60 min | 10 min + review |
| Sprint goal shortlist | 20 min | 2 min + review |

The bottleneck shifts from *writing* to *judgement* — which is where your time should be.

---

### The Compounding Effect

Each session, your context gets sharper. Each project file captures more decisions. Each correction you make teaches you what to put in the context next time.

Six months in, you're not using AI occasionally — you have a system that knows your product as well as you do and is available in every conversation.

That's the AI PM competency you're building today.

---

*AI PM Working Group · Session 1 · March 2026*
