# 🧩 Component Design Prompts

## 🎯 Purpose
To create specific, isolated UI elements with polish.

## ⚡ Copy-Paste Prompt: Complex Component

```markdown
Act as a Design Systems Engineer. Build a [COMPONENT] component.

**Requirements**:
- **Visuals**: Use Tailwind CSS. Add hover states, focus rings, and active states.
- **Interactivity**: (If applicable) It should handle clicks/toggles smoothly.
- **Variants**: Provide a 'Primary', 'Secondary', and 'Destructive' variant.
- **Accessibility**: Support keyboard navigation.

Example context: This is a "Pricing Card" that needs to highlight the "Best Value" tier.
```

## 🔧 Variables to Customize
*   `[COMPONENT]`: "Button", "Dropdown Menu", "Modal", "Toast Notification".

## 💡 Pro Tips
*   **State Management**: Ask the AI to "include the React state logic" so the component actually works when you paste it (e.g., opening/closing the modal).
