# 🐛 Debugging & Crisis Prompts

## 1. Error Analysis
**Goal**: Decode stack traces.

> "I am getting this stack trace in my [Language] app:
> ```
> [Paste Stack Trace]
> ```
> 1. What exactly went wrong?
> 2. Which file/line is the likely culprit?
> 3. Suggest a fix."

## 2. Performance Optimization
**Goal**: Fix slow apps.

> "My [React/Node] application is lagging when [Action, e.g., rendering a large list].
> Analyze this code snippet:
> [Paste Code]
> Suggest 3 specific optimizations (e.g., memoization, virtualization, query optimization) to improve performance. Provide the optimized code."

## 3. Security Vulnerability Check
**Goal**: Patch holes.

> "Review this authentication flow code for common security vulnerabilities (OWASP Top 10):
> [Paste Code]
> Specifically check for:
> - SQL Injection
> - XSS
> - Insecure IDOR
> - Improper Error Handling exposing secrets."

## 4. Cross-Browser Compatibility
**Goal**: Fix CSS on Safari/Mobile.

> "My site looks broken on [Browser/Device, e.g., iOS Safari].
> The issue is [Description, e.g., flexbox not wrapping].
> Here is the CSS:
> [Paste CSS]
> Provide a fix that works across Chrome, Firefox, and Safari, including any necessary vendor prefixes."
