# Changelog

All notable changes to this project are documented here.
Format loosely follows [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).

---

## [Unreleased]
### Planned
- Progress chart: weekly workout volume over time (Chart.js)
- AI weekly insight banner ("You've skipped legs 3 days — consider a leg day tomorrow")
- PWA manifest + service worker for home screen install
- Export workout history to CSV

---

## [1.2.0] — 2025-04-13
### Added
- **English word fallback** in NL parser — unrecognised words are saved as custom `Other` workouts instead of silently failing
- **`Other` category** with gray colour token (`#6b7280`) and 🏋️ icon — renders correctly across all UI surfaces (chips, body map, week legend)
- **`STOP_WORDS` set** (40+ common English words) to filter noise from fallback extraction
- **Dynamic reply header** in AI chat panel — distinguishes "Got it! Here's what I found" (known exercises) vs "Added as custom workouts" (fallback path)

### Fixed
- Send button icon was rendering as an ambiguous triangle/alert shape — replaced with an unambiguous arrow-right `→` icon

---

## [1.1.0] — 2025-04-13
### Changed
- **AI chat panel redesign** — removed purple colour system, now fully aligned with app-primary blue (`#0053e2`)
- Replaced "AI Log" label + description header with a conversational layout: blue avatar + *"What did you work on today?"*
- Input placeholder updated to feel like a chat prompt: `e.g. "chest and back" or "leg day" or "ran today"`
- Send button updated to paper-plane style icon
- Reply block updated: *"Got it! Here's what I found 👇"* instead of clinical "Detected" label
- CSS classes renamed: `ai-panel` / `ai-pulse` → `ai-chat` / `ai-avatar` / `ai-input` / `ai-reply`

---

## [1.0.0] — 2025-04-13
### Added
- **AI natural language logging** — type `"chest and back"` or `"leg day"` to log workouts instantly
- `NL_ALIASES` table with 60+ mapped phrases covering gym slang, muscle names, exercise names, and shorthand day labels (e.g. `"push day"`, `"upper body"`, `"pull day"`)
- `parseNaturalLanguage()` — longest-match-first resolution prevents partial matches (e.g. `"shoulder press"` always beats `"shoulder"`)
- `buildNLSection()` — AI chat input UI with detected-chip preview and one-tap confirm
- `handleNlParse`, `handleNlConfirm`, `handleNlClear` handlers
- Auto-marks day as "Done" on NL confirm (consistent with manual logging behaviour)

---

## [0.8.0] — 2025-04-02
### Added
- Skip button in month modal view (mirrors week panel behaviour)
- "Mark as Done" toggle available in both week and month views
- Auto-mark Done when any workout is logged via manual accordion

### Fixed
- Month view chip colours now in sync with week chip states (green = worked, amber = skipped)

---

## [0.7.0] — 2025-04-02
### Added
- "Done" pill hidden in week legend when real workouts are logged (reduces visual noise)
- Working weights default unit set to `lbs`

---

## [0.1.0] — 2025-04-02 — Initial Prototype
### Added
- Weekly view with day chips (worked / skipped / rest / today states)
- Monthly calendar view with bottom-sheet day modal
- Workout logging: Upper Body, Legs, Core, Cardio categories with individual exercises
- SVG body map visualisation — lights up muscle groups worked
- Circular progress ring showing weekly workout count (x/7)
- Weight log sheet with per-exercise lbs/kg toggle
- Skip Day + Remove Skip actions
- Streak dot bar in hero header
- Week/month navigation
- All data persisted to `localStorage` (no backend)
