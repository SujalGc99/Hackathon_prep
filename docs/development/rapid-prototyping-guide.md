# ⚡ Rapid Prototyping Guide

## 📖 Overview
The goal of a hackathon is not to write "Clean Code". It is to write "Demo Code". This guide explains the difference.

## ⏱️ Time Required
*   **Read**: 5 minutes
*   **Apply**: Continuous

## 🎯 Learning Objectives
- Understanding the "Smoke and Mirrors" MVP.
- Prioritizing "Happy Path" features.

## 📋 Step-by-Step Guide

### Step 1: Define the "Happy Path"
The "Happy Path" is the specific sequence of clicks the judge will see.
*   **Do**: Build the specific screens for the demo script.
*   **Don't**: Build the "Forgot Password" screen (Judges won't forget their password).
*   **Don't**: Build settings pages or profile editing (boring).

### Step 2: Hardcode the Hard Stuff
If an API integration is complex, fake it.
*   **Situation**: You need to show a graph of user data.
*   **Slow Way**: Build a database, seed it, fetch it via API.
*   **Fast Way**: Create a JSON file `data.json` and import it directly into the Chart component.

### Step 3: Frontend First
Judges vote with their eyes.
*   Spend 60% of time on UI/UX.
*   Spend 30% on Logic.
*   Spend 10% on Backend.

## 🚨 Common Pitfalls
**Problem**: Spending 10 hours setting up a perfect Kubernetes cluster.
**Solution**: Deploy to Vercel in 2 clicks. The judges don't care about your infrastructure.

## 💡 Pro Tips
*   **Zoom In**: During the demo, zoom your browser to 125%. It looks better on a projector/screen share.
