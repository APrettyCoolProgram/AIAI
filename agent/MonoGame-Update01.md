I've completed a cross-file review of all 15 agent files, focusing on eliminating repetition within the six MonoGame agents and between the MonoGame agents and the existing .NET/C# agents.

The library continues to follow the **Single Source of Truth (SSOT)** principle: each instruction has one authoritative location.

## **1. Download the revised library**

## **Deduplicated .NET/C# and MonoGame Agent Library**

15 Markdown files · Updated master AGENTS.md · Recommended version

Download complete agent library (.zip)

## **Deduplicated MonoGame Extension**

Six revised MonoGame agents and updated master AGENTS.md

Download MonoGame extension (.zip)

You can also download the updated master AGENTS.md separately.

## **2. Reduction in size**

Original MonoGame agents

# **2,761**

Words

Revised MonoGame agents

# **2,553**

↓ 7.5% reduction

| MonoGame agent                    | Original words | Revised words | Reduction |
| --------------------------------- | -------------- | ------------- | --------- |
| Core                              | 510            | 476           | 6.7%      |
| Graphics and Rendering            | 452            | 398           | 11.9%     |
| Content Pipeline                  | 398            | 348           | 12.6%     |
| Input and Audio                   | 436            | 427           | 2.1%      |
| Gameplay and Systems              | 449            | 402           | 10.5%     |
| Testing, Debugging and Deployment | 516            | 502           | 2.7%      |
| **Total**                         | **2,761**      | **2,553**     | **7.5%**  |

Core

510 → 476

Graphics and Rendering

452 → 398

Content Pipeline

398 → 348

Input and Audio

436 → 427

Gameplay and Systems

449 → 402

Testing, Debugging and Deployment

516 → 502

Original

Revised

The reduction is smaller than the previous .NET/C# deduplication because the MonoGame agents were already designed with distinct responsibilities.

I prioritized preserving useful technical details over achieving an arbitrary reduction in file size.

## **3. Repetition addressed**

| Instruction category                       | Authoritative agent                        |
| ------------------------------------------ | ------------------------------------------ |
| General development standards              | Master AGENTS.md                           |
| Project configuration discovery            | Master AGENTS.md                           |
| General resource disposal                  | .NET Coding                                |
| Authorization and scope restrictions       | Master AGENTS.md                           |
| Framework and backend discovery            | MonoGame Core                              |
| Game lifecycle and timing                  | MonoGame Core                              |
| Game-thread ownership                      | MonoGame Core                              |
| Framework-owned resources                  | MonoGame Core                              |
| Asset loading and caching                  | MonoGame Content Pipeline                  |
| Content-managed resource ownership         | MonoGame Content Pipeline                  |
| Asset processing and alpha conventions     | MonoGame Content Pipeline                  |
| Rendering and coordinate transformations   | MonoGame Graphics and Rendering            |
| GPU resource management                    | MonoGame Graphics and Rendering            |
| Input sampling and consumption             | MonoGame Input and Audio                   |
| Audio playback and lifecycle               | MonoGame Input and Audio                   |
| Simulation and gameplay rules              | MonoGame Gameplay and Systems              |
| World coordinates and simulation units     | MonoGame Gameplay and Systems              |
| General testing methodology                | .NET Tests and Debugging                   |
| Game-specific testing methodology          | MonoGame Testing, Debugging and Deployment |
| Game profiling and performance measurement | MonoGame Testing, Debugging and Deployment |
| Platform packaging and distribution        | MonoGame Testing, Debugging and Deployment |

## **4. Changes to individual agents**

### **MonoGame Core**

Consolidated framework-wide responsibilities, including lifecycle, timing, threading, framework discovery and resource ownership.

Removed redundant instructions concerning general architecture, specialist selection and input consumption.

### **MonoGame Graphics and Rendering**

Removed overlapping instructions concerning asset loading, shared resource disposal, simulation ownership and performance measurement.

Retained rendering-specific instructions, including SpriteBatch, rendering passes, shaders, graphics states, GPU buffers and camera transformations.

### **MonoGame Content Pipeline**

Removed repeated general build policies, authorization requirements and generated-file restrictions.

Retained MonoGame-specific asset processing, MGCB configuration, XNB files, content caching and custom content readers and writers.

### **MonoGame Input and Audio**

Consolidated overlapping instructions regarding coordinate transformations, focus handling, application suspension and asset loading.

Retained device-specific input and audio behavior.

### **MonoGame Gameplay and Systems**

Removed redundant architecture references, lifecycle guidance, testing methodology and repeated descriptions of MonoGame's capabilities.

Retained game-specific design and implementation requirements.

### **MonoGame Testing, Debugging and Deployment**

Consolidated repeated framework discovery, testing policies, build instructions and verification requirements.

This agent now owns game-specific profiling methodology, including distinctions between CPU submission time, GPU execution time, frame timing and presentation limits.

## **5. Updated master agent**

The master `AGENTS.md` now explicitly establishes which MonoGame specialist owns each subsystem and instructs the AI not to repeat discovery or verification simply because multiple agents are active.

Shared instructions are inherited rather than copied into each specialist.

## **6. Intentional overlap**

A small amount of conceptual overlap remains where different agents address different aspects of the same responsibility.

For example:

- **Core:** establishes when game updates occur.
- **Gameplay:** determines what the simulation does during an update.
- **Input and Audio:** determines how input is sampled and consumed.
- **Graphics:** determines how the resulting game state is rendered.
- **Testing:** determines how these interactions are verified.

These are complementary responsibilities rather than redundant instructions.

Similarly, subsystem-specific verification cases remain in their owning agents, while general testing and game-wide verification methodology are centralized.

## **7. Validation**

Reviewed all 15 existing agent files.

Revised all six MonoGame specialist agents.

Updated the master AGENTS.md.

Preserved all eight .NET/C# specialists byte-for-byte.

Verified internal Markdown file references.

Verified balanced Markdown code fences.

Verified both ZIP archives.

Preserved the original agent library separately.

This was a structural and semantic review of the existing instructions, not a live test against MonoGame projects or individual AI providers. Current MonoGame API and version compatibility were not independently reverified.

I recommend using this revised library going forward. It maintains the technical depth of the original agents while reducing redundant instructions, improving responsibility separation and making future maintenance easier.

**Download the complete deduplicated .NET/C# and MonoGame Agent Library**