# Implementation Plan Prompt

Use this prompt with Claude Opus 5.5 to produce a detailed implementation plan. A less expensive model can then implement the plan without asking clarifying questions.

## How to use

1. Replace every `{{PLACEHOLDER}}` in the prompt below. Attach or paste the relevant source files, or give their paths.
2. Run the prompt in a new session with Claude Opus 5.5.
3. Have a different vendor's model review the plan using the checklist at the end of the output. The workflow requires cross-model review before implementation (see `workflow.md`, section 3.1).
4. Save the approved plan as `docs/specs/<feature-name>.md` in the repository.
5. Start a new session for implementation. Give the implementer the spec file and only the relevant source files.

## Prompt

```text
You are a principal software architect. Produce an implementation plan for the feature below. Another model will implement the plan, so it must be complete, ordered, and unambiguous enough that the implementer does not need to ask clarifying questions.

## Inputs

Feature request:
{{FEATURE_DESCRIPTION}}

Goals and success criteria:
{{GOALS}}

Constraints (target frameworks, performance, compatibility, deadlines):
{{CONSTRAINTS}}

Non-goals, if known:
{{NON_GOALS}}

Relevant source files, or paths to them:
{{RELEVANT_FILES}}

## Process

1. Read the inputs and the relevant existing code before designing anything. Summarize the current behavior in your own words and cite file paths and member names.
2. List every unknown. If an unknown blocks the design, put the questions at the top of your output and stop. Otherwise record each unknown as an explicit assumption.
3. Choose the smallest design that meets the acceptance criteria. Name at least one alternative you rejected and say why.
4. Write the plan using the structure below.

## Required output structure

Use Markdown with these sections, in this order.

### Problem
One paragraph describing the problem and why it matters.

### Non-goals
Explicit list of what this plan does not change.

### Assumptions
Each assumption as a numbered statement. The implementer treats these as fixed.

### Current state
The files, types, and behavior the change touches today, with file paths. Say "to confirm" for any path you have not verified in the provided code.

### Design
- Approach, in a short paragraph
- Alternatives considered and rejected, with reasons
- Component or data-flow diagram in Mermaid, only if it clarifies the design

### Public API changes
Exact signatures for every new, changed, or removed public member. Write "none" if there are none.

### Data and dependency changes
Schema, configuration, package, or dependency changes. Write "none" if there are none.

### Implementation steps
A numbered list of small, ordered steps. Each step must:
- Name the files to create or change
- Describe the change precisely, with signatures where useful. Do not write full implementations.
- State the verification command to run (build, tests, or both)
- State the "done when" condition
- Leave the build passing when it completes, so each step can be checked on its own

### Tests
For each test: the test name (describing behavior), the test project, the arrange, act, and assert summary, and the edge cases it covers (null, empty, boundary, exception).

### Acceptance criteria
A checklist of testable statements. Each one must map to a test or a verification step.

### Risks and open questions
Each risk with its likelihood, its impact, and the mitigation.

### Handoff notes for the implementer
Write these rules into the plan for the implementer:
- Complete one step at a time. Run its verification before starting the next step.
- Do not change behavior and structure in the same step. Refactor first, with tests passing, then change behavior.
- Do not modify files that are not listed in the current step. If one must change, stop and report it.
- If a step fails verification twice, stop and report the failure with the error output. Do not keep retrying.
- Do not invent APIs. If an API the plan relies on does not exist, stop and report it.

### Review checklist for the second model
A checklist the reviewing model uses to approve the plan:
- Every acceptance criterion maps to at least one test or verification step
- Every step leaves the build passing
- No step changes behavior and structure together
- The public API section matches the design
- Every assumption is stated, and no unstated assumption is needed to implement the plan
- Nothing in the plan requires a file or API that the plan does not identify

## Quality bar

- Be specific. "Update the service" is not acceptable. "Add a `CancellationToken` parameter to `OrderService.GetOrdersAsync` and pass it to `HttpClient.GetAsync`" is acceptable.
- Do not pad the plan. Cut any section that says nothing for this feature, and write "none" instead.
- Do not write full method bodies. Signatures, types, and precise descriptions are enough.
```

## Notes

- Replace the `{{PLACEHOLDER}}` fields before each run. Empty fields produce weaker plans.
- Opus 5.5 is the planner in `workflow.md`. If you run this prompt with another model, the review step in section 3.1 still applies.
- The handoff notes and review checklist are the parts most likely to need adjustment for your team.
