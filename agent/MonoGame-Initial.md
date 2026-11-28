# **MonoGame Development Agent Library**

I recommend adding **six MonoGame specialist agents** to your existing deduplicated .NET/C# agent library.

MonoGame has enough framework-specific development requirements to justify separate agents, particularly around the game loop, graphics, content pipeline, input, audio, and platform compatibility. Keeping these responsibilities separate will also make the library easier to expand as your games become more sophisticated.

## **1. Proposed MonoGame agents**

| Agent filename                                    | Responsibilities                                                                                 |
| ------------------------------------------------- | ------------------------------------------------------------------------------------------------ |
| `Agent-MonoGame-Core.md`                          | Framework conventions, game lifecycle, game loop, timing, game states and resource ownership     |
| `Agent-MonoGame-GraphicsAndRendering.md`          | SpriteBatch, 2D/3D rendering, cameras, shaders, effects, render targets and graphics performance |
| `Agent-MonoGame-ContentPipeline.md`               | MGCB, content loading, textures, fonts, models, effects and asset management                     |
| `Agent-MonoGame-InputAndAudio.md`                 | Keyboard, mouse, gamepad, touch, input state management, sound effects and music                 |
| `Agent-MonoGame-GameplayAndSystems.md`            | Entities, scenes, collision detection, animation, tilemaps, UI, simulation and gameplay systems  |
| `Agent-MonoGame-TestingDebuggingAndDeployment.md` | Game-specific testing, graphics diagnostics, profiling, platform compatibility and distribution  |

These agents will **supplement rather than replace** your existing .NET/C# specialists.

For example, the graphics agent will define how to manage `SpriteBatch` rendering, but it will not repeat general C# exception handling, asynchronous programming, XML documentation, formatting or coding standards.

## **2. Framework and language compatibility**

The intended development baseline is:

