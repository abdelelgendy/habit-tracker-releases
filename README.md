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

| Today window | Daily overview |
|---|---|
| ![Today](docs/today-window-preview.png) | ![Daily overview](docs/daily-overview-preview.png) |

![Dashboard](docs/dashboard-preview.png)

## What it does

- **Tray icon** next to the clock: **green** under 3 h of screen time today, **yellow** up to 4 h,
  **red** after that. Hover it for today's numbers, click it for your dashboard.
- **Screen-time card** every 30 minutes of total screen time.
- **Break card** after 30 minutes non-stop (red after 45), with one quick stretch. Being away 5+ minutes counts as a break.
- **Gaming card** at 1 h 30 m and again at your max (2 h).
- **Goals that add up**: Social, Entertainment and Late night 30 min each, Gaming 2 h, 1-2 h of
  productive time (job applications and Claude count), a 30-40% productive share and 1-2 breaks an
  hour. Every cap plus the minimum productive time adds up to your 4 h limit; aim for a 3 h average.
- **Breaks you take on your own count**, in three sizes: 1, 3 and 5+ minutes. A short break pushes
  the next card back; 5+ minutes is a real break. Cards wait for a pause in your typing.
- **Daily overview** of yesterday when you start your day (after you sleep, not at 2 AM): a score out of 100,
  your last 7 days, whether you're improving or slipping vs last week and on what, and one thing to
  focus on today.
- **Days start at midnight**, so late nights count toward the day they happen on, with each day
  split into midnight–noon and noon–midnight.
- **Live dashboard** in its own window: the answer first (today's screen time vs your goal), then
  what you're doing right now, goals and streaks, breaks, an hourly chart and timeline with hover
  details, top apps and websites, and a sortable day-by-day table.
- **Calm dark design** across every window: white numbers, colour only where it means something
  (green on track, amber close, red over).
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
