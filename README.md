<div align="center" id="top">

<br>

# 💪 Workout Tracker

**A mobile-first workout logging app with AI-powered natural language input**

<br>

[![Live Demo](https://img.shields.io/badge/Try%20the%20Live%20Demo-%F0%9F%9A%80-0053e2?style=for-the-badge)](https://YOUR-USERNAME.github.io/workout-tracker)
&nbsp;
[![License: MIT](https://img.shields.io/badge/License-MIT-gray?style=for-the-badge)](LICENSE)

<br>

<img src="docs/hero.png" alt="Workout Tracker — weekly view" width="320">

<br><br>

</div>

---

## The idea

I workout 4–5 days a week. I also hate logging workouts.

Every app I tried made it feel like a second job — tap a category, scroll to find the exercise, log sets, log reps, log rest time. By the time I was done, I'd lost the post-workout high that made me want to open the app in the first place.

So I built something for myself: a tracker where you just *say* what you did. Type `"chest and back"` or `"leg day"` — it figures out the rest.

This is that app.

---

## How I built it

I'm a product manager, not an engineer. So I used the tools that let me move fastest:

**Step 1 — Lovable**
I wrote out what I wanted in plain English — the layout, the features, the feel — and used [Lovable](https://lovable.dev) to generate the initial prototype. Within an hour I had something I could actually open on my phone and tap around.

**Step 2 — Claude**
I copied the code into Claude and iterated in real-time. This is where the real work happened — refining the AI logging panel, fixing edge cases in the natural language parser, getting the color states right on the calendar chips, tweaking copy. I'd describe a change, see it render, describe the next one.

No local dev environment. No build step. Just a feedback loop between what I wanted and what the code did.

The whole thing took a weekend. That's the point — a PM with a clear product vision and the right AI tools can build and test real product hypotheses without a full engineering team.

---

## What it does

### Type what you did. That's it.

The headline feature. Instead of navigating menus, you describe your workout the same way you'd text a friend:

<div align="center">
<img src="docs/ai-logging.png" alt="AI natural language logging — chest and back detected as chips with Log 2 workouts button" width="320">
</div>

<br>

The app parses your input — `"chest and back"` → two detected exercise chips → one tap to confirm. It maps 60+ phrases including gym shorthand (`"rdl"`, `"ohp"`), muscle groups (`"hamstrings"`, `"upper body"`), and day labels (`"push day"`, `"leg day"`).

If you type something it doesn't recognise — `"swimming"`, `"pilates"`, `"whatever I did at the hotel gym"` — it saves it as a custom workout instead of failing silently.

---

### Track your week at a glance

<div align="center">
<img src="docs/monthly-view.png" alt="Monthly calendar view — colour-coded workout history with green, amber and dot indicators" width="320">
</div>

<br>

The calendar encodes your history without you having to think about it. **Green** means you worked out. **Amber** means you intentionally skipped. **No dot** means rest. The distinction matters — blank shouldn't feel like failure.

The weekly view gives you a streak ring (days logged out of 7) and day-by-day dots. Honest progress, not gamified streaks designed to make you feel guilty.

---

### Works on desktop too

<div align="center">
<img src="docs/desktop-hero.png" alt="Desktop view — app centred as a card on a light gray background" width="680">
</div>

<br>

Built mobile-first since that's where gyms are, but it sits cleanly on desktop too — centred card, same layout, no awkward stretching.

---

### Your body tells you what you worked

Every time you log a session, a small avatar in the corner of your day card lights up — visually, instantly — to show exactly which muscle groups you hit.

<div align="center">
<table>
<tr>
<td align="center"><img src="docs/body-map-upper.png" alt="Upper body day — torso and arms lit in blue" width="290"><br><sub><b>Upper body day</b> — chest, back, shoulders</sub></td>
<td align="center"><img src="docs/body-map-legs.png" alt="Leg day — legs lit in purple" width="290"><br><sub><b>Leg day</b> — quads, hamstrings, glutes</sub></td>
<td align="center"><img src="docs/body-map-avatar.png" alt="Full body day — all muscle groups lit" width="290"><br><sub><b>Full body day</b> — everything firing</sub></td>
</tr>
</table>
</div>

<br>

Each zone maps to a category — **blue** for upper body (torso + arms), **purple** for legs, **amber** for core. When a zone is unworked it stays a soft gray. No explanation needed. You glance at it and immediately know if you've been neglecting legs for three weeks.

This is the feature I'm most proud of — and the one I've never seen done this simply in another tracking app. Most apps show you tables of sets and reps. This one shows you a person. It takes zero cognitive effort to read.

The gamification angle is subtle but real: every time you finish a workout and see one more zone light up, there's a tiny hit of satisfaction. Log enough days and you start *wanting* to hit the zones that are still gray.

---

### Everything else

- **Weight log** — track working weights per exercise with lbs/kg toggle, so you never blank at the rack
- **Skip Day** — mark rest days explicitly; rest is a training decision, not a gap
- **Mark as Done** — log a workout without categorising it, for when you just want credit
- **No account, no server** — everything lives in `localStorage`; open the URL and you're in

---

## The decisions that shaped it

<details>
<summary><b>How does the natural language parsing actually work — and why not just use an LLM?</b></summary>

<br>

When you type `"chest and back"`, the app doesn't *think* about what you mean. It looks it up in a pre-written dictionary of ~60 entries baked directly into the browser — no server involved. Each entry says: *if someone types this phrase, they mean these exercises.*

A few real examples from the code:

```
"leg day"     →  Sumo Squat, RDL, Hip Thrust, Leg Press
"push day"    →  Chest Press, Shoulder Press
"pull day"    →  Back, Lat Pulldown
"rdl"         →  Romanian Deadlift
"upper body"  →  Chest Press, Back, Lat Pulldown, Shoulder Press
```

It scans your input for the **longest matching phrase first** — so `"shoulder press"` is always found before just `"shoulder"` alone, preventing partial mismatches. If nothing in the dictionary matches, it pulls out any real English words and saves them as a custom `Other` workout instead of failing silently. So `"swimming"` or `"hotel gym stuff"` still get logged.

**Why not just call GPT-4o?** Two reasons:

1. **Latency.** This app gets opened mid-workout, often on gym WiFi that's barely functional. An LLM call means sending your text to a remote server and waiting 400–900ms for a response. That's a spinner in a moment when you just want to log and leave. The dictionary runs in the browser and responds in *zero* milliseconds.

2. **Fitness vocabulary is finite.** People don't invent new gym exercises every day. A well-curated list of 60+ phrases covers the vast majority of what anyone would actually type. The LLM would've added impressive-sounding AI with real latency and real cost, for a marginal accuracy gain on a bounded vocabulary. That's not a good trade.

The LLM would be more impressive in a pitch deck. The dictionary is better for the person standing in the gym.

</details>

<details>
<summary><b>Why localStorage and not a real backend?</b></summary>

<br>

Because the first thing any backend requires is auth, and auth is a conversion killer. Every step between "I heard about this" and "I am using this" costs users.

For a prototype I'm sharing with people (including you, reading this), I want you in the product in under 10 seconds — not stuck on a sign-up screen. `localStorage` makes that possible. Cross-device sync is a v2 problem, and only worth solving if people actually come back to use it.

</details>

<details>
<summary><b>Why does the AI input appear above the manual workout accordions?</b></summary>

<br>

Because if I put the experimental thing below the familiar thing, nobody tries the experimental thing. Placement is a product hypothesis. Putting the NL input first says: *this is the way I want you to log workouts* — and forces me (and anyone using the app) to actually test that hypothesis instead of defaulting to the old pattern.

</details>

<details>
<summary><b>Why is "Skip" a distinct state rather than just an empty day?</b></summary>

<br>

Because "I didn't log" and "I chose rest" are completely different things, and a good tracker should know the difference. Blank days read as failure. An amber "skipped" chip reads as a decision. That psychological distinction is small in the UI and significant for whether someone keeps using the app.

</details>

---

## What I'd explore next

This prototype answered the core question I had — *does natural language input actually make logging feel lighter?* For me, yes. But there's a lot of interesting territory from here:

**AI weekly insight** — the app already knows what you did all week, it just doesn't say anything about it. A nudge like *"you've hit upper body three times — might be a good legs day"* is one inference away from existing.

**Offline-first PWA** — adding a service worker would make this installable and fully functional with no network. Gyms have terrible WiFi. This should've been day one.

**Progress visualisation** — volume trends over time, not just a streak count. The data's all there in localStorage; it just needs a Chart.js layer on top.

**LLM upgrade (with a real test)** — I'd be curious to run both versions side-by-side and measure which one gets more workouts logged. Not because LLMs are cooler, but because that's the actual question.

**Telemetry** — right now I'm flying completely blind. I don't know if anyone uses Track Weights or if the month view is dead weight. Adding something lightweight like PostHog would answer that in a week.

---

## Tech stack

| | |
|---|---|
| **Structure** | Vanilla HTML + JavaScript |
| **Styling** | Tailwind CSS (CDN) |
| **NL Parsing** | Custom alias resolver — 60+ phrases, longest-match-first |
| **Storage** | `localStorage` |
| **Built with** | [Lovable](https://lovable.dev) → iterated in [Claude](https://claude.ai) |
| **Deployed on** | GitHub Pages |

**Zero build tooling. Zero framework. One external dependency** (Tailwind CDN). Open the file — it works.

---

## Run it locally

```bash
git clone https://github.com/YOUR-USERNAME/workout-tracker.git
cd workout-tracker
open index.html
```

Or just **[open the live demo](https://YOUR-USERNAME.github.io/workout-tracker)** — no setup needed.

---

<div align="center">

Built by **[Astha Dhawan](https://www.linkedin.com/in/asthadhawan)** · Staff Product Manager at Walmart

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0077B5?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/asthadhawan)
&nbsp;
[![GitHub](https://img.shields.io/badge/GitHub-Follow-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/YOUR-USERNAME)

<br>

*If this sparked an idea or a conversation, a ⭐ goes a long way.*

</div>
