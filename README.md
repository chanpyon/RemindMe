# Reminders

A simple, offline reminders web app for iPhone. Plain HTML, CSS and JavaScript: no accounts, no backend, no build step. Hosted on GitHub Pages and installed to the Home Screen.

## Features

- **Quick add** with due-date presets (all times Central):
  - **Today** – today at 8:00 PM
  - **Tomorrow** – tomorrow at 12:00 PM
  - **This Week** – this week's Friday at 12:00 PM
  - **This Month** – last day of the month at 12:00 PM
  - **Custom** – pick any date from a calendar (defaults to today at 8:00 PM)
- Tap the time under any reminder to change it.
- **View Reminders** with Today / This Week / This Month filters
  - Today's reminders also show in This Week and This Month; This Week shows in This Month.
  - Grouped by day: "Today 12/15", "Tomorrow 12/16", "Thursday 12/17", …
  - Unfinished past reminders show under **Overdue**.
  - Reminders past this month sit behind a "Show later reminders" button.
- **Complete:** tap the bubble. An Undo bar shows for a few seconds.
- **Edit:** swipe a reminder right to left to change its text, date or time, or delete it.
- Home screen shows today's and this week's counts; tap either to open that filter.
- Works offline. Dark theme with purple accent.

**Week:** Saturday 12:00 AM to Friday 11:59 PM.

## Files

| File | Purpose |
|---|---|
| `index.html` | The whole app (markup, styles, script) |
| `manifest.webmanifest` | App name, icons and colors for Add to Home Screen |
| `sw.js` | Service worker for offline use |
| `apple-touch-icon.png`, `icon-192.png`, `icon-512.png` | App icons |

## Install

1. Upload all files to a GitHub repo.
2. In the repo, go to **Settings → Pages**, set the source to the `main` branch (root), and save.
3. Open the Pages link in **Safari** on your iPhone.
4. Tap **Share → Add to Home Screen**.

## Shortcut links

Add these to the end of the app's address to open a screen directly:

- `#today`, `#week`, `#month` – open View Reminders on that filter
- `#add` – open the + Reminder options

## Updating

After changing `index.html`, bump `VERSION` in `sw.js` (for example `reminders-v3` → `reminders-v4`) so phones download the new copy. If the old version still shows, close the app fully and reopen it.

## Data

Reminders are saved in the browser's local storage on that device only. They don't sync between devices, and deleting the Home Screen app or clearing Safari website data erases them. Completed reminders are cleared after 7 days.
