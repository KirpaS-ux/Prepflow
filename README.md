# PrepFlow

**Turn your lecture backlog into a daily plan.**

PrepFlow is a free study companion for JEE and NEET aspirants who learn from online lectures. It takes the pile of lectures you're behind on and turns it into a realistic schedule for today. It brings each topic back for revision at the right time and tells you honestly whether you're on pace for your exam.

No sign-up, no server, no tracking. Everything stays in your browser.

---

## The problem

Students on online courses rarely fall behind on purpose. They miss a few days, the lectures keep coming, and soon there are 40 unwatched videos and no clear place to start. Typical symptoms:

- **Backlog paralysis.** The list feels too big, so nothing gets started.
- **Lost track of chapters.** Half-finished chapters get abandoned for new ones.
- **No revision system.** Topics watched once are forgotten within weeks.
- **Unrealistic plans.** Daily targets ignore that a 90-minute lecture takes over 2 hours with notes.
- **No honest progress signal.** Nobody knows if they're actually on track until it's too late.

## Features

| Feature | What it does |
|---|---|
| **Backlog Manager** | Add a whole chapter's pending lectures at once (subject, chapter, count, duration, priority). Tick lectures off, change chapter priority, filter and search. |
| **Daily Study Planner** | Builds a timed schedule for today from your available hours, exam date, and pending work, with breaks between blocks. Regenerate any time. |
| **Revision Scheduler** | Finishing a lecture automatically schedules revisions on **Day 1, 3, 7 and 14**. Due and overdue revisions appear on top of your plan. A 14-day calendar shows what's coming. |
| **Progress Dashboard** | Lectures done, backlog hours left, revision completion, today's target, per-subject progress, a 14-day activity chart, and a **pace check** against your exam date. |
| **Focus Mode** | Pomodoro-style timer (25/50/custom with breaks) that logs real focused minutes, plus today's checklist (plan items and your own tasks). |
| **Your data** | Export and import a JSON backup, load sample data to explore, or reset. |

## How the planner decides

1. **Revisions first.** All due and overdue revisions are scheduled first, oldest first, capped at ~35% of the day so new lectures keep moving. Any that don't fit are carried over to the next day.
2. **Then lectures by priority.** High → Medium → Low. Chapters you've already started come before new ones. Lectures within a chapter always stay in order. When priorities tie, the plan alternates subjects.
3. **Realistic durations.** Lecture time × your *pace* (1.0× just watching, 1.25× with notes, 1.5× with notes and questions). Each revision ≈ 20% of the lecture's length (at least 10 min).
4. **Exam awareness.** The last 15% of days before the exam (max 30) are reserved as a final revision window. Inside it, the plan is revision only. The pace check calculates the hours per day you need to clear the backlog *before* that window and warns you if you're behind.

## Tech

- One file: `index.html`, with HTML, CSS, and vanilla JavaScript
- No frameworks, no build step, no dependencies, no backend
- Data persisted with `localStorage`
- Responsive (sidebar on desktop, bottom tab bar on mobile), dark mode follows the system setting, respects reduced-motion

## Run locally

```bash
git clone https://github.com/<your-username>/prepflow.git
cd prepflow
# then just open index.html in your browser
```

Double-clicking `index.html` works. If your browser restricts local files, serve the folder instead:

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

## Deploy for free (GitHub Pages)

1. Create a new **public** repository on GitHub named `prepflow`.
2. Push this folder:
   ```bash
   git init
   git add .
   git commit -m "PrepFlow v1"
   git remote add origin https://github.com/<your-username>/prepflow.git
   git branch -M main
   git push -u origin main
   ```
3. In the repo, go to **Settings → Pages**. Under *Build and deployment*, set **Source: Deploy from a branch**, **Branch: `main`**, folder **`/ (root)`**, and click **Save**.
4. After about a minute the site is live at `https://<your-username>.github.io/prepflow/`.

**Alternatives:** Netlify Drop (drag the folder onto app.netlify.com/drop), Cloudflare Pages, or Vercel. Any static host works because there's nothing to build.

## Privacy

PrepFlow has no accounts and makes no network requests. Your data lives in your browser's local storage on that device only. Use **Settings → Export backup** to move it to another device or keep a copy.

## Roadmap

- Edit lecture titles and durations inline
- Mark revisions as "easy / hard" to adapt the next interval
- Optional cloud sync between phone and laptop
- Import a course's chapter list from a CSV

## License

MIT © 2026 Kirpa Singh
