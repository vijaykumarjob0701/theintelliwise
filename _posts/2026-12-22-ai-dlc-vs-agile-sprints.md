---
title: "Did AI Kill the Agile Sprint? AI-DLC, Bolts, and Spec-Driven Development Explained"
date: 2026-12-22 09:00:00 +0000
tags: [ai-dlc, agile, spec-driven-development, engineering-process, ai-coding, software-delivery, devops]
excerpt: "A choose-your-path guide to AI-DLC (AI-Driven Development Life Cycle), Bolts, Mob Elaboration, and Spec-Driven Development. What AI actually speeds up, where the bottleneck moves, and what to keep from Agile."
card_image: /assets/images/ai-dlc-vs-agile-sprints/01-sprint-vs-bolt-timeline.gif
permalink: /posts/ai-dlc-vs-agile-sprints/
---

<div class="callout">
<p><strong>How to use this post (Choose-Your-Path format)</strong></p>
<ul>
<li>This post uses a <strong>choose-your-path</strong> format. Jump straight to the track that fits your role today, or read top to bottom.</li>
<li><strong><a href="#track-1-new-to-ai-dlc">Track 1: New to AI-DLC</a></strong> explains the new terms in plain English: Bolt, Unit of Work, Mob Elaboration, Mob Construction, and Spec-Driven Development.</li>
<li><strong><a href="#track-2-working-developer-or-tech-lead">Track 2: Working Developer or Tech Lead</a></strong> looks at real industry data (Faros AI, DORA, METR), the three levels of Spec-Driven Development, and a worked example of building a feature with a Bolt.</li>
<li><strong><a href="#track-3-architect-or-engineering-lead">Track 3: Architect or Engineering Lead</a></strong> covers where AI-DLC breaks down in real companies (remote teams, legacy repos, review fatigue) and gives a practical hybrid checklist.</li>
<li>Every claim in this post was checked against primary sources: the <a href="https://aws.amazon.com/blogs/devops/ai-driven-development-life-cycle/" target="_blank" rel="noopener">AWS AI-DLC announcement</a> (July 2025), AWS's <a href="https://aws.amazon.com/blogs/devops/open-sourcing-adaptive-workflows-for-ai-driven-development-life-cycle-ai-dlc/" target="_blank" rel="noopener">adaptive AI-DLC workflows post</a> (November 2025), Birgitta Boeckeler's <a href="https://www.martinfowler.com/articles/exploring-gen-ai/sdd-3-tools.html" target="_blank" rel="noopener">Spec-Driven Development analysis on martinfowler.com</a>, the <a href="https://cloud.google.com/blog/products/ai-machine-learning/announcing-the-2025-dora-report" target="_blank" rel="noopener">2025 DORA Report</a>, the <a href="https://www.faros.ai/blog/ai-software-engineering" target="_blank" rel="noopener">Faros AI Productivity Paradox Report</a> (July 2025), and <a href="https://metr.org/blog/2026-02-24-uplift-update/" target="_blank" rel="noopener">METR's 2025 and 2026 developer productivity studies</a>.</li>
</ul>
</div>

---

## The short answer first

You will often hear a loud claim in software circles right now: "AI killed the Agile Sprint. When AI writes a feature in two hours, a two-week sprint makes no sense."

The honest answer is more practical than that.

- **Did AI kill the two-week sprint?** No. AI made *writing code* much faster, so long, ceremony-heavy sprints feel heavier than before. But shipping software is not only typing code. Review, testing, product clarity, and release coordination still take real human time.
- **What is AI-DLC?** It stands for **AI-Driven Development Life Cycle**, a methodology published by AWS in July 2025. Its core rule is simple: **AI proposes and builds; humans validate and decide.**
- **What should most teams do?** Do not throw away Agile overnight and rename every meeting. Steal the best parts of AI-DLC (clear specs before coding, smaller work slices, strict human decision gates) and fix your downstream bottlenecks first.

![Agile 2-week Sprint compared side-by-side with an AI-DLC Bolt]({{ '/assets/images/ai-dlc-vs-agile-sprints/01-sprint-vs-bolt-timeline.gif' | relative_url }})

