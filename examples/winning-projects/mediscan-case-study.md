# 🏆 Winning Project: "MediScan"

**Achievement**: Grand Prize at HealthHacks 2024 ($10,000)

## 💡 The Idea
A mobile app that uses computer vision to read handwritten doctor prescriptions and convert them to digital text, checking for drug interactions.

## 🛠️ The Tech Stack
*   **Frontend**: React Native (Expo)
*   **Backend**: Python (FastAPI)
*   **AI**: Google Cloud Vision API + GPT-4 (for interpretation)
*   **Database**: Firebase

## ⏱️ The Timeline
*   **Hour 0-4**: Brainstorming. Decided to pivot from "Hospital Bed Finder" to "Prescription Reader" because it was easier to demo visually.
*   **Hour 4-12**: Built the MVP. Camera capture -> API call.
*   **Hour 12-20**: Polished the UI. Added a "Warning: Drug Interaction" feature using a simple if/else check on a hardcoded list of bad drugs.
*   **Hour 20-24**: Pitch prep.

## 🔑 Success Factors
1.  **Visual Demo**: Watching the app scan a messy handwritten note and turn it into clean text was "Magic".
2.  **Solves a Real Pain**: Everyone hates reading doctors' handwriting.
3.  **Simple Stack**: Used pre-built APIs (Google Vision) instead of training a custom OCR model.

## 🎓 Lessons Learned
*   "We wasted 3 hours trying to train Tesseract.js. We should have just used Google Cloud Vision from minute 1."
