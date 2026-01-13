# 🤖 GitHub Copilot Prompts

## 1. Inline Code Generation
**Goal**: Triggering the right suggestion.

> `// Function to fetch user data from API, retry 3 times on failure, and cache the result for 5 minutes`
> `const fetchUser = async (userId) => {`
> *(Wait for autocomplete)*

## 2. Test Generation
**Goal**: TDD speedrun.

> `// Write a test suite for the 'calculateTotal' function covering edge cases: negative numbers, zero, and floating point errors`
> `describe('calculateTotal', () => {`

## 3. Explaining Code (Copilot Chat)
**Goal**: "What does this do?"

> Highlight code block -> Right Click -> Copilot -> "Explain this"
> **Custom Prompt**: "Explain this regex pattern in simple English."

## 4. Converting Code
**Goal**: Migration.

> Highlight Python code -> "Translate this function into TypeScript."
