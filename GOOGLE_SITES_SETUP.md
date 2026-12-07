# Gratify — Google Sites Setup Guide

Everything in `d:\Gratify\` is ready to embed directly into your Google Site with zero external hosting or backend required.

## Files Included
- `gratify-google-site-embed.html` — The complete self-contained **Gratify** web app (opens directly into the **Gratify Goal Coach Chat Box** to ask about your goal, timeframe, daily hours, feasible times, and burnout pace, then builds your daily checklist with pop-out focus timers and a hatching pet).
- `gratify-icon.png` — Square text-free app icon for your Google Sites **Site Logo** and **Favicon**.
- `gratify-logo.png` — Full **Gratify** logo with wordmark for banners, headers, or sharing.

---

## 1. Add Gratify as a Full-Page Embed in Google Sites
1. Open your Google Site in edit mode (`sites.google.com`).
2. In the right sidebar, click **Pages** → hover over **`+`** at the bottom → choose **Full page embed**.
3. Name the page **Gratify** (or **Goal Tracker**).
4. Click **Add embed** → switch to the **Embed code** tab.
5. Open `d:\Gratify\gratify-google-site-embed.html` in Notepad/VS Code, press `Ctrl+A` and `Ctrl+C` to copy the entire file, paste it into **Embed code**, and click **Next** → **Insert**.
6. Click **Publish** to make your site live.

> **Tip:** You can also use **Insert → Embed → Embed code** on a normal page and drag the embed box to fill the width and height of the page.

---

## 2. Upload Your Gratify Logo & Favicon
1. In Google Sites, click the **Settings** gear icon (top right) → **Brand images**.
2. Under **Logo**, click **Upload** and choose `d:\Gratify\gratify-icon.png` (or `gratify-logo.png`).
3. Under **Favicon**, click **Upload** and choose `d:\Gratify\gratify-icon.png`.

---

## 3. Backing Up & Moving Your Progress
- Inside the app, progress is saved automatically in your browser (`localStorage`).
- If you want to back up your checklist, notes, and pet—or move them to another device or re-bake them into Google Sites—click **💾 Backup / Export → Export Standalone HTML (with Progress)**.
- That downloads `gratify-backup.html` with your exact state embedded right inside the file; you can open it offline anytime or paste it back into Google Sites.
