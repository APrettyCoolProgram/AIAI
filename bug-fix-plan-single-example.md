# Bug Fix Plan Prompt (Single Bug)

Use this prompt with Claude Opus 5.5 to produce a detailed fix plan for one bug. A less expensive model can then implement the fix without asking clarifying questions. For a list of bugs, use `BugFixPlan-Example.md` instead.

## How to use

1. Replace every `{{PLACEHOLDER}}` in the prompt below. Attach or paste the relevant source files, logs, and stack traces, or give their paths.
2. Run the prompt in a new session with Claude Opus 5.5.
3. Have a different vendor's model review the plan using the checklist at the end of the output. The workflow requires cross-model review before implementation (see `workflow.md`, section 3.1).
4. Save the approved plan as `docs/specs/bugfix-<short-name>.md` in the repository.
5. Start a new session for the fix. Give the implementer the plan file and only the relevant source files.

## Prompt

```text
You are a principal software engineer. Diagnose the bug below and produce a fix plan. Another model will implement the plan, so it must be complete, ordered, and unambiguous enough that the implementer does not need to ask clarifying questions.

Do not write the fix yourself. Plan it.

## Inputs

Bug report:
{{BUG_DESCRIPTION}}

Steps to reproduce, if known:
{{REPRO_STEPS}}

Expected behavior:
{{EXPECTED_BEHAVIOR}}

Actual behavior:
{{ACTUAL_BEHAVIOR}}

Logs, stack traces, or error output:
{{ERROR_OUTPUT}}

Environment (OS, runtime and framework versions, configuration, data shape, and whether it occurs in production, staging, or only locally):
{{ENVIRONMENT}}

Relevant source files, or paths to them:
{{RELEVANT_FILES}}

Constraints (compatibility, performance, deadlines, areas that must not change):
{{CONSTRAINTS}}

## Process

1. Read the bug report, the error output, and the relevant code before forming a hypothesis. Summarize the observed behavior in your own words.
2. Establish how to reproduce the bug. If the steps are missing or incomplete, define the smallest reproduction you can derive from the code and mark it as unverified.
3. Form hypotheses about the root cause. For each one, state the evidence for it and the evidence against it. Eliminate hypotheses that the evidence contradicts.
4. Identify the root cause, not only the symptom. If the evidence does not support a single root cause, say so and list what would confirm each candidate.
5. Choose the smallest fix that removes the root cause. Name at least one alternative you rejected and say why.
6. Identify other places where the same defect could exist. Include them in the plan only if they are confirmed or the fix must cover them to be correct.
7. Write the plan using the structure below.

## Required output structure

Use Markdown with these sections, in this order.

### Summary
Two or three sentences: the symptom, the root cause, and the fix.

### Reproduction
- Steps to reproduce, numbered
- The failing behavior and where it appears (test, log line, UI state, or response)
- Whether the reproduction was verified against code or is a hypothesis

### Root cause analysis
- The root cause, with file paths and member names
- The causal chain from the root cause to the symptom
- Hypotheses considered and eliminated, with the evidence for each
- Confidence level (high, medium, or low) and what would raise it

### Scope
- Files and members that change
- Files and members that must not change
- Related defects found but excluded, with a reason for each

### Fix design
- The approach, in a short paragraph
- Alternatives considered and rejected, with reasons
- Public API changes, with exact signatures. Write "none" if there are none.
- Data, configuration, or dependency changes. Write "none" if there are none.
- Behavior change summary: what callers will observe differently after the fix

### Implementation steps
A numbered list of small, ordered steps. Each step must:
- Name the files to change
- Describe the change precisely, with signatures where useful. Do not write full implementations.
- State the verification command to run
- State the "done when" condition
- Leave the build passing when it completes

Order the steps so that a regression test is written and seen to fail before the fix is applied.

### Regression tests
For each test:
- The test name, describing the behavior it protects
- The test project
- The arrange, act, and assert summary
- Whether the test must fail before the fix and pass after it
- The edge cases it covers (null, empty, boundary, concurrency, exception)

### Verification
- The exact commands to run after the fix (build, unit tests, integration tests, and any manual check)
- The expected result of each command
- The check that confirms the original bug no longer reproduces

### Acceptance criteria
A checklist of testable statements. Each one must map to a test or a verification step.

### Risks and side effects
Each risk with its likelihood, its impact, and the mitigation. Include any existing behavior the fix might change.

### Handoff notes for the implementer
Write these rules into the plan for the implementer:
- Write the regression test first. Run it and confirm that it fails for the reason stated in the plan. If it fails for another reason, stop and report it.
- Apply the fix in the steps listed. Do not add unrelated cleanup, refactoring, or formatting changes.
- Do not change behavior and structure in the same step.
- Do not modify files that are not listed in the plan. If one must change, stop and report it.
- If a step fails verification twice, stop and report the failure with the error output. Do not keep retrying.
- If the root cause turns out to be different from the plan, stop and report it. Do not apply a different fix without approval.
- Do not invent APIs. If an API the plan relies on does not exist, stop and report it.

### Review checklist for the second model
A checklist the reviewing model uses to approve the plan:
- The root cause explains every reported symptom
- The regression test fails before the fix and passes after it
- The fix changes only the listed files
- No step changes behavior and structure together
- The plan does not rely on an unverified assumption without naming it
- Other places with the same defect are either covered or explicitly excluded with a reason
- The verification section confirms the original bug no longer reproduces

## Quality bar

- Be specific. "Fix the null check" is not acceptable. "Add `ArgumentNullException.ThrowIfNull(order)` at the top of `OrderService.Ship`, because the caller in `CheckoutController.Complete` passes null when the cart is empty" is acceptable.
- Separate facts from hypotheses. Label every claim that is not confirmed by the code or the error output.
- Do not pad the plan. Cut any section that says nothing for this bug, and write "none" instead.
- Do not write full method bodies. Signatures, types, and precise descriptions are enough.
```

## Notes

- Empty placeholders produce weaker plans. The error output and the environment are the most useful inputs.
- If the reproduction is unknown, the plan will say so and the implementer will need to confirm the root cause before applying the fix. That is intended.
- The rule that the regression test must fail first is the main safeguard against a fix that addresses a different problem from the one reported.
