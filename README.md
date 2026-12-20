# Study Tracker

A universal personal study tracker for exam preparation — one single HTML file, no server, no build step, no dependencies to install. Open `index.html` in any browser and it works, online or offline. All data is saved in the browser's localStorage.

Works for any student, any subjects, any exam: rename, add, or delete subjects in Settings, preload your own chapter lists, set your own daily/weekly targets and exam date.

## Features

- **Dashboard** — exam countdown, today's goals, completed vs total, study time today / this week against editable targets, streak, overall preparation, 7-day chart
- **Daily goals & Plan** — schedule tasks across the next 14 days; subject and chapter are always chosen from dropdowns, never typed; unfinished tasks carry over to the next day automatically; newest tasks first
- **Plan my day** — one tap picks today's subjects by what's furthest behind and fills the daily target
- **Focus timer** — 15 / 30 / 50 / 90 minute presets (30 default) or custom, full-screen mode on Start, break sessions, auto focus/break cycling, recall check + confidence rating, distraction counter, manual time logging, session history with edit/delete
- **Chapter checklists** — chapter lists per subject, tick chapters off, rename chapters, add your own, and a deleted-chapters store with one-click restore for later exams
- **Spaced revision** — topics return for a 10-minute revision after 1, 3, and 7 days
- **Progress analytics** — 14-day chart, subject balance, chapter coverage, low-confidence topics to revisit, weekly report card
- **Sounds** — separate focus-finish and break-finish sounds, each choosable with its own duration (1–30 seconds)
- **Everything editable** — targets, exam date, timer presets, subjects, goals, sessions
- **Backup** — export/import all data as JSON from Settings

## Run it

Double-click `index.html`, or serve the folder with any static host
(GitHub Pages works: Settings → Pages → deploy from `main` branch, root folder).

Your data stays in your browser on that device. Use Settings → Export data (JSON)
to back it up or move it to another browser/PC.

## Tech

Plain HTML, CSS, and JavaScript in a single file. Rubik Bold for timer numbers
(with a bold system-font fallback offline), loaded from Google Fonts when online.
