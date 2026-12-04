# Practice Rewind 2026 · prototype

A doctor's year in review for TatvaPractice: a short, music-led story that plays like Instagram stories, on phones and desktop.
This repository is a **built, static prototype for sharing with the team**. Every figure is sample data; nothing connects to a real account.

| Page | What it shows |
| --- | --- |
| `/` | The demo: pick a sample doctor (OPD, IPD, both, very busy, light use, just started, none yet, over 10,000 visits) and jump to any chapter |
| `/story` | The story full screen, as a doctor would see it |
| `/live` | The live flow for one sample hospital: what the server would answer, what the app decides, and the WhatsApp invite opening on a phone |

**Controls.** Tap the right or left edge (phones) or use the arrow keys to move between chapters. Press and hold, the pause button or Space to pause. M mutes, Escape closes.
Sound starts after the first tap or key press, as browsers require.

## Deploy on Vercel

Import the repository, set **Framework preset: Other**, leave the build command empty and the output directory as the root. `vercel.json` sends every page to `index.html`.

## Source

The source lives in the TatvaPractice portal (`src/pages/motionIncap`). This repo holds only the compiled build, so the React Bits components inside are used as part of this application and not redistributed on their own. Third-party notices are in `notices/`.
