# 🔌 API Integrations Guide

APIs make your project look powerful with little effort.

## The "Wrapper" Pattern
Don't call external APIs directly from your React components (CORS issues, security).
**Better**: Create a simple backend route (Proxy).
`Frontend` -> `Your Backend` -> `External API`

## Essential Hackathon APIs (Easy & Free)

### 🧠 AI & NLP
*   **OpenAI**: Text generation, summarization.
*   **Hugging Face**: Free models for almost anything.

### 📍 Maps & Location
*   **Mapbox**: Easier and prettier than Google Maps.
*   **OpenStreetMap**: Completely free.

### 📧 Communication
*   **Twilio / SendGrid**: SMS and Email (Usually have trial credits).
*   **Discord Webhooks**: Easiest way to send notifications. Just POST a JSON payload.

### 💳 Payments
*   **Stripe**: Use "Test Mode". You don't need real money to demo a checkout flow.

## ⚡ Debugging APIs
1.  **Postman / Insomnia**: Test endpoints here first, NOT in your code.
2.  **Console.log**: Log the *entire* response object to see the structure.
3.  **Network Tab**: In Chrome DevTools, look at "Fetch/XHR" to see what is actually being sent/received.
