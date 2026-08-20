---
name: ticket-implementation-kickoff
description: Turns a Jira ticket into an actionable implementation runbook by running analysis, then an implementation plan refined through a Q&A session, then a final digestible runbook with code snippets. Use whenever the user wants to kick off work on a ticket and get a step-by-step plan before writing real code.
---

# Purpose

Given a Jira ticket (key or link), produce three artifacts in sequence, each building on the
last, so a developer ends up with a single, easy-to-digest, step-by-step implementation
runbook with real code snippets — not just a restated ticket description.

Always store the artifacts under `Tickets/<ticket-number>/` in the current repo (create the
directory if it doesn't exist):

```
Tickets/<ticket-number>/analysis.md
Tickets/<ticket-number>/implementation-plan.md
Tickets/<ticket-number>/qa.md
Tickets/<ticket-number>/runbook.md
```

# The three steps (always run in this order, never skip or reorder)

## Step 1 — Analysis (`analysis.md`)

1. Fetch the ticket from Jira (summary, description, acceptance criteria, definition of done,
   comments). Quote/paraphrase the scope faithfully — don't invent requirements.
2. Identify every repo that is plausibly in scope. Don't limit yourself to the repo you're
   currently in — grep/search across all locally cloned repos under the user's repos root
   (e.g. `~/Razorshark/repos/` or wherever the user's workspace root is) for related
   terraform stacks, modules, IAM roles, existing partial implementations, docs/ADRs, etc.
   A ticket frequently touches 3-6 repos even if only one was open when the user asked.
3. For each repo touched, record concretely: what already exists (file paths, resource
   names, line numbers), what's missing, and what's only documented/planned but not built.
4. Produce a gap-summary table: requirement → status (✅ implemented / ⚠️ partial / ❌ missing)
   → where (file/repo reference).
5. End with a "bottom line" paragraph and a numbered "suggested next steps" list.

**Do not start writing code or Terraform in this step.** This is pure research and mapping of
current state vs. required state.

## Step 2 — Implementation plan + Q&A refinement (`implementation-plan.md` + `qa.md`)

1. From the analysis, draft `implementation-plan.md`: break the ticket into concrete work
   items, one row per item, mapped to the exact repo and file(s)/stack that will change,
   marked new / extend-existing / already-done. Call out explicitly any **blocking decisions**
   that need a human sign-off before code can be written (e.g. missing prerequisite
   infrastructure, ambiguous scope, unknown role ARNs, naming). Never guess an answer to a
   blocking decision — surface it as an open question instead.
2. Propose a suggested execution order (numbered checklist) and a verification/Definition-of-
   Done evidence-capture section (concrete commands, not vague "test it").
3. Actively look for problems in your own plan while drafting it — inconsistencies between
   what the ticket asks for literally and what's technically expressible (e.g. "deny any
   overwrite" vs. what a cloud provider's policy engine can actually distinguish), scope
   creep, hidden repo dependencies, naming assumptions. Do not silently paper over these —
   surface each one as a numbered question.
4. Write every such open question, plus any question you'd want answered before writing real
   code, into `qa.md` as a running Q&A log: `## Q<n>: <question>` followed by `**A:** <answer>`.
   - If you can answer a question yourself through more research (grepping another repo,
     reading a doc, fetching the live ticket state), do the research and write the answer
     immediately — don't leave it open if it's answerable from available context.
   - If a question genuinely requires a human decision (business/compliance tradeoff, a
     choice between two valid technical approaches, an unknown role/account that only the
     team would know), ask the user directly using the question tool (or leave it explicitly
     marked "open — needs team sign-off" in `qa.md` if not interactively available) rather than
     guessing.
   - Every time an answer changes the implementation plan, go back and correct
     `implementation-plan.md` in place (don't just note the discrepancy in `qa.md` and leave
     the plan stale) — cross-reference the correction back to the relevant `qa.md` question.
5. Repeat step 4 until there are no more open questions that block starting implementation, or
   until the user says to proceed with the remaining ones flagged as open/assumed.

**This step is iterative.** Don't treat it as "write once." The whole point is that the plan
gets refined by the Q&A pass, potentially more than once, before moving to Step 3.

## Step 3 — Runbook (`runbook.md`)

Only once Steps 1-2 have converged (no more blocking unknowns, or the user has explicitly
accepted the remaining open ones), produce a single, self-contained, developer-facing runbook
that consolidates the analysis + refined plan + Q&A into one linear document. This is the
artifact a developer actually works from — optimize for "easy to digest, step-by-step."

Structure to follow:

1. **TL;DR table** — one row per deliverable, with current status, so the reader gets the
   full picture in 10 seconds.
2. **Any remaining blocking/assumed decisions**, stated plainly, with the runbook's assumed
   answer clearly labeled as an assumption to flag back to the ticket reporter/team.
3. **Kick-off checklist** — anything to confirm/post as a ticket comment before starting.
4. **One section per repo/work item**, each containing:
   - The exact file path(s) to change.
   - Real, working code snippets pulled from (or precisely modeled on) the actual current
     file contents you found during analysis — never placeholder/hallucinated code. Read the
     real file first if you haven't already, then show the actual diff/before-after.
   - Inline `TODO` comments distinguishing "can implement now" from "blocked until X exists"
     wherever a work item depends on something not yet built — never silently skip a work item
     just because part of it (like acceptance testing) is blocked. Implementable-now work
     should still be written and merged now; only the parts that are genuinely impossible yet
     get deferred, and they must say so explicitly in the code comments, not just in prose.
   - Any caveat you discovered while checking the snippet against the real files (e.g. "this
     action would also block legitimate writes, so scope it down to X instead") — flag these
     for explicit sign-off rather than silently picking an interpretation.
5. **Documentation update section** (ADRs, roadmap docs, etc.) if applicable.
6. **Verification / Definition-of-Done section** — concrete, copy-pasteable commands per
   acceptance criterion, not abstract descriptions.
7. **Suggested execution order** as a flat checklist.
8. **Q&A appendix** — fold the (by-now-resolved) `qa.md` content in at the end as numbered
   Q/A pairs, so the reasoning behind every non-obvious decision in the runbook is traceable.

# Principles that apply across all three steps

- Ground every claim in something you actually read (a real file, a real ticket field, a real
  `git grep` hit) — cite `file_path:line_number` or the exact doc section. Never invent APIs,
  ARNs, resource names, or file paths.
- Prefer clarifying questions over assumptions whenever a requirement is ambiguous or a
  decision would be expensive to reverse later (e.g. changing IAM/SCP scope, provisioning new
  cloud accounts, picking retention periods). Use the question tool to ask the user directly
  when interactive, rather than only recording the ambiguity in a file.
- When something in the ticket is technically infeasible as literally worded (a provider API
  limitation, a policy engine limitation, etc.), don't silently reinterpret it — call it out,
  propose the closest feasible alternative, and get explicit sign-off before finalizing the
  runbook.
- Keep `analysis.md`, `implementation-plan.md`, and `qa.md` as living documents during Steps 1-2
  — update them in place as new information surfaces, rather than creating duplicate/versioned
  files.
- Never commit or push these files unless the user explicitly asks — leave them in the working
  tree, same as any other change.

# Don'ts

- Don't skip straight to the runbook without producing the analysis and implementation plan
  first — the runbook's quality depends on the groundwork from Steps 1-2.
- Don't mark a blocking decision as resolved just because you picked a reasonable-sounding
  default — either get the research to actually answer it, or ask the user, or carry it into
  the runbook as an explicit flagged assumption.
- Don't write code snippets you haven't grounded in the real repo content — read the actual
  files before writing "before/after" diffs.
- Don't silently drop a work item from the runbook just because it can't be fully tested yet —
  implement what's implementable now and mark the rest with explicit TODOs (see Step 3.4).
