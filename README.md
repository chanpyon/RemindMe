# Remind Me Again?

A simple reminders web app for iPhone that works offline. It's plain HTML, CSS and JavaScript with no accounts, backend or build step. It's hosted on GitHub Pages and installed to the Home Screen.

## Features

Add a reminder with one of five due-date presets. All times are Central.

- **Today:** today at 8:00 PM
- **Tomorrow:** tomorrow at 12:00 PM
- **This Week:** Friday of this week at 12:00 PM
- **This Month:** the last day of the month at 12:00 PM
- **Custom:** any date from a calendar, starting at today at 8:00 PM

You can tap the time under any reminder to change it.

View Reminders has three filters: Today, This Week and This Month. Each filter includes the shorter ones, so today's reminders also show in This Week and This Month. Reminders are grouped by day under headers like "Today 12/15", "Tomorrow 12/16" and "Thursday 12/17". Anything past due and not done shows under Overdue. Reminders due after this month sit behind a "Show later reminders" button.

Tap a reminder's bubble to mark it done. Swipe a reminder right to left to change its text, date or time, or to delete it.

To make a reminder repeat, tap **Recurring?** in the editor. Pick how often with the − and + buttons and the Days / Weeks / Months switch. A line under it spells out the schedule, such as "Repeats every 2 weeks on Wednesdays at 8:00 PM." When you check off a recurring reminder, the next one shows up right away, counted from the due date. If you're behind, it skips ahead to today or later. Monthly reminders keep their day of the month, and shorter months use their last day. Reminders made with the This Month preset repeat on the last day of each month. Recurring reminders show a ↻ next to their time.

Done reminders move to the Completed page, which you open with the green check button next to the + in View Reminders. They're grouped by the day you finished them and stay for 30 days. Tap a green check to move a reminder back to your list, or tap Clear All to delete them all for good. Moving a recurring reminder back also removes the next one it created.

The home screen shows how many reminders are due today and this week. Tap either count to open that filter.

The share button in View Reminders exports the current filter as an `.ics` calendar file. "Add to Calendar" in the edit screen exports a single reminder. Apple Calendar, Google Calendar and Outlook can all import the file. Each reminder becomes a 15-minute event at its due time with an alert, and recurring reminders come over as repeating events. It's a one-time copy, so later changes in the app don't update the calendar.

The app uses a dark theme with a purple accent.

A week runs from Saturday 12:00 AM to Friday 11:59 PM.

## Files

| File | Purpose |
|---|---|
| `index.html` | The whole app (markup, styles, script) |
| `manifest.webmanifest` | App name, icons and colors for Add to Home Screen |
| `sw.js` | Service worker for offline use |
| `apple-touch-icon.png`, `icon-192.png`, `icon-512.png` | App icons |
| `README.md` | This file |

## Install

1. Upload all files to a GitHub repo.
2. In the repo, go to **Settings → Pages**, set the source to the `main` branch (root), and save.
3. Open the Pages link in **Safari** on your iPhone.
4. Tap **Share → Add to Home Screen**. The icon's label is "Remind Me", since longer names get cut off under the icon.

## Shortcut links

Add these to the end of the app's address to open a screen directly:

- `#today`, `#week`, `#month`: View Reminders on that filter
- `#done`: the Completed page
- `#add`: the + Reminder options

## Updating

After changing `index.html`, bump `VERSION` in `sw.js` (for example `remindme-v14` → `remindme-v15`) so phones download the new copy. If the old version still shows, close the app fully and reopen it.

## Data

Reminders are saved in the browser's local storage on that device only. They don't sync between devices, and deleting the Home Screen app or clearing Safari website data erases them.
