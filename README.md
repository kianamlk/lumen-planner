# Lumen Planner

A personal planner that lives in a single HTML file. It covers study sessions, daily tasks, workouts, habits and focus timers, and it uses the Persian (Jalali) calendar for dates.

No account, no server, no build step. Open `index.html` and it works. Everything you enter is stored in your own browser.

<!-- Add your own screenshots here, for example:
![Dashboard](screenshots/dashboard.png)
![Dark mode](screenshots/dark-mode.png)
-->

## Features

**Dashboard**
- Today at a glance: progress ring, quick stats, today's tasks, a day streak and a mini calendar.
- Level and XP bar, with a daily quote.

**Study planner**
- Tasks with subject, priority, date and duration.
- Optional start and end time. If you set both, the duration is calculated for you.
- Filters for pending and completed tasks.

**Daily tasks**
- Priority, category, due date and optional start/end time.
- Filter by time of day (6:00 - 22:00, in two-hour blocks).
- Overdue tasks stay visible until you finish or remove them.

**Workouts**
- Quick-add buttons for common activities, plus your own custom workouts that you can save for next time.
- Plan a workout for any day, with duration, intensity and notes.
- Built-in workout timer with pause, +5 min, finish early, and a rest timer (30 / 60 / 90 s) for sets.
- Weekly goal: number of workouts and active minutes.
- Week overview, workout streak, and a few insights (favorite activity, longest and average session).

**Habits**
- A full Saturday to Friday week on every card, with week navigation.
- Every day, weekdays only or weekends only. Streaks only count the days a habit is scheduled.
- Add, edit and delete habits.

**Focus mode**
- Session types (deep work, study, reading, coding, custom) and presets from 15 to 60 minutes, or type your own length.
- Pick a task to work on, pause or skip, short breaks, daily goal and history.
- A calmer, dimmed screen while a session is running.

**Progress**
- XP for finished tasks, workouts, habit check-ins and focus minutes. Levels grow as you earn more.
- 12 achievements with progress bars.
- A small companion that reacts when you finish things.

**Other**
- Light and dark theme.
- Responsive layout for desktop and phone.
- Backup and restore as a JSON file.

## Running it

The simplest way is to download `index.html` and open it in a browser.

If you use VS Code, you can also run it with the Live Server extension. Use the same address every time (see the note below).

To host it for free, push the repo to GitHub and turn on Pages: **Settings, Pages, Deploy from a branch, `main`**. You get a fixed URL that works on any device.

## Your data

All data is saved in your browser's `localStorage`. Nothing is sent anywhere, and the only external request is the Google Fonts stylesheet.

Because of that:

- Data belongs to one browser and one address. Opening the file from disk, from `localhost:5500` and from a hosted URL gives you three separate copies.
- Private windows and "clear site data" will remove it.
- Two devices do not sync with each other.

Use **Profile & Backup** in the sidebar to download a backup file now and then. You can restore it on any device with **Restore from file**.

The bottom of the sidebar shows when your data was last saved. If it says "Not saving!", the browser is blocking storage.

## Project structure

```
index.html    everything: markup, styles and scripts
README.md
```

Built with plain HTML, CSS and vanilla JavaScript. No dependencies. Fonts (Playfair Display, Nunito, Poppins, Vazirmatn) are loaded from Google Fonts.

## Browser support

Recent versions of Chrome, Edge, Firefox and Safari.

## Ideas for later

- Repeating workouts and tasks
- Persian interface with right-to-left layout
- Optional sign-in and cloud sync
- Sound options for timers

## License

Add a `LICENSE` file if you want others to reuse the code.
