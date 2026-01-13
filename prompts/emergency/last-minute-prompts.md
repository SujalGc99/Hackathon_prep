# 🚨 Last Minute Emergency Prompts

## 🎯 Purpose
To salvage a project when things go wrong 1 hour before the deadline.

## ⚡ Copy-Paste Prompt: The "Fake It" Strategy

```markdown
I have 1 hour left. My backend [FEATURE] is broken and I can't fix it.
I need to fake this feature in the frontend for the demo.
**Framework**: [TECH_STACK] (e.g., React)

Write a code snippet that:
1. Intercepts the "Submit" button click.
2. Instead of calling the API, waits 1 second (simulating network).
3. Updates the local state with this hardcoded success data: [MOCK_DATA].
4. Shows a "Success" toast notification.

Make it look exactly like the real thing.
```

## 🔧 Variables to Customize
*   `[MOCK_DATA]`: The JSON object you *wish* your API returned.

## 💡 Pro Tips
*   **Hardcode Everything**: Judges cannot see your database. If the API fails, hardcode the response. A working fake is better than a broken real app.
