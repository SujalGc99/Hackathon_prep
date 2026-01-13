# 🧠 Claude Code Prompts

## 1. Large Context Refactoring
**Goal**: Leveraging 200k+ token window.

> "I am going to paste my entire project structure below.
> [Paste file tree and contents using a script or repo-to-text tool].
> **Task**: Access the 'UserAuth' flow.
> It currently uses local state. Refactor the entire flow to use Redux Toolkit, ensuring all files (actions, reducers, store, components) are updated consistently.
> Output the full content of every changed file."

## 2. Architecture Review
**Goal**: High-level system design.

> "Based on the codebase provided above:
> 1. Draw a text-based diagram of the current data flow.
> 2. Identify 3 potential bottlenecks if we scale to 10k users.
> 3. Suggest a folder restructure to improve maintainability."

## 3. Documentation Generation
**Goal**: Comprehensive docs.

> "Read the entire `src/` directory.
> Generate a `DEVELOPERS.md` file that explains:
> - How the app boots up.
> - The core abstractions.
> - A glossary of domain-specific terms used in the code."
