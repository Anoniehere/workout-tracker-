<div align="center" id="top">

<br>

# 💪 Workout Tracker

### *Log your workouts the way you talk about them.*

<br>

[![Live Demo](https://img.shields.io/badge/Live%20Demo-🚀%20Try%20it%20now-0053e2?style=for-the-badge)](https://YOUR-USERNAME.github.io/workout-tracker)
&nbsp;
[![Mobile First](https://img.shields.io/badge/Mobile-First-2a8703?style=for-the-badge&logo=googlechrome&logoColor=white)](https://YOUR-USERNAME.github.io/workout-tracker)
&nbsp;
[![AI Powered](https://img.shields.io/badge/AI-NL%20Logging-ffc220?style=for-the-badge&logoColor=black)](https://YOUR-USERNAME.github.io/workout-tracker)
&nbsp;
[![License: MIT](https://img.shields.io/badge/License-MIT-ea1100?style=for-the-badge)](LICENSE)

<br>

<!--
  ✅ REPLACE THIS: Add a real screenshot or GIF of your app.
  Tip: Open app in Chrome → DevTools → iPhone 14 Pro size → record with Kap (free, Mac)
  Ideal size: ~300px wide, under 4MB.
-->

> 📸 **[Add your app screenshot or GIF here]** — See [`docs/SCREENSHOTS.md`](docs/SCREENSHOTS.md) for how.

<br>

**[🚀 View Live App](https://YOUR-USERNAME.github.io/workout-tracker) · [📋 Report a Bug](https://github.com/YOUR-USERNAME/workout-tracker/issues) · [💡 Request a Feature](https://github.com/YOUR-USERNAME/workout-tracker/issues)**

<br>

</div>

---

## 📚 Table of Contents

- [The Problem](#-the-problem)
- [The Solution](#-the-solution)
- [Features](#-features)
- [AI-Powered Logging — How It Works](#-ai-powered-logging--how-it-works)
- [Product Decisions](#-product-decisions)
- [Metrics & Success Criteria](#-metrics--success-criteria)
- [Roadmap](#-roadmap)
- [Tech Stack](#-tech-stack)
- [Getting Started](#-getting-started)
- [Retrospective](#-retrospective)
- [Contributing & Feedback](#-contributing--feedback)
- [License](#-license)
- [About the Author](#-about-the-author)

---

## 🎯 The Problem

Most workout apps optimise for *completeness* over *speed*. They're built for the person who logs every set, rep, and rest interval to the second.

That person is not most people.

For the **busy professional who works out 4–5x a week**, the logging experience is a chore that breaks their post-workout flow. The result? They stop logging. Without logs, there's no progress visibility. Without progress visibility, motivation erodes.

> **The friction isn't the workout. It's the 3-minute tap-fest afterward.**

<p align="right"><a href="#top">↑ Back to top</a></p>

---

## 💡 The Solution

A **mobile-first workout tracker** that strips logging down to a single conversational gesture:

> *"Just tell me what you did."*

Type `"chest and back"` or `"leg day"` — the app parses your intent, surfaces the detected exercises as chips for one-tap confirmation, and logs everything in under 10 seconds.

No sign-up. No server. No friction.

**Target user:** The intermediate lifter who's been training consistently for 6+ months and knows their routine — they just want to record it without ceremony.

<p align="right"><a href="#top">↑ Back to top</a></p>

---

## ✨ Features

| Feature | Description |
|---|---|
| 🤖 **AI Natural Language Logging** | Type your workout in plain English — the app parses intent and logs it |
| 🗓 **Weekly + Monthly Views** | Calendar with colour-coded history: green (worked), amber (skipped), white (rest) |
| 📊 **Progress Ring** | Circular streak indicator showing weekly completion (x/7) at a glance |
| 🧍 **Body Map Visualisation** | SVG muscle diagram that lights up muscle groups you trained |
| ⚖️ **Weight Log** | Per-exercise weight tracking with lbs/kg toggle |
| ⊘ **Intentional Skip** | Mark rest days explicitly — blank ≠ skipped in this app |
| ✅ **Mark as Done** | Log a workout without categorising it — for when you just want credit |
| 💾 **Zero-Setup Persistence** | All data stored in `localStorage` — no backend, no account, no barrier |

<p align="right"><a href="#top">↑ Back to top</a></p>

---

## 🤖 AI-Powered Logging — How It Works

The flagship feature. Instead of navigating accordions, describe your session the way you'd text a friend:

```
"did chest and back today"     →  💪 Chest Press    💪 Back
"leg day"                      →  🦵 Sumo Squat     🦵 RDL     🦵 Hip Thrust    🦵 Leg Press
"ran and did some core"        →  🏃 10K            🔥 Plank   🔥 Dead Bug
"push pull"                    →  💪 Chest Press    💪 Back    💪 Lat Pulldown  💪 Shoulder Press
"swimming"                     →  🏋️ Swimming       (saved as custom "Other" workout)
```

### Under the Hood

```mermaid
flowchart LR
    A["User Input\ne.g. 'chest and back'"] --> B["Alias Resolver\n60+ phrases, longest-match-first"]
    B --> C{Match found?}
    C -->|Yes| D["Structured Workouts\n{name, category}"]
    C -->|No| E["English Word\nFallback Filter\n— strips stop words\n— min 3 chars, alpha-only"]
    E --> F["Custom 'Other'\nWorkouts"]
    D --> G["Preview Chips\nwith colour-coded category"]
    F --> G
    G --> H["One-tap Confirm\n→ localStorage"]
```

**Two-stage resolution:**

1. **Alias table** — 60+ manually curated phrases covering gym slang, muscle names, exercise names, and shorthand labels (`"rdl"`, `"ohp"`, `"hamstrings"`, `"push day"`). Sorted longest-first at runtime to prevent partial matches — `"shoulder press"` always beats `"shoulder"`.

2. **English word fallback** — If no alias matches, the input is tokenised. Valid English words (≥3 chars, alpha-only, not in a 40-word stop-word list) are logged as custom `Other` workouts instead of silently failing. So `"swimming"` or `"pilates"` never dead-ends.

<p align="right"><a href="#top">↑ Back to top</a></p>

---

## 🧠 Product Decisions

The deliberate tradeoffs — the kind that don't show up in feature lists but define everything about the product.

<details>
<summary><b>🤔 Why a rule-based parser instead of an LLM call?</b></summary>

<br>

**Decision:** Custom alias resolver + English word fallback — no GPT/Claude API call.

**Context:** The obvious answer in 2025 is "just call an LLM." I evaluated it. The tradeoffs didn't hold up for this use case:

| | Rule-based (chosen) | LLM API |
|---|---|---|
| Latency | ~0ms (local) | 400–900ms round-trip |
| Cost | $0 | ~$0.002/session |
| Offline | ✅ Works in basement gym | ❌ Requires network |
| Accuracy for known exercises | ~95% | ~98% |
| Accuracy for gym slang (`"rdl"`, `"ohp"`) | 100% (manually curated) | Variable |
| Dependency | None | API key + rate limits |

**Tradeoff accepted:** Less flexible for truly novel inputs.
**Tradeoff rejected:** Latency + cost + offline failure for a marginal accuracy gain on a well-bounded vocabulary.

**Verdict:** For a personal fitness logger with a finite exercise vocabulary, a tuned alias table beats an LLM on every production metric that matters. YAGNI.

</details>

<details>
<summary><b>🤔 Why no backend, no accounts?</b></summary>

<br>

**Decision:** `localStorage` only. No login. No server.

**Context:** The biggest drop-off point for utility apps is the onboarding wall. Every step between "I heard about this app" and "I am using this app" costs ~30% of interested users.

A sign-up screen costs 60%+ of demo traffic for a portfolio project — which defeats the entire purpose.

**Tradeoff accepted:** No cross-device sync, data dies if browser storage is cleared.
**Tradeoff rejected:** An auth wall that kills most of the people a recruiter might send to the demo link.

**If this were production:** Auth + cloud sync would be v2, gated behind demonstrated retention in v1. You don't build cloud sync for users who haven't come back twice.

</details>

<details>
<summary><b>🤔 Why NL input placed above the manual accordion, not below it?</b></summary>

<br>

**Decision:** AI chat panel is the first thing you see in the logging area.

**Context:** If I'm validating whether NL logging is a better UX than tap-through accordions, burying the experimental interface below the legacy one invalidates the test. Users default to what they see first.

**Product principle:** Primary placement = primary hypothesis. If I'm not willing to make the new pattern the default experience, I don't actually believe in it.

**Tradeoff accepted:** Users unfamiliar with NL input may be briefly confused.
**Tradeoff rejected:** A biased experiment where the control (accordion) gets all the traffic and the treatment (NL) gets none.

</details>

<details>
<summary><b>🤔 Why "Skip" is a distinct state, not just an empty day?</b></summary>

<br>

**Decision:** Skipped days render in amber, distinct from blank (white/unlogged) days.

**Context:** Self-tracking apps fail when they make users feel guilty. A blank day on a calendar reads as failure. A day explicitly marked as "rest" or "skip" reads as a *decision*.

The distinction between "I forgot" and "I chose rest" is psychologically significant for habit formation. Amber doesn't penalise you — it acknowledges you.

**Design precedent:** Duolingo's streak freeze, Streaks app's "skip" gesture.

</details>

<p align="right"><a href="#top">↑ Back to top</a></p>

---

## 📊 Metrics & Success Criteria

How I'd measure this if it were in production — not hypothetically, but as I'd write it in a launch brief:

| Metric | Target | Signal | How to Measure |
|---|---|---|---|
| **D7 Retention** | > 35% | Users find enough value to return in week 1 | Cohort analysis by first-open date |
| **NL Logging Adoption** | > 50% of log events | NL input is preferred over accordion | Count NL confirms vs. manual add clicks |
| **NL Parse Success Rate** | > 85% | Alias coverage is sufficient | (Confirmed / Total parse attempts) |
| **Time-to-Log** | < 15 seconds | Core UX claim is true | Median time from day-tap to workout saved |
| **Skip Rate** | < 30% of days | Users are actually working out | (Skip days / Total days with activity) |
| **Fallback Usage** | < 15% of NL logs | Alias table covers real vocabulary | (Other category entries / Total NL entries) |

> The **NL Parse Success Rate** and **Fallback Usage** metrics together reveal whether my alias table is well-calibrated — or whether I need to expand it. That feedback loop doesn't exist today because there's no telemetry. That's the first thing I'd add in v2.

<p align="right"><a href="#top">↑ Back to top</a></p>

---

## 🗺️ Roadmap

Prioritised by user impact and build complexity. The descoped items are as important as the planned ones.

| Status | Feature | Priority Rationale |
|---|---|---|
| ✅ **Shipped** | Weekly + Monthly calendar views | Core navigation — table stakes |
| ✅ **Shipped** | AI natural language logging | Core differentiator — primary hypothesis |
| ✅ **Shipped** | Body map SVG visualisation | Quick progress confirmation, 0 extra taps |
| ✅ **Shipped** | Weight log (lbs/kg) | Secondary use case with high return value |
| 🔜 **Next** | Progress charts (volume over time) | Without trend data, users can't see improvement |
| 🔜 **Next** | AI weekly insight banner | *"You've hit upper body 3x — consider legs tomorrow"* — closes the coaching loop |
| 🔜 **Next** | PWA manifest + service worker | Gym WiFi is unreliable; offline-first is a must, not a nice-to-have |
| 💡 **Considering** | CSV export | Cross-device history; low effort, high user ask |
| 💡 **Considering** | LLM-powered coach (opt-in) | Replace rule-based parser with GPT-4o mini — validate if 400ms latency trades off against accuracy gain |
| ❌ **Descoped** | User accounts + cloud sync | Auth adds friction that contradicts the zero-setup value prop; revisit after v1 retention data |
| ❌ **Descoped** | Video form analysis | Camera API + computer vision model = 10x complexity for unclear D7 impact; wrong stage |
| ❌ **Descoped** | Social / share workouts | High effort. Fitness sharing is a solved problem (Strava). Don't replicate it, integrate later. |

<p align="right"><a href="#top">↑ Back to top</a></p>

---

## 🛠 Tech Stack

<div align="center">

[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=flat-square&logo=tailwind-css&logoColor=white)](https://tailwindcss.com)
[![GitHub Pages](https://img.shields.io/badge/GitHub_Pages-181717?style=flat-square&logo=github&logoColor=white)](https://pages.github.com)

</div>

<br>

| Layer | Choice | Decision Rationale |
|---|---|---|
| **Structure** | Vanilla HTML + JS | No build step = deployable anywhere, debuggable by anyone, loads in <100ms |
| **Styling** | Tailwind CSS (CDN) | Utility-first velocity without a bundler; JIT classes via CDN cover 100% of needs |
| **NL Parsing** | Custom alias resolver | Zero latency, zero cost, works offline — see [Product Decisions](#-product-decisions) |
| **State / Persistence** | `localStorage` | Right-sized for personal use; no auth wall; privacy by default |
| **Deploy** | GitHub Pages | Free, instant, no ops — the right call for a prototype |
| **Charts** | *(planned)* Chart.js | Lightweight, no framework dependency, renders well on mobile |

**Total external dependencies: 1** *(Tailwind CSS CDN — and even that could be inlined for full offline support)*

<p align="right"><a href="#top">↑ Back to top</a></p>

---

## 🚀 Getting Started

No install. No build step. No server. Seriously.

```bash
# Clone the repo
git clone https://github.com/YOUR-USERNAME/workout-tracker.git

# Navigate into it
cd workout-tracker

# Open in your browser
open index.html          # macOS
start index.html         # Windows
xdg-open index.html      # Linux
```

Or just **[try the live demo](https://YOUR-USERNAME.github.io/workout-tracker)** — no cloning needed.

### Try the AI logging in 10 seconds

1. Open the app → tap any day
2. In the **"What did you work on today?"** chat input, type:
   ```
   chest and back
   ```
3. Hit **Enter** or tap **→**
4. See the detected exercises appear as chips
5. Tap **Log workouts 💪** — done

<p align="right"><a href="#top">↑ Back to top</a></p>

---

## 🔁 Retrospective

Honest reflection — because PMs who can't critique their own work can't improve it.

**What I'd do differently if building for production:**

1. **Instrument telemetry from commit #1.**
   I'm flying blind on which features get used. I don't know if anyone has ever tapped "Track Weights" or if the month view is dead weight. PostHog or Amplitude would've been a 30-minute integration on day one — I have no excuse for skipping it.

2. **Test alias coverage with real users before writing all 60+ phrases.**
   I wrote the alias table based on how *I* talk about workouts. Real users might say `"pull ups"`, `"dips"`, or `"machine fly"` — none of which are in the table. An hour of user interviews would've saved me from writing aliases for things nobody says.

3. **Build the PWA service worker earlier.**
   I prioritised the AI logging layer first. But the most common use case is opening the app mid-workout — often in a basement gym with spotty WiFi. Offline-first should've been day one, not a roadmap item.

4. **Separate the NL parser into its own testable module.**
   The alias resolver is currently embedded in a 800-line HTML file. It works, but it can't be unit tested, benchmarked, or iterated on independently. If I were handing this to a team, the first thing I'd do is extract it.

<p align="right"><a href="#top">↑ Back to top</a></p>

---

## 🤝 Contributing & Feedback

This is a personal prototype — not an open-source project with a roadmap committee. That said:

- **Found a bug?** [Open an issue](https://github.com/YOUR-USERNAME/workout-tracker/issues) and describe it clearly
- **Have a feature idea?** I'm especially interested in feedback on the NL logging — what phrases should be in the alias table that aren't?
- **Want to fork it?** Go for it. MIT licensed. Attribution appreciated but not required.

<p align="right"><a href="#top">↑ Back to top</a></p>

---

## 📜 License

Distributed under the MIT License. See [`LICENSE`](LICENSE) for details.

<p align="right"><a href="#top">↑ Back to top</a></p>

---

## 👋 About the Author

<div align="center">

**Astha Dhawan**
Staff Product Manager · Walmart

*Building products at the intersection of AI, logistics, and consumer experience.*

<br>

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/asthadhawan)
&nbsp;
[![GitHub](https://img.shields.io/badge/GitHub-Follow-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/YOUR-USERNAME)

<br>

*This project is part of an ongoing series of AI-native UX prototypes — exploring what product experiences look like when intelligence is the default, not the feature.*

<br>

---

⭐ **If this project sparked an idea, a conversation, or a hire — a star goes a long way.**

</div>
