# 🐛 Bug Fix Prompts

## 🎯 Purpose
To solve critical errors without understanding the root cause (patching the symptom).

## ⚡ Copy-Paste Prompt: The "Band-Aid" Fix

```markdown
I have a critical bug in this function:
[PASTE_CODE_BLOCK]

**Error Message**: [ERROR_MESSAGE]
**Behavior**: The app crashes when [ACTION].

I do not have time for a perfect refactor.
Give me a "defensive programming" fix (e.g., try/catch block, optional chaining, or fallback value) that prevents the crash and allows the user to continue, even if the data is missing.
```

## 🔧 Variables to Customize
*   `[PASTE_CODE_BLOCK]`: The specific function causing grief.
*   `[ERROR_MESSAGE]`: "Cannot read property 'map' of undefined".

## 💡 Pro Tips
*   **Silence is Golden**: In a demo, a silent failure (nothing happens) is often better than a giant red error screen.
