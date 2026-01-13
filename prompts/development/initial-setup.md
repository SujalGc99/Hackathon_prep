# 🏗️ Initial Setup Prompts

## 1. Project Scaffolding
**Goal**: Generate the folder structure and initial configuration files.

> "Act as a Senior DevOps Engineer. I need to scaffold a new project using [Tech Stack, e.g., Next.js, Node.js, Typescript].
> 1. Propose a scalable usage-driven folder structure ensuring separation of concerns.
> 2. Create the `package.json` with essential dependencies for linting, testing, and formatting.
> 3. Provide the terminal commands to create this structure and install dependencies."

## 2. Environment Configuration
**Goal**: Set up `.env` files safely.

> "I am building a [Type of App] that connects to [External Services, e.g., MongoDB, Stripe].
> Create a `.env.example` file listing all necessary environment variables.
> Include comments explaining where to get each key and what value types are expected (e.g., connection string vs API key)."

## 3. Git Repository Initialization
**Goal**: Clean git setup.

> "Generate a `.gitignore` file optimized for a [Tech Stack] project.
> Ensure it excludes system files (Mac/Windows), dependency folders (node_modules), and environment secrets (.env).
> Then, give me the sequence of git commands to initialize the repo, add files, and make the first commit adhering to conventional commits."
