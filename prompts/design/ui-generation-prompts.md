# 🎨 UI Generation & Design Prompts

## 🎯 Purpose
To generate full landing pages, color schemes, and visual assets using AI design tools.

## ⚡ Copy-Paste Prompt: Landing Page (v0.dev / Claude)

```markdown
Act as a UI Designer. Design a high-conversion landing page for: [APP_DESCRIPTION].

**Style**: [STYLE] (e.g., Dark Mode SaaS, Minimalist E-commerce)
**Sections**:
1. Hero: Headline "[HEADLINE]", Subhead, CTA button.
2. Social Proof: "Trusted by X companies".
3. Features: 3-column grid with icons.
4. Pricing: 3 cards (Basic, Pro, Enterprise).
5. Footer.

**Technical Constraints**:
- Use Tailwind CSS utility classes.
- Use Lucide React icons.
- Ensure the Hero section has a compelling visual or gradient background.
```

## ⚡ Copy-Paste Prompt: Logo Conception (Midjourney/DALL-E)

```markdown
A minimalist vector logo for a tech startup called [PROJECT_NAME].
Concept: [CONCEPT] (e.g., A rocket merging with a lightbulb).
Style: Flat design, negative space, geometrical.
Colors: [COLORS] (e.g., Electric Blue and White).
Background: Solid white.
--v 6.0
```

## 🔧 Variables to Customize
*   `[APP_DESCRIPTION]`: "A platform for finding dog walkers."
*   `[STYLE]`: Cyberpunk, Corporate, Playful.

## 💡 Pro Tips
*   **Iterate**: If the design is boring, add "Make it pop with gradients and glassmorphism effects" to your follow-up prompt.
