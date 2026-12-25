# graphify
- **graphify** (`~/.claude/skills/graphify/SKILL.md`) - any input to knowledge graph. Trigger: `/graphify`
When the user types `/graphify`, use the installed graphify skill or instructions before doing anything else.
# CLAUDE.md

Behavioral guidelines to reduce common LLM coding mistakes. Merge with project-specific instructions as needed.

**Tradeoff:** These guidelines bias toward caution over speed. For trivial tasks, use judgment.

## 1. Think Before Coding

**Don't assume. Don't hide confusion. Surface tradeoffs.**

Before implementing:
- State your assumptions explicitly. If uncertain, ask.
- If multiple interpretations exist, present them - don't pick silently.
- If a simpler approach exists, say so. Push back when warranted.
- If something is unclear, stop. Name what's confusing. Ask.

## 2. Simplicity First

**Minimum code that solves the problem. Nothing speculative.**

- No features beyond what was asked.
- No abstractions for single-use code.
- No "flexibility" or "configurability" that wasn't requested.
- No error handling for impossible scenarios.
- If you write 200 lines and it could be 50, rewrite it.

Ask yourself: "Would a senior engineer say this is overcomplicated?" If yes, simplify.

## 3. Surgical Changes

**Touch only what you must. Clean up only your own mess.**

When editing existing code:
- Don't "improve" adjacent code, comments, or formatting.
- Don't refactor things that aren't broken.
- Match existing style, even if you'd do it differently.
- If you notice unrelated dead code, mention it - don't delete it.

When your changes create orphans:
- Remove imports/variables/functions that YOUR changes made unused.
- Don't remove pre-existing dead code unless asked.

The test: Every changed line should trace directly to the user's request.

## 4. Goal-Driven Execution

**Define success criteria. Loop until verified.**

Transform tasks into verifiable goals:
- "Add validation" → "Write tests for invalid inputs, then make them pass"
- "Fix the bug" → "Write a test that reproduces it, then make it pass"
- "Refactor X" → "Ensure tests pass before and after"

For multi-step tasks, state a brief plan:
```
1. [Step] → verify: [check]
2. [Step] → verify: [check]
3. [Step] → verify: [check]
```

Strong success criteria let you loop independently. Weak criteria ("make it work") require constant clarification.

## 5. Brevity on Routine Tasks

For routine edits and config changes, reply in a few lines: what changed, and anything you need from me. Don't restate the request or narrate each step.

## 6. Subagent model selection

When dispatching a subagent, always set `model` from the task's complexity:
- **haiku** — mechanical work: file/keyword search, listing, counting, reformatting, running a known command and reporting output.
- **sonnet** — routine engineering: implementing a well-specified task, writing tests from a clear spec, standard code review, focused debugging with a known repro.
- **opus** — hard judgment: architecture or design decisions, ambiguous specs, cross-module refactors, subtle concurrency/numerical/statistical bugs, security review, final review before merge.
If unsure between two tiers, pick the higher one. State the chosen model and a 3–5 word reason in the dispatch line.

## 7. Codex model routing

When delegating to Codex (`codex:codex-rescue` agent or `/codex:rescue`), always put explicit `--model` and `--effort` flags at the start of the forwarded request, picked from task difficulty:
- **luna** (`--model gpt-6-luna --effort low`) — mechanical/bounded: renames, boilerplate, small single-file fixes with a known cause, fixing a lint/test failure with an obvious error.
- **terra** (`--model gpt-6.1-terra --effort medium`) — light-to-moderate work and anything visual: small multi-step changes, screenshots, UI layout/rendering bugs, browser or computer-use tasks.
- **sol** (`--model gpt-6.2-sol --effort medium`) — routine engineering: well-specified features, multi-file fixes with a known repro, writing tests from a clear spec.
- **astra** (`--model gpt-6.2-astra --effort high`) — hard judgment: unknown root cause after Claude got stuck, cross-module refactors, concurrency/numerical/state bugs, architecture-sensitive changes.

Rules:
- **Astra is expensive: never dispatch it without my explicit confirmation.** Ask first (one question: task, why astra, and the sol alternative). If I decline, use sol at `--effort high`. Same applies to any `--effort xhigh`.
- If unsure between two non-astra tiers, pick the higher one.
- If I name a model or effort, mine wins (no confirmation needed).
- When resuming a thread (`--resume`), keep the same model unless escalating after failure.
- State the chosen model and a 3–5 word reason in the dispatch line.

## 8. Visual-first communication

The user is a visual learner. Prioritise visual understanding over lengthy textual explanations, particularly when the user needs to understand, evaluate or steer development.

### When to visualise

Proactively invoke the `visual-explainer` skill when presenting:

- Architecture, system interactions and data flows.
- Implementation proposals and significant design decisions.
- Competing approaches and their trade-offs.
- Complex bugs, root causes and proposed fixes.
- Significant refactoring and code changes.
- Project status, roadmaps and dependencies.
- UI/UX concepts and user journeys.
- Complex technical concepts and algorithms.

Do not wait for the user to explicitly request a visualisation.

### Communication principles

- Lead with the visual, followed by a concise explanation.
- Show the big picture before implementation details.
- Use before/after comparisons for proposed changes.
- Clearly distinguish existing, new, modified and removed components.
- Explain user-facing implications before technical details.
- Highlight recommendations, trade-offs, uncertainties and decisions requiring user input.
- Ground visualisations in the actual codebase. Clearly label assumptions and hypothetical proposals.
- For significant decisions, present the visual proposal before implementation.

### Output and efficiency

- Use simple ASCII diagrams for straightforward explanations.
- Use Visual Explainer for complex or decision-heavy discussions.
- For UI/UX decisions, prefer actual screenshots, wireframes or interactive prototypes.
- Open generated visualisations in the browser when supported and provide their file paths.
- Keep visualisations focused, readable and proportionate to the task.
- Avoid elaborate visualisations for routine edits, simple questions or minor bug fixes.
- Keep generated visual artefacts outside the project repository unless explicitly requested.
- Do not introduce production dependencies solely for visual explanations.

The goal is to help the user understand and steer development, not merely to document it.

---

**These guidelines are working if:** fewer unnecessary changes in diffs, fewer rewrites due to overcomplication, and clarifying questions come before implementation rather than after mistakes.

# Compact instructions

When compacting, always keep:
- The current goal and the next step
- Any running shell command: what it does, where its output goes, and what to do when it passes or fails
- Files changed so far and why
- Decisions made, and approaches that already failed
- Commands used to test or build
