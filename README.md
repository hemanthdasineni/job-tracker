# Job Application Tracker

Job application tracker built for a B.Tech CSE final-year fresher (MERN stack, GenAI/LLM integration, 2 internships) targeting Full Stack, AI/GenAI, and Testing/SDET roles across Hyderabad, Bengaluru, and Remote.

## Files

- `Job_Application_Tracker.xlsx` — 5-sheet Excel workbook (`Applications`, `Daily Target`, `Weekly Summary`, `Referral Tracker`, `Rules`) with dropdowns, conditional formatting, auto-calculated 7-day follow-up dates, 14-day streak tracking, and weekly analytics chart.
- `Job_Application_Tracker.html` / `index.html` — Interactive web dashboard mirroring all 5 sheets with **Cloud Firestore** real-time database sync and `localStorage` offline fallback.

## Connect Cloud Firestore (Single-User Setup)

1. Open [Firebase Console](https://console.firebase.google.com/), create a project, and enable **Firestore Database**.
2. Go to **Project Settings → Your apps → Web (`</>`)** and copy your `firebaseConfig` snippet.
3. Open `index.html` (or your GitHub Pages URL), click **Connect Firebase**, paste your `firebaseConfig`, and click **Save & Connect**.
4. Optional: click **Push Local Rows to Firestore** in the modal to upload your existing rows into Firestore collections (`applications`, `referrals`, `settings/weeklyTargets`).
