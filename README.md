# Tada

Tada is a mobile career-journaling app prototype: log wins, track projects, goals and skills, and get support from an AI career mentor. It's designed for phones only.

**Live prototype:** https://conni3y.github.io/tada/

The whole prototype is a single file, `index.html`, with no build step.

## Design history

`history/` keeps a snapshot of the app after each step of the design review:

| File | What changed |
|---|---|
| `original-before-review.html` | The app before the design review |
| `step4-done.html` | Real actions for logging, editing goals, skill details, AI drafts, Monthly Wrapped |
| `step5-done.html` | Reduced-motion support; celebration loops play once |
| `step6-done.html` | Onboarding seeds goals and a first-week checklist; mentor chats on the AI tab; delete with confirmation |
| `step7-done.html` | Corner radii, card colors and celebration palette unified |
| `step8-done.html` | Sentence-case headings, SF Pro titles, text that follows the phone's text size |
| `step9-done.html` | iOS-style push transitions, edge-swipe back, draggable compose sheet, faster mentor replies |
| `step10-done.html` | Edge cases: long names, plurals, empty states, early-career onboarding |
| `step11-done.html` | Accessibility: contrast and keyboard focus |
| `step12-design-system-sync.html` | Synced with the design system: ALL CAPS labels, Monthly recap story cover, 13px nudge text (same as `index.html`) |

## Design system

The `design-system/` folder holds Tada's design system, kept in step with the app.

| File | What it is |
|---|---|
| `colors_and_type.css` | Tokens (color, type, radii, motion) and component styles |
| `design-system.html` | Visual reference page ([view it live](https://conni3y.github.io/tada/design-system/design-system.html)) |
| `CHANGELOG.md` | Every change made to the system and why |
| `recap-card-preview.html` | Monthly recap card with its confetti animation |
