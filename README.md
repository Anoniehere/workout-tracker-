<div align="center">

# 💪 Workout Tracker

**A mobile-first AI-powered workout logging app — built as a product prototype**

[![Live Demo](https://img.shields.io/badge/Live%20Demo-%F0%9F%9A%80%20View%20App-0053e2?style=for-the-badge)](https://YOUR-USERNAME.github.io/workout-tracker)
[![Built with](https://img.shields.io/badge/Built%20with-Vanilla%20JS%20%2B%20Tailwind-38bdf8?style=for-the-badge)]()
[![Status](https://img.shields.io/badge/Status-Active%20Prototype-2a8703?style=for-the-badge)]()

> _A personal side project exploring AI-native UX patterns in health & fitness apps._

---

<!-- Replace with a real screenshot or GIF after deploy -->
<!-- Tip: Use Cleanshot X or Kap to record a GIF of the app -->
![App Screenshot](docs/screenshot.png)

</div>

---

## 🎯 Why I Built This

Most workout apps are built for gym bros who want to track every rep and set down to the millisecond. I wanted something **frictionless** — something you could update in 10 seconds at the end of your workout without breaking your flow.

I also wanted to explore a real product question:

> **How does natural language input change the experience of logging structured data?**

This prototype is my answer. It strips logging down to a conversational gesture: *"Just tell me what you did."*

---

## ✨ Feature Walkthrough

### 🗓 Weekly & Monthly Views
Navigate across weeks and months with a calendar that **visually encodes your workout history** — green for logged days, amber for intentional skips, white for rest. At a glance you know your rhythm.

### 🤖 AI Natural Language Logging *(flagship feature)*
Instead of tapping through accordions to log workouts, just describe your session:

```
"did chest and back today"         →  💪 Chest Press  💪 Back
"leg day"                          →  🦵 Sumo Squat  🦵 RDL  🦵 Hip Thrust  🦵 Leg Press
"ran and did some core"            →  🏃 10K  🔥 Plank  🔥 Dead Bug
"swimming"                         →  🏋️ Swimming  (custom "Other" entry)
```

The parser runs a **longest-match-first alias resolution** (60+ mapped phrases) with an **English word fallback** — if nothing matches the alias table, valid English words are added as custom `Other` workouts instead of silently failing.

### 📊 Streak & Progress Ring
A circular progress ring shows how many days you've logged this week out of 7, with day-by-day dot indicators. Honest, not gamified.

### 🧍 Body Map Visualisation
A simplified SVG body diagram **lights up** the muscle groups you worked — upper body in blue, legs in purple, core in amber. Quick visual confirmation that your weekly split is balanced.

### ⚖️ Weight Log
Track your working weight per exercise (lbs/kg toggle). No progressive overload calculations — just a reference card so you never blank at the rack.

### ⊘ Intentional Skip
Explicitly mark a rest day as a skip rather than leaving it blank. Treats planned rest as a first-class workout decision, not a gap.

---

## 🧠 Product Decisions

These are the deliberate tradeoffs I made — the kind of decisions that don't show up in feature lists.

### 1. No backend, no accounts
**Decision:** `localStorage` only. No login, no sync, no server.
**Rationale:** The biggest barrier to adoption for a utility app like this is friction at first load. Zero-setup means zero drop-off. For a prototype validating UX patterns, this is the right call. A backend is a v2 concern.

### 2. NL logging as the primary input, not a shortcut
**Decision:** The AI chat input appears *above* the manual exercise accordion, not below it.
**Rationale:** If NL logging is the feature I'm validating, burying it below the legacy UI undermines the test. Primary placement forces me (and any users) to actually use it.

### 3. Alias table + English word fallback — not an LLM
**Decision:** Rule-based NL parsing instead of an API call to GPT/Claude.
**Rationale:** Zero latency, zero API cost, zero dependency. For a personal fitness logger that runs offline, a well-tuned alias table covers ~90% of real-world inputs. The 10% edge cases land gracefully in the `Other` category. YAGNI.

### 4. "Mark as Done" as an explicit action
**Decision:** Added a distinct "Done" state separate from specific exercise logging.
**Rationale:** Sometimes you just worked out and don't want to categorise it. Forcing categorisation creates friction that kills retention. The Done state respects that.

### 5. Skip ≠ blank
**Decision:** Skipped days get a distinct amber visual treatment.
**Rationale:** Blank can mean "forgot to log" or "didn't work out." Amber means "I chose rest." That distinction matters for honest self-tracking.

---

## 🗺️ Roadmap

| Status | Feature | Notes |
|---|---|---|
| ✅ Done | Weekly + Monthly calendar views | |
| ✅ Done | AI natural language logging | 60+ alias phrases + English fallback |
| ✅ Done | Body map visualisation | SVG muscle diagram |
| ✅ Done | Weight log | lbs/kg toggle |
| 🔜 Next | **Progress charts** | Weekly volume over time (Chart.js) |
| 🔜 Next | **AI weekly insight** | "You've focused on upper body 3x — consider legs tomorrow" |
| 🔜 Next | **PWA / installable** | manifest.json + service worker for home screen |
| 💡 Idea | **Export to CSV** | Share history across devices |
| 💡 Idea | **Streak goals** | User-set weekly targets, not hardcoded 7 |
| 💡 Idea | **LLM-powered coach** | Swap rule-based parser for an LLM API call — validate if latency is worth it |

---

## 🛠 Tech Stack & Decisions

| Layer | Choice | Why |
|---|---|---|
| Structure | Vanilla HTML + JS | Zero build tooling = zero setup friction for a prototype |
| Styling | Tailwind CSS (CDN) | Utility-first speed without a bundler |
| State | `localStorage` | Persistent without a backend; right-sized for a personal tool |
| NL Parsing | Custom alias resolver | Zero latency, works offline, no API keys needed |
| Charts | *(planned)* Chart.js | Lightweight, no framework dependency |
| Deploy | GitHub Pages | Free, fast, no config — perfect for prototypes |

**Total dependencies: 1** *(Tailwind CDN — and even that could be inlined)*

---

## 📸 Screenshots

> 📌 **Add your own screenshots here!**
> Record a GIF with [Kap](https://getkap.co/) (free, Mac) or [Cleanshot X](https://cleanshot.com/) and drop it in `/docs/`.

```
docs/
├── screenshot.png        ← Replace this with a real screenshot
├── demo.gif              ← Optional: add a GIF walkthrough
└── mobile-view.png       ← Optional: show the mobile layout
```

---

## 🚀 Run It Locally

No install. No build. No server.

```bash
git clone https://github.com/YOUR-USERNAME/workout-tracker.git
cd workout-tracker
open index.html   # Mac
# or just double-click index.html on Windows/Linux
```

---

## 🔗 Live Demo

👉 **[workout-tracker.github.io/workout-tracker](https://YOUR-USERNAME.github.io/workout-tracker)**

*(Replace with your real URL after enabling GitHub Pages)*

---

<div align="center">

Built by **[Astha Dhawan](https://www.linkedin.com/in/asthadhawan)** · Staff Product Manager

*Exploring the intersection of AI, UX, and product craft — one side project at a time.*

</div>
