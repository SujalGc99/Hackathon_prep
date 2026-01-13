# 🛠️ Quick Start & Scaffolding Prompts

## 🎯 Purpose
To generate the initial folder structure, configuration files, and "Hello World" boilerplate for a new project in seconds.

## ⚡ Copy-Paste Prompt

```markdown
Act as a Senior DevOps Engineer. I am starting a new hackathon project.

**Tech Stack**: [TECH_STACK] (e.g., Next.js, Tailwind, Supabase)
**Project Name**: [PROJECT_NAME]
**Goal**: [GOAL] (e.g., A minimalist dashboard)

Please perform the following steps:
1. Propose a robust, scalable file structure.
2. Provide the `package.json` dependencies I need to install immediately.
3. Write the content for `readme.md` (project init).
4. Write the content for `.env.example`.
5. Provide the terminal commands to initialize the git repo and install dependencies.

Ensure the structure separates concerns (components vs logic) and is ready for deployment on Vercel.
```

## 🔧 Variables to Customize
*   `[TECH_STACK]`: Your chosen framework (Next.js, Python Flask, etc.)
*   `[PROJECT_NAME]`: Name of your repo.
*   `[GOAL]`: Brief description of what you are building.

## 💡 Pro Tips
*   **Be Specific about Auth**: If you need Auth, mention it in the stack (e.g., "Next.js + Clerk").
*   **Ask for Types**: If using TS, add "Use strict TypeScript" to the prompt variables.

## 🔗 Related Prompts
*   [Frontend Prompts](frontend-prompts.md)
*   [Backend Prompts](backend-prompts.md)