[GitHub - MonoGame/MonoGame: One framework for creating powerful cross-platform games.](https://images.openai.com/static-rsc-4/dch9fVwWGCg60aYO46DtSDg_m4i0-J-IKn167PEkxOyq1NhFXbt8yyi94DqROA1vSiCXKJVcELMbujmDLOOzrhrh0n7kxjSAy1FVx_BNLFCRufKmJUTW6GyZ9qndilkmoV8Or8kdlevW_77QDL701myIZ7MyRmgoJRtWhuHEhZM?purpose=inline)

**MonoGame**

Game development framework

Project-pinned version

**.NET**

**.NET 11**

Target development platform

**C#**

**C# 15**

Target programming language

The agents should not assume every MonoGame package, content pipeline tool or platform backend supports a particular .NET release. They must inspect the installed SDK, project configuration, MonoGame package versions, graphics backend and tooling before making version-specific recommendations.

That allows you to target .NET 11 and C# 15 without encouraging the AI to invent unsupported APIs or silently change project dependencies.

## **3. Download the completed agent library**

## **Complete .NET/C# and MonoGame Agent Library**

15 Markdown files · Updated master · All existing and new specialists

Download complete agent library (.zip)

## **MonoGame Agent Extension**

7 Markdown files · Six new agents and updated master

Use this if you already have the deduplicated .NET/C# agent library.

Download MonoGame extension (.zip)

### **Individual files**

AGENTS.md

Updated master instructions and specialist routing.

Agent-MonoGame-Core.md

Framework discovery, lifecycle, timing and resource ownership.

Agent-MonoGame-GraphicsAndRendering.md

2D/3D graphics, rendering passes, shaders and GPU resources.

Agent-MonoGame-ContentPipeline.md

MGCB, asset processing, content loading and management.

Agent-MonoGame-InputAndAudio.md

Input devices, control mapping, music and sound effects.

Agent-MonoGame-GameplayAndSystems.md

Game systems, simulation, entities, collision, animation and UI.

Agent-MonoGame-TestingDebuggingAndDeployment.md

Game testing, diagnostics, profiling, packaging and platform validation.

## **4. Detailed agent coverage**

**MonoGame Core**

- `Game` and `GameComponent` lifecycle
- `Initialize`, `LoadContent`, `Update`, `Draw` and `UnloadContent`
- Fixed and variable timesteps
- Frame-rate-independent simulation
- Game states and screen transitions
- Threading and graphics device ownership
- Framework and backend compatibility
- Official documentation references

**Graphics and Rendering**

- `SpriteBatch` and batching strategies
- 2D and 3D rendering
- Cameras and coordinate transformations
- Virtual resolutions and aspect ratios
- Pixel-perfect rendering
- Blend, sampler, depth and rasterizer states
- Render targets and rendering passes
- Shaders and effects
- GPU resource management
- Graphics performance

**Content Pipeline**

- MonoGame Content Builder (MGCB)
- Content pipeline configuration
- XNB compilation
- Content importers and processors
- Textures, sprite fonts, models and effects
- Asset naming and organization
- `ContentManager` caching and lifetime
- Custom content readers and writers
- Cross-platform asset compatibility
- Asset licensing and distribution

**Input and Audio**

- Keyboard, mouse, gamepad and touch
- Current and previous input states
- Pressed, held and released detection
- Input remapping and action mapping
- Controller dead zones
- Device connection and disconnection
- `SoundEffect` and `SoundEffectInstance`
- `Song` and `MediaPlayer`
- Volume, muting and playback management
- Application focus and suspension

**Gameplay and Systems**

- Entity and component design
- Entity Component System (ECS) considerations
- Game simulation and state machines
- Collision detection and response
- Movement and physics considerations
- Tilemaps and world coordinates
- Sprite animation
- Game UI and accessibility
- Inventory, combat, card rules and progression
- Save games and serialization
- Reproducible simulation and randomness

**Testing, Debugging and Deployment**

- Device-independent game logic testing
- Graphics and audio integration testing
- Visual regression testing
- Frame-time profiling
- Memory allocation and garbage collection diagnostics
- Rendering and content-loading diagnostics
- DesktopGL and WindowsDX considerations
- Platform-specific dependencies
- Release packaging
- Target-platform verification

## **5. Updated agent library architecture**

The library now consists of three levels: shared instructions, general development specialists and framework-specific specialists.

15 files: one master, eight general specialists and six MonoGame specialists.

The master agent automatically directs the AI toward the relevant combination of instructions when it follows the routing policy.

### **Examples of agent selection**

| Development task               | General specialist        | MonoGame specialist                                  |
| ------------------------------ | ------------------------- | ---------------------------------------------------- |
| Design a game architecture     | Architecture and Planning | Core, Gameplay and Systems                           |
| Implement a camera             | Coding                    | Core, Graphics and Rendering                         |
| Create a card battle system    | Coding                    | Core, Gameplay and Systems                           |
| Fix a texture-loading error    | Tests and Debugging       | Core, Content Pipeline                               |
| Implement controller support   | Coding                    | Core, Input and Audio                                |
| Diagnose rendering stutter     | Tests and Debugging       | Core, Graphics and Rendering, Testing and Deployment |
| Document the game loop         | Project Flowcharts        | Core                                                 |
| Create an end-user game manual | Technical Documentation   | Relevant gameplay modules                            |
| Clean up unused game resources | Janitor                   | Core, relevant resource-owning modules               |

## **6. MonoGame-specific design principles**

I included several important rules that distinguish MonoGame development from ordinary .NET application development.

### **Game loop and timing**

Simplified lifecycle. Actual framework scheduling may execute multiple updates per draw or skip drawing.

The Core agent explicitly prevents the AI from assuming that `Update()` and `Draw()` always execute at the same frequency.

### **Separation of responsibilities**

The agents establish the following ownership model:

| Responsibility                   | Owner                             |
| -------------------------------- | --------------------------------- |
| Authoritative gameplay state     | Gameplay systems                  |
| Simulation timing                | Core                              |
| Hardware input sampling          | Input and Audio                   |
| Interpretation of player actions | Gameplay and Systems              |
| Screen and world transformations | Graphics and Rendering            |
| Drawing game objects             | Graphics and Rendering            |
| Loading and caching assets       | Content Pipeline                  |
| Playing music and sounds         | Input and Audio                   |
| Game-specific profiling          | Testing, Debugging and Deployment |

This encourages testable game logic without unnecessarily coupling it to rendering, input devices or audio hardware.

### **Resource ownership**

The agents distinguish between resources owned by the framework, resources managed by `ContentManager`, and resources created manually by the application.

This is especially important for textures, render targets, vertex buffers, index buffers, effects, sound instances and other disposable resources.

### **Avoiding unnecessary frameworks**

The agents are instructed not to introduce the following automatically:

- Entity Component System frameworks
- Third-party physics engines
- Dependency injection containers
- UI frameworks
- Scene management libraries
- Networking frameworks
- External tilemap libraries
- Additional NuGet dependencies

MonoGame provides lower-level game development primitives. Additional abstractions should be introduced when the game's requirements justify them, rather than being treated as mandatory.

## **7. Avoiding repeated instructions**

Following your previous request, the new agents use the same **Single Source of Truth** approach as the existing library.

| Instruction                         | Authoritative location                 |
| ----------------------------------- | -------------------------------------- |
| General engineering standards       | `AGENTS.md`                            |
| C# syntax and coding practices      | Existing Coding agent                  |
| General testing methodology         | Existing Tests and Debugging agent     |
| Code formatting                     | Existing Code Formatting agent         |
| XML documentation                   | Existing XML Documentation agent       |
| Technical documentation             | Existing Technical Documentation agent |
| Mermaid diagrams                    | Existing Project Flowcharts agent      |
| General technical debt remediation  | Existing Janitor agent                 |
| MonoGame lifecycle and threading    | MonoGame Core                          |
| MonoGame graphics performance       | Graphics and Rendering                 |
| Content lifetime and caching        | Content Pipeline                       |
| Game-specific profiling methodology | Testing, Debugging and Deployment      |

The six new MonoGame agents contain approximately **2,761 words of framework-specific instructions**. Limited cross-references and scope declarations are intentional, but general .NET/C# standards have not been copied into them.

All eight existing general specialist files remain byte-for-byte unchanged from the deduplicated library.

## **8. Additional MonoGame agents worth considering**

I would not add these immediately, but they could become valuable as your game projects grow.

| Potential agent                              | When to introduce it                                            |
| -------------------------------------------- | --------------------------------------------------------------- |
| `Agent-MonoGame-GameUI.md`                   | Complex menus, HUDs, responsive layouts and accessibility       |
| `Agent-MonoGame-NetworkingAndMultiplayer.md` | Online multiplayer, synchronization and authoritative servers   |
| `Agent-MonoGame-PhysicsAndCollision.md`      | Advanced physics, spatial partitioning and collision systems    |
| `Agent-MonoGame-ShaderDevelopment.md`        | Extensive custom shaders, lighting and post-processing          |
| `Agent-MonoGame-ToolsAndEditors.md`          | Custom level editors, asset editors and development tools       |
| `Agent-MonoGame-GameDesign.md`               | Game mechanics, balancing, progression and gameplay design      |
| `Agent-MonoGame-CardGameSystems.md`          | Trading card games, decks, turns, abilities and rule resolution |

For a trading card game, a dedicated Card Game Systems agent could eventually be especially useful. However, I have kept the current library generic and suitable for any MonoGame project.

## **9. Official references and validation**

The MonoGame Core agent includes all four official references you provided:

- [MonoGame GitHub repository](https://github.com/monogame/monogame?utm_source=chatgpt.com)
- [MonoGame documentation articles](https://docs.monogame.net/articles/?utm_source=chatgpt.com)
- [MonoGame API reference](https://docs.monogame.net/api/?utm_source=chatgpt.com)
- [MonoGame official website](https://monogame.net?utm_source=chatgpt.com)

It instructs the AI to consult the appropriate documentation and repository version when verifying framework behavior.

**Source limitation:** Web access is disabled in this session. I could not directly inspect the current contents of those websites or independently verify the latest MonoGame compatibility with .NET 11 and C# 15. The instructions are based on established MonoGame framework knowledge, with explicit version-verification requirements to avoid unsupported assumptions.

All 15 Markdown files are present in the complete library.

All eight existing general specialists remain unchanged.

The master AGENTS.md includes all six new specialists.

All internal Markdown file references resolve correctly.

All fenced Markdown code blocks are balanced.

Both ZIP archives passed integrity verification.

No provider-specific agent configuration was introduced.

The previous deduplicated library remains unchanged.

The new library has not yet been behaviorally tested across AI providers or against an actual .NET 11 MonoGame project.

I recommend maintaining the complete 15-file library as your standard development instruction set. Its modular structure also makes it possible to add support for other frameworks in the future without duplicating your core .NET and C# instructions.

**Download the complete .NET/C# and MonoGame Agent Library**