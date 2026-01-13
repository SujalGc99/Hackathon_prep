# 🐙 Git Workflow for Hackathons

## 📖 Overview
Merge conflicts are morale killers. This simple workflow prevents them.

## 📋 The "Feature Branch" Strategy

1.  **Main Branch (`main`)**: This is * священ (sacred)*. It should always be deployable.
2.  **Dev Branch (`dev`)**: (Optional) For integration.
3.  **Feature Branches**: Where you work.

### Step 1: Create a Branch
`git checkout -b feature/login-page`

### Step 2: Commit Often
`git commit -m "added login form"`

### Step 3: Pull Before Push
Before you push, always get the latest code.
`git pull origin main`

### Step 4: Merge (Or PR)
In hackathons, Pull Requests (PRs) can slow you down if you wait for reviews.
**Fast Method**:
`git checkout main`
`git merge feature/login-page`
`git push origin main`

## 🚨 Common Pitfalls
**Problem**: Two people editing `App.js` at the same time.
**Solution**: Split work by *Component* or *Page*. "I'll take the Navbar, you take the Footer."

## 💡 Pro Tips
*   **Gitignore**: Ensure `node_modules` is ignored immediately.
*   **Force Push**: NEVER force push (`-f`) on main unless you are 100% sure.
