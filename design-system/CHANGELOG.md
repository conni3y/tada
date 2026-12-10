# Tada design system: changes from the Tada v2 review

Each entry was approved by the user before it was written into `colors_and_type.css`.
The previous version is in `colors_and_type.before.css`.

## 1. Color
- **Primary blue:** split into two jobs. `--color-primary` #2196F3 for links, selected states and the tab bar; `--color-primary-fill` #1976D2 for filled buttons with white text (4.6:1), with pressed states. Added `--color-primary-text` and `--color-primary-tint`. Replaces #006FFD and its hover color.
- **Data colors (new):** `--color-data` #517BD3 family for progress bars, project and goal icons and charts. Never used for buttons or links.
- **AI amber:** `--accent-700` is now #8A6100 (was #C28900, 3.1:1). The solid gold nudge button uses `--accent-950` text.
- **Grey text:** `--color-gray-400` is for disabled text, icons and borders only. Metadata uses `--color-text-muted` (4.8:1). Added the 4.5:1 contrast rule.

## 2. Surfaces
- **Corner radii:** only 8 / 12 / 16 / 24 / pill (`--radius-chip`, `-button`, `-card`, `-sheet`, `-pill`). The nudge card moves from 17 to 16. The old `--radius-hero`, `-inner`, `-button-lg` and `-icon` stay as deprecated aliases.
- **Celebration colors (new):** `--celebrate-purple`, `-orange`, `-teal`, `-yellow` plus tints, reserved for Wrapped, confetti and achievements.
- **Card surface:** white, 1px `--color-border-default`, no shadow. `--shadow-card` is only for floating layers.
- **Card tints / Monthly recap:** pending, with redesign options under review.
- **Colored-card rule:** cards are white by default. Only three surfaces may be colored: the Momentum hero (blue), AI cards (gold) and celebration cards (celebration palette), with at most one celebration card per screen.
- **Monthly recap card (new component):** "story cover", a deep navy card (`--color-bg-story`) with a white title, the month in yellow, a yellow "Open recap" button and falling confetti in the celebration colors. The confetti runs two falls when the card appears, then rests. Under reduced motion it stays still. The green `--color-bg-recap` tint is deprecated.

## 3. Typography
- **Type scale:** 7 sizes, all in rem: caption 11, footnote 13, body 15, headline 17, title 22, large title 28, display 34. Nothing under 11px, and inputs are 16px or more. New classes: `.text-title`, `.text-headline`, `.text-card-title`, `.text-body`, `.text-footnote`, `.text-caption`. The old class names remain, mapped to the nearest new size (`.text-micro` goes from 8px to 11px).
- **Fonts:** SF Pro (`--font-display`) for titles, headings and big numbers; Inter (`--font-primary`) for everything else. Manrope is removed. `--font-system` is now an alias.
- **Labels:** section labels stay ALL CAPS at 11px minimum (`.text-label`). `.text-micro` text moves from the disabled grey to the muted grey for contrast.
- **Mentor nudge text:** eyebrow 11px semibold, title 15px extrabold SF, body 13px (was 11), buttons 13px semibold, 44px tall, 12px corners.
- **Card eyebrows:** ALL CAPS like other labels ("MENTOR NUDGE", "MONTHLY RECAP"), 11px bold, letter-spaced.

## 4. Components and interaction
- **Buttons (new):** `.btn` with `--primary` (`--color-primary-fill`, white text), `--ai` (gold gradient, dark brown text), `--secondary` (white, outlined) and `--text` variants. 44px tall in cards, `.btn--lg` 52px at the bottom of a screen. 12px corners. One primary per screen. Labels never wrap.
- **Touch:** every tap target at least 44x44pt (`.tap-target`). Press feedback utilities: `.press-scale` (buttons, chips), `.press-tint` (cards, rows), `.press-dim` (text links). No hover styles, since the app is mobile-only.
- **Focus:** a 2px `--color-primary-fill` ring with a 2px gap, keyboard and switch control only (`:focus-visible`).
- **Motion (new):** `--ease-out`, `--ease-drawer`; `--dur-fast` 160, `--dur` 200, `--dur-slow` 300ms. Written patterns: screens push from the right with edge-swipe back, sheets rise and drag down, tab switches are instant, celebrations play once or twice, Reduce Motion means fades.

## 5. Content and edge cases
- **Rules (new):** empty states are one line plus one action; counts use correct plurals; long names clamp to 2 lines; long emails and usernames wrap; comparison stats never show 0%; button labels fit on one line.
- **Utilities:** `.clamp-2`, `.wrap-anywhere`, `.empty-state`.