### Colour key used in this post

- <span style="background:#dbeafe;color:#1e40af;font-weight:600;padding:1px 7px;border-radius:4px">Agile / Sprint</span>: traditional time-boxed Scrum or Agile practices.
- <span style="background:#ede9fe;color:#6d28d9;font-weight:600;padding:1px 7px;border-radius:4px">AI-DLC / Bolt</span>: AI-led planning, drafting, or code generation steps.
- <span style="background:#d4f0e4;color:#0d7a45;font-weight:600;padding:1px 7px;border-radius:4px">Human Gate</span>: explicit validation, approval, or automated CI check before moving on.
- <span style="background:#cffafe;color:#0e7490;font-weight:600;padding:1px 7px;border-radius:4px">Spec / Artifact</span>: persistent requirements, plans, or shipped Units saved in the repo.
- <span style="background:#ffedd5;color:#c2410c;font-weight:600;padding:1px 7px;border-radius:4px">Bottleneck / Risk</span>: where speed breaks down (review queues, bugs, spec drift, stability drops).

---

## Pick your track

| Your situation | Start here | What you will get |
|---|---|---|
| You keep hearing "AI-DLC", "Bolt", "Mob Elaboration", and "SDD" and want a clean map | [Track 1: New to AI-DLC](#track-1-new-to-ai-dlc) | Exact Agile-to-AI-DLC translation table and the 3-phase flow |
| You write code with AI tools daily and want to know if Bolts and SDD actually help | [Track 2: Working Developer or Tech Lead](#track-2-working-developer-or-tech-lead) | Industry data on bottlenecks, 3 levels of SDD, and a worked feature example |
| You lead a team or own a messy legacy codebase and need to decide what to adopt | [Track 3: Architect or Engineering Lead](#track-3-architect-or-engineering-lead) | Where AI-DLC fails in practice, decision flowchart, and a safe hybrid plan |

---

<a id="track-1-new-to-ai-dlc"></a>
## Track 1: New to AI-DLC

If you already know Scrum or Kanban, you are 80% of the way to understanding AI-DLC. AWS introduced AI-DLC in <a href="https://aws.amazon.com/blogs/devops/ai-driven-development-life-cycle/" target="_blank" rel="noopener">July 2025</a> because bolting AI autocomplete onto old two-week rituals left teams with two bad extremes:

1. **AI-assisted coding only:** developers use autocomplete inside old sprint ceremonies, so overall delivery barely moves.
2. **Fully autonomous "vibe coding":** teams let AI generate huge chunks of code without clear specs or checkpoints, so quality and architecture drift fast.

AI-DLC sits in the middle. AI drives the heavy drafting in every stage, asks clarifying questions, and waits at a <span style="background:#d4f0e4;color:#0d7a45;font-weight:600;padding:1px 7px;border-radius:4px">Human Gate</span> before moving forward.

### Agile terms vs AI-DLC terms

| <span style="background:#dbeafe;color:#1e40af;font-weight:600;padding:1px 7px;border-radius:4px">Traditional Agile</span> | <span style="background:#ede9fe;color:#6d28d9;font-weight:600;padding:1px 7px;border-radius:4px">AI-DLC</span> | Plain-English difference |
|---|---|---|
| **Sprint** (1 to 2 weeks) | **Bolt** (hours to a few days) | Shorter, focused build cycle for one clear slice of work. |
| **Epic** | **Unit of Work** (or Unit) | A cohesive, independently buildable piece of a business goal. |
| **Sprint Planning** | **Mob Elaboration** | Instead of humans writing tickets from scratch, AI drafts requirements, stories, and Units from a business goal, and the whole team validates them together in one session. |
| **Daily Standup** | **Mob Construction** | Instead of "what did you do yesterday?", devs and architects review AI-proposed designs, code, and tests in live collaborative sessions. |
| **Jira tickets / Wiki docs** | **Persistent Repo Specs** | Plans, requirements, and architecture decisions live as markdown files inside the repository so AI keeps context across sessions. |

### The three phases of AI-DLC

```mermaid
flowchart LR
  Intent[Business Goal] --> Inc[1. Inception: Mob Elaboration]
  Inc --> Gate1{Human Gate: Spec & Units OK?}
  Gate1 -->|Clarify| Inc
  Gate1 -->|Approved| Spec[(Persistent Repo Specs)]
  Spec --> Con[2. Construction: Mob Construction]
  Con --> Gate2{Human + CI Gate: Design, Code & Tests OK?}
  Gate2 -->|Fix| Con
  Gate2 -->|Approved| Ops[3. Operations: IaC & Deploy]
  Ops --> Live[Shipped Unit & Feedback]
  classDef blue fill:#dbeafe,stroke:#1e40af,color:#1e40af
  classDef purple fill:#ede9fe,stroke:#6d28d9,color:#6d28d9
  classDef green fill:#d4f0e4,stroke:#0d7a45,color:#0d7a45
  classDef teal fill:#cffafe,stroke:#0e7490,color:#0e7490
  class Intent blue
  class Inc,Con,Ops purple
  class Gate1,Gate2 green
  class Spec,Live teal
```

1. **Inception (Mob Elaboration):** You feed a business goal to the AI. The AI breaks it into requirements, user stories, and Units of Work, and asks questions where the goal is vague. The team answers those questions live and approves the spec.
2. **Construction (Mob Construction):** Using the approved spec, the AI proposes a logical architecture, domain model, code, and tests. Developers steer technical choices, catch edge cases, and verify the diff.
3. **Operations:** Using the same repo context, the AI drafts infrastructure-as-code changes, deployment steps, and monitoring checks, again with human approval before rollout.

### Where Spec-Driven Development (SDD) fits in

AI can only build what you clearly describe. If you give a coding agent a two-line prompt like "add subscription pausing", it will guess ten details and probably get three of them wrong.

**Spec-Driven Development (SDD)** fixes that by turning the workflow into three explicit steps:

- **Specification:** what the system must do, edge cases, and non-goals.
- **Plan:** which files, APIs, database tables, and tests will change.
- **Tasks / Action:** small, verifiable coding steps that trace back to the spec.

Tools like AWS Kiro and GitHub's `spec-kit` follow this pattern. They do not magically make AI smarter. They force humans to think clearly *before* the AI generates 1,000 lines of code.

---

<a id="track-2-working-developer-or-tech-lead"></a>
## Track 2: Working Developer or Tech Lead

Now let us drop the marketing pitch and look at what real engineering teams actually see when they add AI coding tools.

### Why speeding up coding does not automatically kill the sprint

In July 2025, <a href="https://www.faros.ai/blog/ai-software-engineering" target="_blank" rel="noopener">Faros AI published telemetry</a> from **over 10,000 developers across 1,255 teams**. Their findings explain why simply shortening a sprint to a two-hour Bolt can backfire:

| Metric on high-AI-adoption teams (Faros AI, 2025) | Change observed | What it means on the ground |
|---|---|---|
| Tasks completed | **+21%** | Individual output goes up. |
| Pull requests merged | **+98%** | Nearly twice as many PRs hit the repo. |
| Average PR size | **+154%** | Diffs are much bigger and harder to read. |
| PR review time | **+91%** | <span style="background:#ffedd5;color:#c2410c;font-weight:600;padding:1px 7px;border-radius:4px">Bottleneck</span> moves straight to human reviewers. |
| Bugs per developer | **+9%** | Larger AI diffs sneak more defects past tired reviewers. |
| Company-level DORA / delivery KPIs | **No clear gain** | Downstream bottlenecks eat the individual coding speedup. |

Two other major studies back up the same reality:

- **<a href="https://cloud.google.com/blog/products/ai-machine-learning/announcing-the-2025-dora-report" target="_blank" rel="noopener">2025 DORA Report</a>** (nearly 5,000 tech professionals): 90% use AI at work and over 80% feel more productive, yet **30% report little or no trust** in AI-generated code. AI adoption showed a positive link with delivery throughput, but **still showed a negative link with software delivery stability**. DORA's main conclusion is blunt: AI does not fix a weak workflow. It amplifies whatever workflow you already have.
- **<a href="https://metr.org/blog/2025-07-10-early-2025-ai-experienced-os-dev-study/" target="_blank" rel="noopener">METR's randomized controlled trials</a>:** In July 2025, experienced open-source developers working on mature repos (averaging 1M+ lines of code) were actually **19% slower** with early-2025 AI tools. In <a href="https://metr.org/blog/2026-02-24-uplift-update/" target="_blank" rel="noopener">February 2026, METR updated this finding</a>: newer late-2025 and early-2026 models flipped to a modest speedup (roughly 4% to 20%, which METR notes is likely underestimated due to selection effects). The lesson for working devs is clear: greenfield CRUD apps fly with AI, while messy, mature codebases still take careful human verification.

![Pipeline showing how AI moves the bottleneck from writing code to PR review unless Units stay small and CI gates are enforced]({{ '/assets/images/ai-dlc-vs-agile-sprints/02-where-the-bottleneck-moves.gif' | relative_url }})

If your reviewers are already drowning in huge PRs, you will hit approval fatigue fast. We covered how human sign-offs fail under load in <a href="https://blogs.theintelliwise.com/posts/human-in-the-loop-approval-fatigue/" target="_blank" rel="noopener">The Human in the Loop Can Get Tired</a>.

### Not all Spec-Driven Development is the same

In her <a href="https://www.martinfowler.com/articles/exploring-gen-ai/sdd-3-tools.html" target="_blank" rel="noopener">hands-on review on martinfowler.com</a>, Birgitta Boeckeler broke Spec-Driven Development into **three distinct levels**. Most teams mix these up and end up frustrated.

![Three levels of Spec-Driven Development: Spec-first, Spec-anchored, and Spec-as-source]({{ '/assets/images/ai-dlc-vs-agile-sprints/03-three-levels-of-sdd.gif' | relative_url }})

| SDD Level | How it works | Good fit for | Real downside |
|---|---|---|---|
| **1. Spec-first** | Write a clean spec for one task, let AI generate code and tests, then maintain the code normally. | Most product teams today (how AWS Kiro and GitHub `spec-kit` are mostly used). | The spec ages out after the task ships unless you accept it is a one-time artifact. |
| **2. Spec-anchored** | Keep the spec in the repo and update both spec and code on every future change. | Core public APIs, billing rules, regulated features where traceability matters. | Maintenance tax. Every small hotfix requires updating markdown too, or spec and code drift apart. |
| **3. Spec-as-source** | Humans only edit the spec. AI regenerates all code from scratch whenever the spec changes. | Small, tightly scoped generators or experiments. | Boeckeler compares this to Model-Driven Development (MDD) from the 2000s, now mixed with LLM non-determinism. Hard to trust on large repos. |

She also raises a sharp warning for developers: some SDD toolchains generate five or six markdown files (requirements, plan, checklists, constitution, research notes, tasks) for a tiny change. Reviewing 800 lines of AI-generated markdown before reviewing 150 lines of AI-generated code can make work *slower*, not faster.

### Worked example: Adding "Pause Subscription" to a billing service

Here is a toy example to show how a **Level 1 Spec-first Bolt** looks in practice versus a vague prompt or a heavy two-week sprint.

**The business goal:** Let annual customers pause their plan once per year for 30 days without losing saved data.

**Step 1: Short spec in `specs/pause-subscription.md` (30 minutes, human + AI)**

```markdown
# Unit: Pause Annual Subscription

## Rules
- Only active annual plans can pause. Monthly plans return HTTP 400.
- Max 1 pause per rolling 12 months. Second attempt returns HTTP 409.
- Pause duration is fixed at 30 days. Next billing date shifts by +30 days.
- Saved user data stays readable; write actions return HTTP 403 while paused.

## Out of scope
- Partial refunds, custom pause lengths, admin override UI.

## Verification (must pass in CI)
- Unit tests for monthly rejection, duplicate pause rejection, and +30 day shift.
- Integration test against Stripe webhook mock for subscription.updated.
```

**Step 2: Human Spec Gate (10 minutes)**
A product manager or senior dev catches one missing edge case right here: *"What if the customer already has an unpaid invoice?"* You add one line (`Unpaid status returns HTTP 402`) before a single line of code is generated. Fixing that in markdown takes 30 seconds. Fixing it after a PR is open takes an hour.

**Step 3: Small Bolt construction (2 to 4 hours)**
The AI generates the migration, endpoint, and tests. Because the spec has explicit "Out of scope" rules and required CI tests, the PR stays around 220 lines instead of 900 lines of speculative code.

**Step 4: Code + Automated CI Gate (30 minutes)**
CI runs type checks, linter, and the integration tests. The human reviewer checks business logic and security, not formatting. The Unit ships the same afternoon instead of waiting for Day 10 of a sprint.

---

<a id="track-3-architect-or-engineering-lead"></a>
## Track 3: Architect or Engineering Lead

If you manage a team of 8 to 50 engineers, you already know that methodologies look clean in slide decks and messy in real orgs. Even AWS acknowledged this four months after launching AI-DLC: in their <a href="https://aws.amazon.com/blogs/devops/open-sourcing-adaptive-workflows-for-ai-driven-development-life-cycle-ai-dlc/" target="_blank" rel="noopener">November 2025 adaptive workflows post</a>, they warned against **one-size-fits-all workflows**, **rigid stage depth**, and **tools that over-automate** and push humans out of oversight.

### Five places where pure AI-DLC breaks down

| Failure mode | Why it happens in real companies | Practical fix |
|---|---|---|
| **1. Distributed time zones** | Mob Elaboration and Mob Construction assume everyone can sit in a live room together. Across Dublin, Bangalore, and San Francisco, daily mob sessions wreck calendars. | Run **async spec review** with a 24-hour comment window for normal Units; save live mob sessions only for high-risk or cross-team designs. |
| **2. Legacy brownfield repos** | In a 10-year-old monolith with hidden coupling and thin tests, AI cannot safely "build a Unit in two hours". | Invest in test harnesses and modular boundaries first. See <a href="https://blogs.theintelliwise.com/posts/ai-harness-engineering/" target="_blank" rel="noopener">AI Harness Engineering</a>. |
| **3. Prose-only gates** | Approving a markdown document does not guarantee the AI followed it when writing code. | Back every human gate with **code-enforced gates**: types, schema validation, contract tests, and <a href="https://blogs.theintelliwise.com/posts/ai-agent-evals-golden-examples-grader/" target="_blank" rel="noopener">automated evals</a>. |
| **4. Over-engineered spec ceremony** | Running full multi-file SDD workflows for a 15-line bug fix wastes hours and frustrates senior devs. | Match ceremony to risk: zero spec file for trivial fixes, 1-page Spec-first for normal features, Spec-anchored only for core APIs. |
| **5. External release cadence** | Marketing launches, mobile App Store reviews, enterprise change freezes, and compliance sign-offs do not run on two-hour Bolts. | Separate **engineering Bolt cadence** (merge small Units behind feature flags daily) from **business release cadence** (flip flags on a weekly or bi-weekly schedule). |

### Decision flowchart: Sprint, Bolt, or Hybrid?

```mermaid
flowchart TD
  Start[Evaluating team workflow for AI coding] --> Q1{Are automated tests and CI fast and reliable?}
  Q1 -->|No| FixCI[Keep current cadence first. Fix CI, tests, and PR size limits before shrinking cycles.]
  Q1 -->|Yes| Q2{Is the team co-located or in overlapping hours?}
  Q2 -->|No, distributed| HybridAsync[Hybrid: Keep 1-2 week planning horizon, ship daily Spec-first Units with async PR gates]
  Q2 -->|Yes| Q3{Mostly greenfield or well-modularized services?}
  Q3 -->|Yes| Bolts[Adopt AI-DLC Bolts: Mob Elaboration + 1-page Spec Gate + small daily Units]
  Q3 -->|No, heavy legacy or strict compliance| HybridFlag[Hybrid: Spec-first Units behind feature flags + scheduled compliance/release windows]
  classDef orange fill:#ffedd5,stroke:#c2410c,color:#c2410c
  classDef purple fill:#ede9fe,stroke:#6d28d9,color:#6d28d9
  classDef teal fill:#cffafe,stroke:#0e7490,color:#0e7490
  classDef blue fill:#dbeafe,stroke:#1e40af,color:#1e40af
  class Start blue
  class FixCI orange
  class Bolts purple
  class HybridAsync,HybridFlag teal
```

### A safe 30-day hybrid plan (steal the good parts)

You do not need to rebrand your Jira board from "Sprint" to "Bolt" on Monday morning. Try these four changes over one month instead:

1. **Require a 1-page spec before AI coding on medium+ features.** Include rules, edge cases, explicit out-of-scope items, and the exact tests that must pass.
2. **Cap PR size, even when AI wrote the code.** Faros AI's data (+154% PR size, +91% review time) is a warning sign. Split work into small Units that take under 20 minutes to review.
3. **Replace status standups with blocker/spec reviews.** If Jira and GitHub already show what everyone did yesterday, spend those 15 minutes reviewing one tricky spec or architecture decision together.
4. **Measure lead time and change failure rate, not lines of code.** If PR volume doubles while bugs and rollback rates climb, your Bolts are moving too fast for your guardrails.

---

## Summary across all three tracks

- **Agile Sprints are not dead, but coding-bound sprints are outdated.** When code generation shrinks from days to hours, two-week batching hides review queues and delays feedback.
- **AI-DLC gives a useful mental model:** AI drafts requirements, designs, code, and tests; humans own decisions at explicit gates.
- **Data shows the bottleneck moved to review and stability.** Faros AI (2025) found +91% PR review time and +154% PR size on high-AI teams; DORA (2025) found AI still correlates with lower stability when testing and platform foundations are weak.
- **Start with Level 1 Spec-first, not heavy ceremony.** A clear 1-page spec plus automated CI gates beats both unstructured vibe coding and bloated 10-file spec templates.

---

## Sources and further reading

- <a href="https://aws.amazon.com/blogs/devops/ai-driven-development-life-cycle/" target="_blank" rel="noopener">AI-Driven Development Life Cycle: Reimagining Software Engineering</a>, Raja SP, AWS DevOps & Developer Productivity Blog (31 July 2025).
- <a href="https://aws.amazon.com/blogs/devops/open-sourcing-adaptive-workflows-for-ai-driven-development-life-cycle-ai-dlc/" target="_blank" rel="noopener">Open-Sourcing Adaptive Workflows for AI-Driven Development Life Cycle (AI-DLC)</a>, Will Matos, Raj Jain, Siddhesh Jog, and Raja SP, AWS DevOps Blog (29 November 2025).
- <a href="https://www.martinfowler.com/articles/exploring-gen-ai/sdd-3-tools.html" target="_blank" rel="noopener">Understanding Spec-Driven-Development: Kiro, spec-kit, and Tessl</a>, Birgitta Boeckeler on martinfowler.com.
- <a href="https://cloud.google.com/blog/products/ai-machine-learning/announcing-the-2025-dora-report" target="_blank" rel="noopener">Announcing the 2025 DORA Report: State of AI-Assisted Software Development</a>, Nathen Harvey and Derek DeBellis, Google Cloud Blog (23 September 2025).
- <a href="https://www.faros.ai/blog/ai-software-engineering" target="_blank" rel="noopener">The AI Productivity Paradox Research Report 2025</a>, Faros Research (23 July 2025).
- <a href="https://metr.org/blog/2025-07-10-early-2025-ai-experienced-os-dev-study/" target="_blank" rel="noopener">Measuring the Impact of Early-2025 AI on Experienced Open-Source Developer Productivity</a> (10 July 2025) and <a href="https://metr.org/blog/2026-02-24-uplift-update/" target="_blank" rel="noopener">February 2026 Experiment Design & Uplift Update</a>, METR.
