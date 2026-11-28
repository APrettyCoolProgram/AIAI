Repository README Agent
I've created a single, provider-agnostic agent dedicated exclusively to creating, reviewing and maintaining the README.md file at the root of a repository.

I've named it Agent-Repository-Readme.md rather than Agent-MonoGame-Readme.md so that you can use it for both MonoGame and general .NET/C# projects. It contains MonoGame-specific considerations where appropriate.

As with your existing agent library, I've maintained the Single Source of Truth (SSOT) approach to minimize redundant instructions.
1. Download the files
Complete Development Agent Library
16 Markdown files · .NET · C# · MonoGame · READMERecommended version

Download complete agent library (.zip)

README Agent Extension
Only the new agent and two updated files

Download README agent extension (.zip)

Individual files
File	Status
Agent-Repository-Readme.md	New
AGENTS.md	Updated
AGENT-Dotnet-CSharp-TechnicalDocumentationAndManuals.md	Updated

All other existing agents remain byte-for-byte unchanged.
2. README agent responsibilities
The new agent contains approximately 948 words of instructions covering the following areas.
Area	Responsibilities
Repository discovery	Identify the project's purpose, features, audience, dependencies and maturity
Content organization	Select appropriate sections and establish a logical reading order
GitHub presentation	Markdown rendering, headings, badges, screenshots and relative links
Accessibility	Alternative text, meaningful links, heading hierarchy and accessible media
Installation	Accurate prerequisites, installation and setup instructions
Build instructions	Verified build, run and configuration commands
Usage	Practical examples, gameplay controls and essential functionality
Project status	Accurate descriptions of implemented and planned features
Contribution	Existing contribution guidelines, issue reporting and support channels
Licensing	Verified license information, credits and third-party attribution
MonoGame	Framework-specific prerequisites, content pipeline and platform requirements
Verification	Validate links, commands, images, version requirements and factual claims

3. Recommended README structure
Rather than forcing every project to use an identical README template, the agent selects sections according to the project's requirements.
README.md


Project Name
Concise description of the project and its purpose.Build status

Release

License


Optional screenshot or gameplay preview
Overview
Purpose, features and intended audience.
Getting Started
Installation or instructions for playing the game.
Prerequisites
Required SDKs, tools and dependencies.
Building from Source
Reproducible setup and build instructions.
Usage
Examples, commands or gameplay controls.
Documentation
Links to detailed project documentation.
Contributing
Contribution and issue reporting guidelines.
License and Credits
Licensing, acknowledgments and asset attribution.

Illustrative structure. Sections, badges and media are included only when relevant and supported by repository evidence.
The agent discourages unnecessary boilerplate, empty sections, excessive badges, unverified claims and duplication of information already available in other documentation.
4. MonoGame-specific instructions
For MonoGame repositories, the README agent considers:
- MonoGame version and graphics backend.
- .NET 11 and C# 15 requirements, when confirmed by project configuration.
- Supported operating systems and platforms.
- MonoGame Content Builder (MGCB) requirements.
- Content pipeline and asset compilation.
- Native dependencies and required development tools.
- Installation and gameplay instructions for players.
- Build and debugging instructions for developers.
- Keyboard, mouse and controller controls.
- Game screenshots and gameplay demonstrations.
- Third-party graphics, music, fonts and asset licensing.
An important distinction is made between playing the game and building the game from source. Players should not need to navigate extensive developer-oriented instructions to understand how to install and play a released game.
5. Strict operational boundaries
Like your XML Documentation and Project Flowcharts agents, the README agent has a narrowly defined scope.
Operation	Permitted
Read repository source code	Yes
Inspect project configuration	Yes
Create the root README.md	Yes
Update the root README.md	Yes
Review the root README.md	Yes
Reference existing screenshots	Yes
Modify other README.md files	No
Modify source code	No
Modify project configuration	No
Modify screenshots or game assets	No
Modify LICENSE or CONTRIBUTING.md	No
Modify repository settings	No
Create additional documentation files	No

The agent can recommend changes to other files, but cannot implement them under its README-only scope.
6. Avoiding repetition
I've reviewed the existing master and Technical Documentation and Manuals agent to prevent overlapping responsibilities.
Instruction	Authoritative agent
Shared engineering standards	AGENTS.md
General technical writing	Technical Documentation and Manuals
General Markdown accessibility	Technical Documentation and Manuals
Root README organization and presentation	Repository README
GitHub-specific README accessibility	Repository README
Project diagrams	Project Flowcharts
MonoGame framework requirements	MonoGame Core
Asset compilation requirements	MonoGame Content Pipeline
Platform distribution requirements	MonoGame Testing, Debugging and Deployment

The Technical Documentation and Manuals agent has been updated to explicitly defer root README tasks to the new specialist.

The README agent references existing technical writing standards rather than copying them into its own instructions.
7. Updated agent library architecture
AGENTS.md
Master instructions and agent routing

.NET / C#
8 specialists
Architecture and Planning

Coding

Tests and Debugging

Code Formatting

XML Documentation

Technical Documentation

Project Flowcharts

Janitor


MonoGame
6 specialists
Core

Graphics and Rendering

Content Pipeline

Input and Audio

Gameplay and Systems

Testing, Debugging and Deployment


Repository Documentation

New

Repository README
Shared across all project types


16 files: one master and 15 specialist agents.
8. Reference material
The new agent includes references to all three resources you provided:
Resource	Intended purpose
GitHub — About READMEs	Repository README conventions
GitHub — 5 tips for making your GitHub profile page accessible	Transferable accessibility practices
Awesome README	Examples and presentation inspiration

The agent is instructed to use community examples as inspiration rather than blindly copying their contents or formatting.

Source limitation: Web access is disabled in this session, so I could not directly inspect the current contents of these three resources. The agent is based on established README, Markdown and accessibility practices and includes the supplied links for future reference and verification.
9. Validation
Exactly one new specialist agent created.

Master AGENTS.md updated.

All six MonoGame specialists retained unchanged.

Overlapping technical documentation responsibilities resolved.

All 13 unaffected specialist agents preserved byte-for-byte.

Internal Markdown file references verified.

Markdown code fences verified.

Both ZIP archives passed integrity checks.

No provider-specific configuration introduced.

Original agent library preserved.


The new agent has not been behaviorally tested against individual AI providers or used to generate a README for an actual MonoGame repository.

I recommend keeping this agent separate from the MonoGame specialists because writing an effective repository README is a transferable responsibility, regardless of the underlying framework.

Download the complete, updated 16-file agent library