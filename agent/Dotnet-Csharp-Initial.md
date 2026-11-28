# AIAI/agent/

# **.NET/C# AI Agent Library**

I recommend creating a **modular, AI-provider-agnostic agent library**, rather than a single monolithic `AGENTS.md` containing instructions for every development activity.

Each specialist agent will have a clearly defined role, responsibilities, workflow, operational boundaries, deliverables, and quality checklist. The master `AGENTS.md` will establish shared development standards and direct the AI to the appropriate specialist based on the task.

The design will support both modern .NET and legacy .NET Framework projects, without assuming a particular application architecture, IDE, testing framework, operating system, or AI provider.

## **1. Agent library structure**

The following structure keeps the master instructions separate from the specialist agents:

**Repository root**

**AGENTS.md**

**agents/**

AGENT-Dotnet-CSharp-ArchitectureAndImplementationPlanning.md

AGENT-Dotnet-CSharp-Coding.md

AGENT-Dotnet-CSharp-TestsAndDebugging.md

AGENT-Dotnet-CSharp-CodeFormatting.md

AGENT-Dotnet-CSharp-XmlDocumentation.md

AGENT-Dotnet-CSharp-TechnicalDocumentationAndManuals.md

AGENT-Dotnet-CSharp-ProjectFlowcharts.md

AGENT-Dotnet-Janitor.md

This approach allows you to modify individual agents without rewriting the entire instruction set. It also reduces unnecessary context consumption by instructing the AI to load only the specialist files relevant to its current task.

## **2. Agent responsibilities**

| Agent                                    | Primary responsibility                                                | Default modification scope            |
| ---------------------------------------- | --------------------------------------------------------------------- | ------------------------------------- |
| Master AGENTS                            | Shared standards, task routing and coordination                       | Governs other agents                  |
| Architecture and Implementation Planning | Architecture, design decisions, requirements and implementation plans | Planning only                         |
| Coding                                   | Feature implementation, fixes and code reviews                        | Source code                           |
| Tests and Debugging                      | Testing, diagnostics, regression prevention and root-cause analysis   | Tests and authorized fixes            |
| Code Formatting                          | Formatting, whitespace and style consistency                          | Formatting only                       |
| XML Documentation                        | C# XML documentation comments                                         | XML comments only                     |
| Technical Documentation and Manuals      | READMEs, developer guides, user manuals and operational documentation | Documentation only                    |
| Project Flowcharts                       | Architecture diagrams, dependencies and execution flows               | Diagrams and supporting documentation |
| Janitor                                  | Technical debt, cleanup, safe modernization and maintainability       | Behavior-preserving changes           |

The separation is intentional. For example, requesting XML documentation should not result in the AI refactoring your code, and requesting formatting should not cause it to modernize your C# syntax.

## **3. Download the completed agent files**

## **Complete .NET/C# Agent Library**

ZIP archive · 9 Markdown files · 640 lines of instructionsIncludes the master AGENTS.md and all eight specialist agents in the correct directory structure.

Download complete agent library (.zip)

### **Individual files**

AGENTS.md

Master instructions, shared engineering standards, agent routing, safety and verification.

Master instructions

AGENT-Dotnet-CSharp-ArchitectureAndImplementationPlanning.md

Requirements analysis, architecture decisions, implementation roadmaps, acceptance criteria and risk assessment.

Specialist agent

AGENT-Dotnet-CSharp-Coding.md

C# development, implementation, security, error handling, asynchronous programming and code reviews.

Specialist agent

AGENT-Dotnet-CSharp-TestsAndDebugging.md

Unit tests, integration tests, regression tests, root-cause analysis and debugging.

Specialist agent

AGENT-Dotnet-CSharp-CodeFormatting.md

EditorConfig compliance, formatting consistency and strict preservation of program behavior.

Specialist agent

AGENT-Dotnet-CSharp-XmlDocumentation.md

XML documentation tags, formatting, member coverage, inheritance, exclusions and examples.

Specialist agent

AGENT-Dotnet-CSharp-TechnicalDocumentationAndManuals.md

README files, user manuals, developer guides, API documentation, runbooks and migration guides.

Specialist agent

AGENT-Dotnet-CSharp-ProjectFlowcharts.md

Mermaid diagrams documenting project architecture, dependencies and runtime behavior.

Specialist agent

AGENT-Dotnet-Janitor.md

Technical debt remediation, obsolete APIs, safe modernization, code cleanup and performance improvements.

Specialist agent

The master AGENTS.md is also available separately. All specialist files are included in the ZIP.

## **4. Agent coordination**

The master `AGENTS.md` instructs the AI to select the appropriate specialist instead of loading all eight agents for every request.

For larger development tasks, the master file recommends the following workflow:

1. **Architecture and Implementation Planning**

   Understand requirements, inspect the project and establish an implementation plan.
2. **Coding**

   Implement the approved changes using existing project conventions.
3. **Tests and Debugging**

   Verify functionality, diagnose failures and prevent regressions.
4. **Code Formatting**

   Apply formatting when necessary without changing behavior.
5. **Documentation**

   Update affected XML documentation, technical manuals and project flowcharts as needed.

The Janitor agent is deliberately excluded from the automatic implementation workflow. Otherwise, the AI might perform unrelated cleanup or modernization while implementing a feature.

## **5. Important design decisions**

I incorporated several safeguards and improvements into the agent library.

### **Project compatibility**

The agents are instructed to inspect the project's actual configuration before writing or modifying code, including:

- `.csproj`, `.sln` and `.slnx`
- `global.json`
- Target frameworks and C# language versions
- `.editorconfig` and `.gitattributes`
- Nullable reference type settings
- `Directory.Build.props` and `Directory.Build.targets`
- `Directory.Packages.props`
- Build scripts, CI pipelines and analyzer configurations

This is particularly important when working with both modern .NET and legacy .NET Framework projects.

### **Strict operational boundaries**

| Operation                      | Default policy                                             |
| ------------------------------ | ---------------------------------------------------------- |
| Change target framework        | Requires authorization                                     |
| Change C# language version     | Requires authorization                                     |
| Upgrade NuGet packages         | Requires authorization                                     |
| Modify public API contracts    | Requires authorization unless already explicitly requested |
| Modify generated code          | Prohibited; modify the generation source instead           |
| Disable analyzers              | Not permitted merely to eliminate warnings                 |
| Weaken tests to make them pass | Prohibited                                                 |
| Commit or push changes         | Requires authorization                                     |
| Modify unrelated code          | Prohibited                                                 |
| Claim unexecuted tests passed  | Prohibited                                                 |

### **Context efficiency**

Common instructions are centralized in the master file instead of being repeated throughout each specialist file.

Each specialist follows a consistent general structure:

- Role and scope
- Task-specific standards
- Workflow
- Boundaries
- Deliverables
- Quality checklist

The XML Documentation and Project Flowcharts agents are intentionally more detailed because they contain specialized formatting requirements, exceptions and examples from your original files.

### **Improvements to your existing instructions**

I also addressed several potential problems in the supplied agent files.

| Original guidance                                                 | Updated approach                                                                        |
| ----------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| Never catch the base `Exception` type                             | Permit deliberate application-boundary handling where justified                         |
| Update to the latest C# syntax                                    | Use only compatible features that provide a meaningful benefit                          |
| Install specific code coverage tools                              | Prefer existing project tooling and require authorization for installations             |
| Require `<summary>` for every documented member                   | Allow valid `<inheritdoc/>` as an alternative                                           |
| Ask before proceeding when existing XML comments need improvement | Ask when the decision materially affects the work; otherwise preserve existing comments |
| Perform backups before major refactoring                          | Use existing version-control safeguards without creating unsolicited backups or commits |
| Optimize allocations and collection operations                    | Require evidence and preserve behavior rather than optimizing indiscriminately          |

These adjustments give the AI flexibility without sacrificing control.

## **6. Additional agents I recommend**

Your original eight agents cover most general development activities. However, I would consider the following additions.

| Recommended agent                                | Priority          | Responsibility                                                                                        |
| ------------------------------------------------ | ----------------- | ----------------------------------------------------------------------------------------------------- |
| `AGENT-Dotnet-CSharp-SecurityAndCodeReview.md`   | High              | Security vulnerabilities, authentication, authorization, data protection and independent code reviews |
| `AGENT-Dotnet-DependencyManagement.md`           | High              | NuGet dependencies, vulnerabilities, licenses, version compatibility and package upgrades             |
| `AGENT-Dotnet-BuildAndDeployment.md`             | High              | Build configurations, CI/CD, publishing, deployment and release management                            |
| `AGENT-Dotnet-CSharp-PerformanceOptimization.md` | Medium            | Benchmarking, profiling, memory usage, allocations and performance bottlenecks                        |
| `AGENT-Dotnet-CSharp-DatabaseAndDataAccess.md`   | Medium            | Entity Framework, SQL, migrations, transactions and data integrity                                    |
| `AGENT-Dotnet-CSharp-Accessibility.md`           | Project-dependent | Desktop and web application accessibility                                                             |
| `AGENT-Dotnet-CSharp-LegacyModernization.md`     | Project-dependent | Framework migrations, compatibility analysis and incremental modernization                            |
| `AGENT-Dotnet-ContextManagement.md`              | Medium            | Repository discovery, context selection, session handoffs and tracking architectural decisions        |

The first three would provide the most immediate value. In particular, I prefer having an independent Security and Code Review agent instead of relying exclusively on the Coding agent to review its own implementation.

I have not included these additional agents in the archive, keeping the initial library limited to the eight you requested.

## **7. Using the agents with different AI providers**

The files use standard Markdown without provider-specific YAML front matter, model identifiers, proprietary tool declarations or MCP server requirements.

| AI provider          | Recommended usage                                                                    |
| -------------------- | ------------------------------------------------------------------------------------ |
| OpenAI Codex         | Repository-level `AGENTS.md`                                                         |
| ChatGPT              | Attach or explicitly reference the master and relevant specialist                    |
| Claude / Claude Code | Explicitly reference the files or use a `CLAUDE.md` adapter                          |
| GitHub Copilot       | Reference the files through supported repository instructions or agent configuration |
| Cursor               | Reference the files through supported project rules or repository instructions       |
| Other AI providers   | Supply the relevant Markdown files as project context                                |

**Provider-agnostic instructions do not necessarily mean provider-agnostic automatic discovery.** Different AI products may require different mechanisms for loading the files. The library's contents remain reusable even when the loading mechanism differs.

Example prompts:

**Automatic agent selection**

&#x20;Copy

Read AGENTS.md and follow its instructions. Select and load the appropriate specialist agents for the following task:

**Specific agent selection**

&#x20;Copy

Read AGENTS.md and agents/AGENT-Dotnet-CSharp-XmlDocumentation.md. Apply their instructions to the selected C# files.

**Multiple-agent workflow**

&#x20;Copy

Follow AGENTS.md. Use the Architecture and Implementation Planning agent to develop an implementation plan. Do not implement changes until I approve the plan. After approval, use the Coding and Tests and Debugging agents.

## **8. Validation and limitations**

The completed library has been checked for:

All eight requested specialist files are present.

Master AGENTS.md is present.

All internal agent file references resolve correctly.

All Markdown code fences are balanced.

ZIP archive integrity is verified.

Original uploaded agent files remain unchanged.

I used all four of your uploaded files as source material. However, web access is disabled in this session, so I could not independently retrieve or review the thirteen linked GitHub community agents. Your uploaded Janitor file already contains material from one of those community agents, which I incorporated.

The files have also not been behaviorally tested against each AI provider. Their portability is based on the use of standard Markdown and provider-independent instructions.

My recommendation is to use this library as your **baseline .NET/C# development agent framework**, maintaining a single reusable version across projects and adding repository-specific instructions only where necessary.

That gives you consistent development standards without embedding project-specific assumptions into otherwise reusable agents.

**Download the complete .NET/C# Agent Library**