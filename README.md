# Gratify

An anti-burnout goal planner, focus timer, and practice-evaluated companion tracker designed as a self-contained single-file web application.

## Features
- **Conversational Goal Coach**: Describe your goal, timeframe, daily practice budget, feasible hours, and energy pace to generate a phased daily checklist.
- **Burnout-Safe Pacing & Adaptive Rescheduling**: Caps sprint lengths, inserts recharge breaks, supports Low Energy Mode, and rebalances unfinished tasks across remaining days.
- **Pop-Out Focus Timers**: Circular countdown timer with live browser tab progress, floating corner mini-pill, optional chime & notifications, and post-session check-ins.
- **Practice-Evaluated Companions**: 4 eggs (Prism, Cyber, Verdant, Nebula) holding 20 unique pets that hatch and evolve visually based on Focus, Consistency, Stamina, and Mastery.
- **Portable Backups**: Saves locally with Sandbox-safe fallback plus standalone HTML and JSON export/import.

## Files
- `gratify-google-site-embed.html` — Self-contained application (zero external dependencies, ready for Vercel or Google Sites **Full page embed -> Embed code**).
- `vercel.json` — Routes `/` to `/gratify-google-site-embed.html`.
- `gratify-logo.png` & `gratify-icon.png` — Brand logo and icon assets.
- `GOOGLE_SITES_SETUP.md` — Instructions for embedding in Google Sites.
