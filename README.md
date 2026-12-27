# 🏡 Remote Work Steroid

**Commute saved, focus protected, costs counted.**

Built for remote workers, freelancers and hybrid teams: twelve calculators that answer in seconds, plus a local **Week plan & rituals** board for the real follow-through — in one file, entirely in your browser, with no account and nothing uploaded.

![Remote Work Steroid](assets/hero.svg)

## Why it helps

Big platforms bury simple questions behind sign-ups and subscriptions. Here the number you need is one tap away, your inputs never leave your device, and the board remembers what you decided to do next.

## How it works (the proof)

Every tool shows its inputs with editable assumptions — factors, rates and prices are fields, not hidden constants — and recomputes live from standard formulas. Favourites, copyable summaries and JSON import/export are built in; the board persists in localStorage on this device only. The same formulas are exercised by automated tests (`node tests/test.js`), including that each result actually reacts when its first input changes.

## Try it in 60 seconds

Open `index.html`, or use the live page: https://m1000coder.github.io/remote-work-steroid/

Pick a tool, replace the example numbers with yours, read the result, then add one entry to the Week plan & rituals board (for example: Deep work / Tue 9:00).

## The 12 tools

- **Commute hours saved** (h/week) — fields: Days at home per week, Round trip (minutes)
- **Commute money saved** (€/month) — fields: Days at home per month, Commute cost per day (€)
- **Deep focus hours** (h/week) — fields: Focus blocks per day, Block length (minutes), Days per week
- **Meeting load share** (% of week) — fields: Meeting hours, Work hours
- **Home office energy cost** (€/month) — fields: Setup power (W), Hours per day, Days per month, Price (€/kWh)
- **Break minutes per day** (min/day) — fields: Work minutes, Break every (minutes), Break length (minutes)
- **Timezone overlap** (h/day) — fields: Workday length (h), Timezone difference (h)
- **Message handling time** (min/day) — fields: Messages per day, Minutes each
- **Coworking cost per used day** (€/day) — fields: Monthly pass (€), Days used
- **Internet bandwidth needed** (Mbps) — fields: Simultaneous calls, Mbps per call, Buffer (%)
- **Office rent share per workday** (€/workday) — fields: Rent (€/month), Office share (%), Workdays per month
- **Commute CO2 avoided** (kg CO2/year) — fields: Round trip (km), Days at home per year, Car factor (kg/km)

## Honest limits

- Tax, labour and expense rules differ by country and employer — check your contract before claiming anything.
- Local-first means no shared multi-user sync, no payments and no automatic reminders; export JSON to back up or move your board.
- Nothing is uploaded: no tracking, works offline after first load. Avoid storing sensitive personal details in the board.

## Run the tests

```bash
node tests/test.js
```
