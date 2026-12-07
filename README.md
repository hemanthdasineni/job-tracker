# Job Application Tracker

Job application tracker built for a B.Tech CSE final-year fresher (MERN stack, GenAI/LLM integration, 2 internships) targeting Full Stack, AI/GenAI, and Testing/SDET roles across Hyderabad, Bengaluru, and Remote.

## Files

- `Job_Application_Tracker.xlsx` — 5-sheet Excel workbook (`Applications`, `Daily Target`, `Weekly Summary`, `Referral Tracker`, `Rules`) with dropdowns, conditional formatting, auto-calculated 7-day follow-up dates, 14-day streak tracking, and weekly analytics chart.
- `Job_Application_Tracker.html` / `index.html` — Interactive web dashboard mirroring all 5 sheets with **Cloud Firestore** real-time database sync and `localStorage` offline fallback.

## Cloud Firestore Setup

The dashboard is pre-configured to connect automatically to Firebase project **`linkedin-e3a48`** (`applications`, `referrals`, and `settings/weeklyTargets` collections) with `localStorage` fallback.

- You can switch Firebase projects anytime via the **Connect Firebase** button.
- If your Firestore database is empty on first launch, click **Seed 5 Sample Rows to Firestore** in the top banner or add a new application directly.
