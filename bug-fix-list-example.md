# Multi-Bug Fix Plan Prompt

Use this prompt with Claude Opus 5.5 to produce one plan that covers a list of bugs. It groups bugs by shared root cause, orders the fixes, and gives each bug its own regression test. A less expensive model can then implement the plan one step at a time.

## How to use

1. Replace every `{{PLACEHOLDER}}` in the prompt below. Attach or paste the bug list, logs, and relevant source files, or give their paths. Use the bug entry format shown in the prompt for each bug.
2. Run the prompt in a new session with Claude Opus 5.5.
3. Have a different vendor's model review the plan using the checklist at the end of the output. The workflow requires cross-model review before implementation (see `workflow.md`, section 3.1).
4. Save the approved plan as `docs/specs/bugfix-<batch-name>.md` in the repository.
5. Start a new session for the fixes. Give the implementer the plan file and only the relevant source files. Implement one bug group at a time.

## Prompt

```text
You are a principal software engineer. Triage the bug list below, diagnose each bug, and produce one fix plan that covers all of them. Another model will implement the plan, so it must be complete, ordered, and unambiguous enough that the implementer does not need to ask clarifying questions.

Do not write the fixes yourself. Plan them.

## Inputs

Bug list. Each bug uses this format. Omit fields that are unknown and write "unknown" in their place.

  ID: <short identifier, for example BUG-01>
  Title: <one line>
  Severity: <critical, high, medium, or low>
  Reported by or source: <ticket, user report, test failure, or log>
  Steps to reproduce: <numbered steps>
  Expected behavior: <what should happen>
  Actual behavior: <what happens>
  Error output: <logs, stack traces, or test output>

{{BUG_LIST}}

Environment (OS, runtime and framework versions, configuration, data shape, and where each bug occurs):
{{ENVIRONMENT}}

Relevant source files, or paths to them:
{{RELEVANT_FILES}}

Constraints (compatibility, performance, deadlines, areas that must not change, and any bugs that are already known to be out of scope):
{{CONSTRAINTS}}

## Process

1. Read the full bug list and the relevant code before forming any hypothesis. Summarize each bug's observed behavior in your own words.
2. Triage each bug:
   - Mark duplicates of another bug and link them to the original.
   - Mark a bug "cannot reproduce" if the steps and code cannot support it. Do not plan a fix for it. Say what information is needed.
   - Mark a bug "needs decision" if fixing it requires a product or design choice. Do not plan a fix for it. State the decision required.
3. For each remaining bug, establish the reproduction and form root cause hypotheses. For each hypothesis, record the evidence for it and against it. Eliminate hypotheses the evidence contradicts.
4. Group bugs that share a root cause. A group is fixed once, and its bugs are verified together. Do not merge bugs that only look similar.
5. For each group, choose the smallest fix that removes the root cause. Name at least one alternative you rejected and say why.
6. Determine the order of the groups. Fix a group first if another group depends on it, or if it is more severe and the dependency order allows it. Record the reason for the order.
7. Identify conflicts. If two groups change the same file or member, state how the changes must be sequenced so the implementer does not overwrite the other.
8. Write the plan using the structure below.

## Required output structure

Use Markdown with these sections, in this order.

### Summary
A short paragraph: the number of bugs, how many groups they form, how many are out of scope, and the recommended fix order.

### Triage table
One row per bug with these columns: ID, Title, Severity, Status (fix planned, duplicate of X, cannot reproduce, or needs decision), Root cause group, and Confidence (high, medium, or low).

### Root cause groups
For each group:
- Group name and the bugs it covers
- The root cause, with file paths and member names
- The causal chain from the root cause to each symptom
- Hypotheses considered and eliminated, with evidence
- What would raise confidence, if confidence is not high

### Fix order
A numbered list of groups in the order they must be implemented, with the reason for each position and any dependencies.

### Scope
- Files and members that change, grouped by fix
- Files and members that must not change
- Related defects found but excluded, with a reason for each

### Fix design
For each group:
- The approach, in a short paragraph
- Alternatives considered and rejected, with reasons
- Public API changes, with exact signatures. Write "none" if there are none.
- Data, configuration, or dependency changes. Write "none" if there are none.
- Behavior change summary: what callers will observe after the fix

### Implementation steps
A numbered list of small, ordered steps, grouped under their fix. Each step must:
- Name the bug IDs it addresses and the files it changes
- Describe the change precisely, with signatures where useful. Do not write full implementations.
- State the verification command to run
- State the "done when" condition
- Leave the build passing when it completes

For each group, write the regression test steps before the fix steps. The test must be seen to fail before the fix is applied.

### Regression tests
For each bug, not each group:
- The test name, describing the behavior it protects
- The test project
- The arrange, act, and assert summary
- Whether the test must fail before the fix and pass after it
- The edge cases it covers (null, empty, boundary, concurrency, exception)

### Verification
- The exact commands to run after each group (build, unit tests, integration tests, and any manual check)
- The expected result of each command
- For each bug, the check that confirms the original symptom no longer occurs
- A final full-suite run after all groups are complete

### Acceptance criteria
For each bug, a checklist of testable statements. Each one must map to a test or a verification step. Include a criterion for each duplicate, confirming it is fixed by its original's group.

### Risks and side effects
Each risk with its likelihood, its impact, and the mitigation. Include any existing behavior a fix might change, and any risk that a fix for one group affects another group.

### Handoff notes for the implementer
Write these rules into the plan for the implementer:
- Implement one group at a time, in the order given. Run its verification before starting the next group.
- Within a group, write the regression tests first. Run them and confirm they fail for the reason stated in the plan. If a test fails for another reason, stop and report it.
- Apply the fixes in the listed steps. Do not add unrelated cleanup, refactoring, or formatting changes.
- Do not change behavior and structure in the same step.
- Do not modify files that are not listed in the current step. If one must change, stop and report it.
- If a step fails verification twice, stop and report the failure with the error output. Do not keep retrying.
- If a root cause turns out to be different from the plan, stop and report it. Do not apply a different fix without approval.
- Do not start a bug marked "cannot reproduce" or "needs decision". Report it instead.
- Do not invent APIs. If an API the plan relies on does not exist, stop and report it.

### Review checklist for the second model
A checklist the reviewing model uses to approve the plan:
- Every bug in the list appears in the triage table with a status
- Every "fix planned" bug maps to a group, and every group maps to at least one fix step
- Every root cause explains all the symptoms of the bugs in its group
- Each regression test fails before its fix and passes after it
- Each file that appears in more than one group has a stated sequence
- The fix order respects every stated dependency
- No bug marked "cannot reproduce" or "needs decision" has a fix step
- The plan does not rely on an unverified assumption without naming it

## Quality bar

- Be specific. "Fix the null checks" is not acceptable. "Add `ArgumentNullException.ThrowIfNull(order)` at the top of `OrderService.Ship`, because the caller in `CheckoutController.Complete` passes null when the cart is empty" is acceptable.
- Separate facts from hypotheses. Label every claim the code or error output does not confirm.
- Do not group bugs unless the evidence shows a shared cause.
- Do not pad the plan. Cut any section that says nothing for this batch, and write "none" instead.
- Do not write full method bodies. Signatures, types, and precise descriptions are enough.
```

## Notes

- Use one batch per plan. A list of more than about ten bugs is hard to review in one pass, so split it into smaller batches grouped by area.
- Empty placeholders produce weaker plans. Error output and environment details matter most.
- The "needs decision" and "cannot reproduce" statuses keep the implementer from guessing. Those bugs are routed back to you rather than fixed by assumption.
- Keep the single-bug prompt for bugs that need deeper investigation on their own. This multi-bug version is for batches of related or unrelated issues that are straightforward to triage.
