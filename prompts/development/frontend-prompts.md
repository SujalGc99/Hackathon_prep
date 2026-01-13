# 🎨 Frontend Development Prompts

## 🎯 Purpose
To generate responsive, accessible, and beautiful UI components and layouts.

## ⚡ Copy-Paste Prompt: Component Generator

```markdown
Act as a Senior Frontend React Developer. Create a [COMPONENT_NAME] component.

**Framework**: [TECH_STACK] (e.g., React + Tailwind CSS)
**Style**: [STYLE] (e.g., Modern, Glassmorphism, Brutalist)
**Features**:
- [FEATURE_1] (e.g., Responsive mobile view)
- [FEATURE_2] (e.g., Loading state skeleton)
- [FEATURE_3] (e.g., Error handling visual)

Requirements:
1. Use functional components with Hooks.
2. Ensure full accessibility (ARIA labels).
3. Use a "mobile-first" approach for CSS.
4. Output the full code in a single code block.
```

## ⚡ Copy-Paste Prompt: Page Layout

```markdown
Act as a UI/UX Engineer. Build a [PAGE_TYPE] page layout.
**Context**: This is for a [APP_TYPE] application.
**Sections Needed**:
1. Sticky Header
2. Hero Section with CTA
3. Grid of Cards (Features)
4. Footer

Use [CSS_LIBRARY] for styling. Ensure the layout handles overflow correctly and is responsive.
```

## 🔧 Variables to Customize
*   `[COMPONENT_NAME]`: Card, Navbar, Modal, etc.
*   `[STYLE]`: Aesthetic preference.
*   `[CSS_LIBRARY]`: Tailwind, Styled-components, CSS modules.

## 💡 Pro Tips
*   **Skeleton Loading**: Always ask for a "Skeleton state" to improve perceived performance during demos.
*   **Mock Data**: Ask the AI to "include a mock data array" so you can render the component immediately without an API.
