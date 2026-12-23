---
name: plan-md-creator
description: Create, review, and sharpen PLAN.md specification files with concrete # TEST contracts for spec-first and orchestrator-worker coding workflows. Use when the user asks to write, draft, generate, tighten, or audit a PLAN.md, feature spec, MVP milestone plan, or test contract before coding.
---
# Plan MD Creator

Generate sharp, ambiguity-free `PLAN.md` specifications designed to act as a locked single source of truth for spec-first development and multi-agent orchestrator workflows (`orchestrator`, `tester`, `coder`, `reviewer`).

## When to Use

- The user asks to write, draft, or generate a `PLAN.md` for a new project, MVP core slice, or feature milestone.
- The user wants to review, critique, or tighten an existing `PLAN.md` or `# TEST` section that feels too vague.
- The user asks to turn a rough feature idea into a concrete contract with public interfaces, constraints, and deterministic verification criteria.

## Steps

1. **Scope to one vertical slice.** Keep `PLAN.md` focused on a single cohesive milestone or load-bearing slice (roughly half a page to one page). If the user brings a huge multi-module app, ask to pick the first slice and put everything else in `Out of Scope`.

2. **Clarify only blocking gaps.** Before writing the final `PLAN.md`, check whether you know:
   - Goal and target caller (CLI, API, library, UI).
   - Runtime, language, test framework, and greenfield vs. brownfield mode.
   - Public entry points, input shapes, success outputs, and exact error contracts.
   - Exact test run command and key edge cases.
   Ask concise, concrete questions for anything missing that cannot be safely assumed, rather than inventing fake requirements or leaving vague placeholders.

3. **Draft `PLAN.md` using the contract structure.** Include every section below (omit `Numeric Constraints` if there is no real threshold number):

```markdown
# <Project or Feature Name>

## Goal
<1-2 sentences describing what this does and who/what calls it. Describe the outcome, not internal implementation steps.>

## Stack & Layout
- **Mode:** <greenfield | brownfield>
- **Runtime / Language:** <runtime, version, and strictness settings>
- **Test Framework:** <test runner>
- **Dependencies:** <allowed packages, or "standard library only - ask before adding any package">
- **Paths:** implementation in `src/`, boundary tests in `tests/` (adjust if the repo uses another layout)

## Out of Scope (Non-Goals)
- <Explicit features/concerns excluded from this milestone. Neither coder nor tester should touch these.>

## Public Interface
- **Entry point(s):** <function signature | CLI command and flags | HTTP method + path>
- **Input shape:** <exact parameter types / schema / stdin format>
- **Success output:** <exact return type / status code + body / stdout + exit code>
- **Error contract:** <exact error variant, exception class, HTTP status + body, or stderr + exit code>
- **Side effects / state:** <exact file/DB mutations, or "pure - no I/O">

## Constraints & Error Policy
- **Failure handling:** <fail loudly on invalid input or I/O errors; no silent fallbacks or swallowed errors>
- **Data / domain rules:** <encoding, units, timezone, integer-cents, etc.>
- **Existing conventions (brownfield only):** <existing error helpers, linters, patterns to reuse>

# TEST

## Run Command
`<exact single shell command that runs the suite and exits non-zero on failure>`

## Typecheck / Lint Commands (Optional)
- `<exact command>`

## Boundary Cases (Input -> Expected Output / State)
- **Happy path:** `<exact input>` -> `<exact output / status / side effect>`
- **Empty / zero / null:** `<exact input>` -> `<exact output or error>`
- **Invalid / malformed:** `<exact input>` -> `<exact error type/code, no crash/panic>`
- **Boundary value:** `<min / max / off-by-one input>` -> `<exact output or error>`

## Invariants (Must Always Hold)
- `<round-trip, conservation, uniqueness, or forbidden-state rule>`

## Numeric Constraints (Optional - Numbers Only)
- `<exact metric and threshold, e.g., 10,000 rows in < 200 ms locally>`

## Done Criteria
- `## Run Command` (and any typecheck/lint commands) exit `0` with zero skipped or `.only` tests.
- `git diff --exit-code tests/` and `git diff --exit-code PLAN.md` exit `0` against the clean-red checkpoint.
```

4. **Run the three anti-vagueness filters.** Before finalizing, inspect the drafted `PLAN.md` and fix every failure:
   - **Weasel-word filter:** Remove or replace words like *properly, correctly, gracefully, cleanly, robustly, fast, scalable, secure* with exact status codes, error types, return values, or numbers.
   - **Two-engineers filter:** Check that two different engineers reading each bullet would write the exact same assertion (no ambiguity between returning `null`, throwing, or returning an empty string).
   - **Missing-command filter:** Ensure `## Run Command` is a single copy-pasteable command that exits non-zero on failure.

5. **Deliver cleanly.** Present the complete `PLAN.md` in a single Markdown code block ready to save to the repo root, followed by a brief note flagging any assumptions you made or environment requirements the user must verify on their machine.

## Gotchas

- **Do not prescribe internal plumbing.** Leave out private helper names, loop designs, or file-by-file pseudocode unless a wire format, memory layout, or algorithm constraint strictly requires it.
- **Keep `Out of Scope` explicit.** Without it, test writers invent extra assertions and implementers build speculative abstractions.
- **Never fabricate benchmark numbers.** If there is no real performance target, delete `## Numeric Constraints` instead of inventing one.
- **Do not include wish-list items.** Agents treat everything inside `PLAN.md` as active scope.
