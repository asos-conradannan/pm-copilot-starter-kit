# Project Context — [Project Name]
<!--
  INSTRUCTIONS: One file per active project/initiative.
  Keep this open alongside 1-permanent-context.md when working on this project.
  Reference it: "Using the project context in 2-project-context.md, help me..."
  Update it as the project evolves — decisions made, constraints changed, next steps.
-->

**Last Updated**: [YYYY-MM-DD]
**Status**: [e.g. Discovery | Experiment Design | Running | Analysing | Shipped | Paused]
**Owner**: [Your name]

---

## What This Is

**One-liner**: [e.g. "AI-generated return reason summaries on the PDP to help customers make better purchase decisions and reduce returns."]

**The problem we're solving**:
> [2-3 sentences. What's broken/missing? Who is affected? What's the cost of inaction?]
> E.g. "Customers can't easily understand why previous buyers returned a product. This leads to purchases that don't fit expectations, driving a 60%+ return rate on high-risk products. We believe surfacing this signal at the point of decision could reduce returns meaningfully."

**Who this is for**: [e.g. "ASOS customers browsing on iOS, particularly for fashion/fit-sensitive categories"]

---

## Goals & Success Metrics

| Metric | Baseline | Target | How Measured |
|--------|----------|--------|--------------|
| [e.g. 14-day unit return rate] | [e.g. 60%] | [e.g. 58.8% (2% relative)] | [e.g. Databricks, post-test] |
| [Secondary metric] | [Baseline] | [Target] | [Tool] |
| [Guardrail metric] | [Baseline] | [Must not drop below X] | [Tool] |

---

## Current Status

**Where we are now**:
[1 paragraph. What phase, what's done, what's in flight.]

**Last decision made**:
> [e.g. "Confirmed 50/50 split, UK-only, iOS app only, 500 pre-selected high-return products. Rationale: cleaner signal, manageable scope for Phase 1."]

**Next milestone**:
[e.g. "Engineering build complete by [date]. Experiment live by [date]. Read results [date]."]

---

## Key Constraints & Decisions

| Constraint / Decision | Detail | Rationale |
|----------------------|--------|-----------|
| [e.g. Platform: iOS only] | [iOS app, not web] | [Cleaner deployment, faster iteration] |
| [e.g. Market: UK only] | [UK customers only for Phase 1] | [Largest market, cleaner signal] |
| [e.g. Optimizely cannot measure return rate] | [Must join Optimizely + Databricks post-test] | [Optimizely only tracks on-session events] |
| [Constraint] | [Detail] | [Rationale] |

---

## Technical Context

**How it works (plain English)**:
[2-3 sentences. How does the feature/experiment actually work technically? What talks to what?]

**Key technical dependencies**:
- [e.g. Optimizely — feature flag controls who sees the variant]
- [e.g. Databricks — return rate data, joined post-experiment]
- [e.g. Azure AI Foundry — LLM generates the summaries]
- [Dependency — what it does in this project]

**Known technical risks**:
- [e.g. "Return data join latency — Optimizely export takes 48hrs"]
- [Risk]

---

## Stakeholder Map (Project-Specific)

| Name | Interest | What they need from me |
|------|----------|------------------------|
| [Name] | [e.g. Executive sponsor — wants to see business case proved] | [e.g. Clear metrics, regular updates] |
| [Name] | [e.g. Engineering — building the feature] | [e.g. Tight scope, no last-minute changes] |
| [Name] | [e.g. Analyst — owns data methodology] | [e.g. Upfront alignment on metrics definition] |

---

## Open Questions

- [ ] [e.g. "Do we run Phase 1b on web if Phase 1a succeeds?"]
- [ ] [e.g. "What's the threshold for 'success enough to scale'?"]
- [ ] [Question]

---

## Key Docs & Links

| Document | What it is | Link/Path |
|----------|------------|-----------|
| [e.g. Experiment Design] | [Full hypothesis, metrics, statistical design] | [Confluence link or file path] |
| [e.g. PRD / PRFAQ] | [Product requirements] | [Link] |
| [e.g. Figma designs] | [Visual designs, prototype] | [Link] |
| [e.g. Data methodology] | [How we measure return rate] | [Link] |
