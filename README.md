# Habit Tracker for Windows

See how long you're **actually** on your PC and what you spend it on, with reminders to take
breaks. Your data stays on your computer.

## Download

**[Download HabitTracker-Setup.exe](https://github.com/abdelelgendy/habit-tracker-releases/raw/main/HabitTracker-Setup.exe)** and run it.

- Windows 10 or 11. No admin rights needed. Installs in seconds and starts right away.
- Windows may say *"Windows protected your PC"* because the app isn't from a big publisher. Click
  **More info**, then **Run anyway**.
- It updates itself after that. New versions install while you're away from the PC.

![Reminder cards](docs/reminder-cards-preview.png)

| Today window | Dashboard |
|---|---|
| ![Today](docs/today-window-preview.png) | ![Dashboard](docs/dashboard-preview.png) |

## What it does

- **Tray icon** next to the clock: **green** under 2 h 30 of screen time today, **yellow** up to 4 h 30,
  **red** after that. Hover it for today's numbers, click it for your dashboard.
- **Screen-time card** every 30 minutes of total screen time.
- **Break card** after 30 minutes non-stop, with one quick stretch. Being away 5+ minutes counts as a break.
- **Breaks you take on your own count.** Get up before the card comes and it notices; a quick
  2-minute break pushes the next card back; cards wait for a pause in your typing.
- **Live dashboard** in its own window: what you're doing right now and today's total ticking up,
  plus daily totals, a timeline of your day, your typical week, top apps and websites, goals and streaks.
- **Honest numbers**: time away from the keyboard isn't counted. Videos count while sound is
  playing, calls while someone is talking (e.g. Discord while you play on a console), and game
  controllers count as input. It only reads how loud your mic and speakers are, never the audio.

![Live strip](docs/live-strip-preview.png)

## Privacy

Everything is stored on your PC in `C:\Users\<you>\HabitTracker\`. Nothing is uploaded. The only
network request is the update check, which reads `latest.json` on this page.

## Uninstall

*Settings → Apps → Habit Tracker → Uninstall*. Your data stays in `C:\Users\<you>\HabitTracker\`
until you delete that folder.
