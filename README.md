# Business Command Center

A single-file business dashboard. Phase 1 is the task system: capture, Kanban, list, and a weekly review loop.

- **Live:** https://jscott-62.github.io/business-command-center/
- **App repo:** `jscott-62/business-command-center` (public, Pages serves `main` / `docs`)
- **Data repo:** `jscott-62/bcc-data` (**private**, holds `tasks.json`)
- **Local file:** `docs/index.html`
- **Local preview:** http://localhost:8410 (launch config `business-command-center` in the vault's `.claude/launch.json`)
- **Dependencies:** none. No build step, no framework.

Same architecture as the FL3 and Health dashboards: one HTML file, dark slate theme, Pages from `docs/`.

---

## The thinking behind it

Most to-do apps fail because they are only a list. This one is built on four ideas that make a list survive contact with a real business.

**1. Capture has to be free.** One always-visible input at the top. If capturing costs you more than three seconds, you stop doing it, and the system dies.

**2. Everything lands in an inbox, not in "today."** Inbox is a holding pen, not a plan. You decide later. That separation is what keeps the plan honest.

**3. Work has a shape beyond priority.** A task carries a time estimate, an energy level, and a context. Priority tells you what matters. Estimate and energy tell you what you can actually do at 4pm on a Thursday with 40 minutes left.

**4. The review is the system.** Lists rot. The Weekly Review tab surfaces exactly the rot: unprocessed inbox, projects with no next action, things untouched for two weeks, things you are waiting on. Run it weekly and the list stays trustworthy.

---

## Structure

```
Area of responsibility     ongoing, never "done"    (Content & Marketing)
  └─ Project               has a finish line        (Weekly Content Engine)
       └─ Task             one physical next action (Draft this week's article)
```

Seven areas ship pre-loaded and all of them are editable in **Projects & Areas**:
Content & Marketing · Product & Offers · Sales & Revenue · Audience & Community · Systems & Admin · Finance · Learning & R&D

---

## The four views

**Today** is the working screen. Overdue first, then what is on the plate today, then in progress, then the top of the next-up queue. The right rail carries a load meter (planned minutes against your daily focus capacity, default 4 hours) and a pressure-points panel: unprocessed inbox, things you are waiting on, stale items, and how long since your last review.

**Kanban** is the pipeline: Inbox, Next Up, In Progress, Waiting On, Done. Drag cards between columns. In Progress carries a WIP limit (default 3) and turns red when you exceed it, because more than three things in flight means nothing is in flight. Done only shows the last 7 days.

**List** is the bulk view. Group by project, area, priority, status, due date, or context. Each group header totals open items and remaining estimated time.

**Weekly Review** is the maintenance loop. Six checks with live counts and jump links, throughput for the last 7 days (completed minus captured), where the work sits by area, and your oldest open item. Hit "Mark review complete" when you finish.

---

## Adding tasks

Two ways, and you should use the first one almost always.

**1. The capture bar (default).** Type and hit Enter. This is the fast path and it is deliberately the only thing competing for your attention at the top of the screen. The syntax below lets you set project, priority, due date, estimate, context and energy inline, so a fully-specified task is still one line and one keypress. Press `/` from anywhere to jump there.

**2. The full form.** Click **Details...** or press `d`. Same fields plus notes, scheduled date, repeat, and waiting-on. Whatever you have already typed in the capture bar carries into the form pre-parsed, so you can start fast and only slow down when a task turns out to need more.

Either way, you can always click any task afterward to open the full form. Capture rough, refine later. Do not stop to think about metadata at capture time. That hesitation is what kills the habit.

Anything captured with a due date or a P1/P2 priority lands in **Next Up**. Everything else lands in **Inbox** for you to triage during the weekly review.

---

## Quick capture syntax

A live preview under the box shows exactly what will be created before you hit Enter.

| Token | Does | Example |
|---|---|---|
| `#Project` | Assign a project. Creates it if new. | `#Launch` |
| `#"Two Words"` | Multi-word project name | `#"Q3 Offer Refresh"` |
| `@context` | Where or how you do it | `@deep` `@calls` `@email` |
| `!1` to `!4` | Priority. 1 is critical. | `!1` |
| `~45m` `~2h` | Time estimate | `~90m` |
| `due:` | Deadline | `due:today` `due:fri` `due:+3d` `due:2026-09-01` `due:eom` |
| `^high` `^med` `^low` | Energy required | `^high` |
| `+tag` | Add a tag | `+revenue` |
| `*` | Flag as must-do | `*` |
| `??` | Send to someday / maybe | `??` |

Full example:

```
Draft Q3 launch email #Launch @deep !1 ~45m due:fri ^high +revenue *
```

Bare `#Word` grabs extra words only if they match a project you already have, so `Ship #Tax invoices today` files under your Tax project and keeps "invoices today" in the title rather than inventing a project called "Tax invoices."

---

## Keyboard

| Key | Action |
|---|---|
| `/` or `n` | Jump to capture |
| `d` | Open the full task form |
| `1` `2` `3` `4` | Today / Kanban / List / Weekly Review |
| `Enter` in capture | Add the task |
| `Cmd+Enter` in a task | Save |
| `Esc` | Close dialog or unfocus |

---

## Recurring tasks

Set **Repeat** on any task (daily, weekdays, weekly, every 2 weeks, monthly, quarterly). Completing it spawns the next occurrence with the date advanced. "Process inbox to zero" and "Run the weekly review" ship pre-configured this way.

---

## Data and cross-device sync

The app is public so GitHub Pages can serve it. **The task data is not.** It lives in a separate private repo, `jscott-62/bcc-data`, and is read and written straight from the browser with the GitHub Contents API.

```
business-command-center   PUBLIC    docs/index.html      the app
bcc-data                  PRIVATE   tasks.json           your actual tasks
```

Your token is stored in this browser's localStorage under `bcc-sync-v1` and is never committed. Tasks themselves also stay cached in localStorage under `bcc-data-v1`, so the app works fully offline and syncs when it can.

### Setting up a computer

1. Open https://jscott-62.github.io/business-command-center/
2. Click the sync chip in the top right (it reads **Local only**)
3. Follow the four steps in the dialog to make a fine-grained token scoped to `bcc-data` with **Contents: Read and write**
4. Paste it, hit Connect

Repeat on each computer. Same token or a separate one, either works.

### How it reconciles

- Changes push automatically about 4 seconds after you stop editing
- The app pulls on load, and again whenever you refocus the tab after 30+ seconds away
- If only one side changed, that side wins silently
- **If both sides changed since the last sync, it stops and asks.** You pick which one survives, with an Export backup button right there. It will not silently overwrite a day of work.

The chip colors: grey Local only, blue syncing, amber unsynced changes pending, green Synced, red conflict or error. Click it any time for status, or for **Force pull** and **Force push** if you need to settle things by hand.

**Export** still writes a timestamped JSON backup and **Import** restores one. Worth doing before anything risky.

---

## Next phases

Phase 1 (this build) is tasks. The tab bar is built to extend. Natural additions in order of leverage:

- **Metrics** — revenue, list growth, content shipped, funnel conversion. Pulls from the same data pattern the FL3 dashboard already uses.
- **Content pipeline** — wire in `Weekly-Content/` so articles, scripts, and social batches move through their own board.
- **Goals** — quarterly targets that tasks and projects roll up into.
- **Notes / second brain** — a linked notes layer over projects and areas.

---

## Deploying changes

Edit `docs/index.html`, then:

```bash
cd /Users/macmini/business-command-center && git add -A && git commit -m "your message" && git push
```

Pages rebuilds in under a minute. Hard refresh the live URL to pick it up.
