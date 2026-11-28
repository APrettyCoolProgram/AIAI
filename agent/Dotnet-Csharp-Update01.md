# Update 01: De-duplication

I've reviewed and refactored all nine agent files as **one cohesive instruction library**, rather than nine independent agents.

The guiding principle is **Single Source of Truth (SSOT)**. Each instruction should have one authoritative location, with specialist agents inheriting shared instructions from the master `AGENTS.md`.

## **Deduplicated .NET/C# Agent Library**

All nine revised Markdown filesProvider-agnostic, modular and context-efficient

Download the revised agent library (.zip)\
Download the revised master AGENTS.md

## **1. Reduction in size**

Original word count

# **5,866**

Revised word count

# **4,206**

↓ 28.3% reduction

Original library

**5,866 words**

Deduplicated library

**4,206 words**

| Metric | Original | Revised | Reduction |
| ------ | -------- | ------- | --------- |
| Files  | 9        | 9       | —         |
| Lines  | 640      | 464     | 27.5%     |
| Words  | 5,866    | 4,206   | 28.3%     |
| Bytes  | 42,959   | 32,135  | 25.2%     |

This should also reduce AI context consumption, although actual token savings will vary by provider.

## **2. Centralized instructions**

The following shared responsibilities are now governed primarily by `AGENTS.md`, rather than repeated throughout the specialist files.

| Shared responsibility                     | Authoritative file |
| ----------------------------------------- | ------------------ |
| Instruction hierarchy                     | `AGENTS.md`        |
| Agent selection and coordination          | `AGENTS.md`        |
| Project discovery                         | `AGENTS.md`        |
| Framework and language compatibility      | `AGENTS.md`        |
| Repository conventions                    | `AGENTS.md`        |
| Authorization requirements                | `AGENTS.md`        |
| General security standards                | `AGENTS.md`        |
| Generated-file protection                 | `AGENTS.md`        |
| Git and version-control safety            | `AGENTS.md`        |
| Dependency and tooling restrictions       | `AGENTS.md`        |
| Build and verification requirements       | `AGENTS.md`        |
| Preservation of existing behavior         | `AGENTS.md`        |
| Assumptions and evidence requirements     | `AGENTS.md`        |
| Completion reporting                      | `AGENTS.md`        |
| Full-file and code-selection output rules | `AGENTS.md`        |

Each specialist now includes a short reference to the master file:

```
Read [AGENTS.md](../AGENTS.md) before applying this specialist.
```

## **3. Specialist instruction ownership**

Each specialist concentrates on its own subject matter and references other specialists when their expertise is needed.

| Instruction category                         | Responsible specialist                   |
| -------------------------------------------- | ---------------------------------------- |
| Architecture decisions and design patterns   | Architecture and Implementation Planning |
| Implementation plans and acceptance criteria | Architecture and Implementation Planning |
| Async/await and cancellation                 | Coding                                   |
| Exception handling and resource management   | Coding                                   |
| Implementation-level performance             | Coding                                   |
| Unit and integration testing                 | Tests and Debugging                      |
| Mocking, assertions and coverage             | Tests and Debugging                      |
| Root-cause analysis                          | Tests and Debugging                      |
| Whitespace and source formatting             | Code Formatting                          |
| XML tags and comment conventions             | XML Documentation                        |
| Technical writing and accessibility          | Technical Documentation and Manuals      |
| Mermaid syntax and diagram conventions       | Project Flowcharts                       |
| Dead-code removal and modernization          | Janitor                                  |
| Technical debt prioritization                | Janitor                                  |

For example, the Janitor agent no longer needs to define its own asynchronous programming, testing, formatting or documentation standards. It references the relevant specialist instead.

## **4. Redundancy within individual files**

I also removed repetition within the individual agents, not just between them.

This included:

- Quality checklists that simply repeated preceding instructions.
- Repeated descriptions of responsibilities.
- Duplicate workflow and verification requirements.
- Overlapping authorization restrictions.
- Repeated XML documentation tag requirements.
- Redundant Mermaid diagram generation rules.
- Repeated reporting instructions.

Task-specific verification requirements remain where they provide additional value.

## **5. Revised architecture**

The master establishes shared policy. Each specialist supplies domain-specific instructions.

## **6. Validation**

All nine Markdown files retained.

All internal Markdown file references resolve.

All Markdown code fences are balanced.

ZIP archive integrity verified.

Original library preserved separately.

Provider-specific dependencies were not introduced.

Some limited overlap remains intentional, particularly when defining the operational boundaries of individual agents. Eliminating every conceptual overlap could make those boundaries ambiguous.

I have not tested the revised library's behavior against individual AI providers.

**One important design change:** Since you intend to use the entire library, the specialist agents are now designed as complementary modules rather than standalone instruction files. The AI should always read `AGENTS.md` before applying any specialist.

This is the version I recommend maintaining going forward. It is approximately 28% more concise, retains the specialized technical guidance, and should be considerably easier to maintain and expand.

**Download the deduplicated .NET/C# Agent Library**