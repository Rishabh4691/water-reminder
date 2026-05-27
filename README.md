# Hydra 💧 — Water Reminder Widget

A clean, minimal water intake tracker that lives in your browser as a widget. Built because most water reminder apps are either ugly, bloated, or require an account. This one is a single HTML file — no dependencies, no backend, no signup.

---

## What it does

- Tracks your daily water intake against a 2500ml goal
- Animated glass that fills up as you log drinks
- One-tap logging — 150ml, 250ml, or 500ml
- Undo button for when you log by accident
- Built-in reminder system with a 30-minute countdown
- Full session log with timestamps
- Celebrates when you hit your daily goal

---

## Why I built this

Simple reason — I kept forgetting to drink water while working and every existing app was either too heavy or wanted me to create an account to track a glass of water.

Wanted to see how much I could pack into a single HTML file with no external dependencies. Turns out — quite a lot.

---

## Preview

```
┌─────────────────────────┐
│     DAILY TRACKER       │
│       Hydra 💧          │
│                         │
│        [  glass  ]      │
│        [  fills  ]      │
│        [  up     ]      │
│                         │
│  750ml    3    1750ml   │
│  today  glasses  left   │
│                         │
│  [████████░░░░░] 30%    │
│                         │
│   [ + Drink 250ml  ]    │
│  [+150ml][+500ml][undo] │
│                         │
│  🟢 Next reminder 30min │
│                         │
│  Today's log            │
│  14:32  +250ml          │
│  14:01  +250ml          │
└─────────────────────────┘
```

---

## How to use it

**Option 1 — Just open it**
```bash
git clone https://github.com/Rishabh4691/hydra-water-reminder.git
cd hydra-water-reminder
open index.html
```

**Option 2 — Host it anywhere**

Drop `index.html` on any static host — GitHub Pages, Netlify, Vercel. No build step needed.

**Option 3 — Pin it as a browser widget**

On Chrome or Edge: open the file → three dots → Cast/Save to desktop → it opens as a standalone window you can keep in the corner of your screen.

---

## Tech

Zero dependencies. Pure HTML, CSS, and vanilla JavaScript.

| What | How |
|---|---|
| Animations | CSS keyframes + cubic-bezier transitions |
| Water fill | CSS height transition on absolute-positioned div |
| Reminder | setInterval countdown, fires a toast notification |
| State | In-memory JS — resets on page refresh (intentional for daily use) |

One file. 250 lines. No npm install.

---

## What I would add next

- LocalStorage so data persists through refresh
- Custom goal setting (not everyone needs 2500ml)
- Notification API integration for real browser notifications when reminder fires
- PWA manifest so it installs on mobile home screen like a native app
- Streak tracker — how many days in a row you hit your goal
- Export weekly data as CSV

---

## Why no backend

Intentional. Water tracking is personal and ephemeral — you care about today, not last Tuesday. Keeping it stateless and local means zero privacy concerns, zero load time, zero cost to run.

If I were to add persistence the right way, I would use the browser's LocalStorage API and keep everything client-side. No server needed for something this personal.

---

*Single file. No dependencies. Just drink your water.*
