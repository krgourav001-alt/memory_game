# Product Requirements Document — Dark Mode

## Overview
Purpose: Add a persistent, accessible dark mode to the Memory Game to improve usability in low-light conditions and match user preferences.
Target artifact: UI and behavior changes to `memory-game.html` in this repo.

## Objectives
- Primary: Provide a toggleable dark theme that persists across sessions.
- Secondary: Respect OS preference (`prefers-color-scheme`) and preserve existing accessibility and performance.

## Success Metrics
- Adoption: ≥ 20% of active users toggle dark mode within 30 days (product metric).
- Performance: No measurable regression in load time (≤ 100ms increase).
- Accessibility: All updated UI elements meet WCAG AA contrast.

## Scope
In-scope:
- Add theme variables and `.dark` overrides.
- Add a header toggle control with keyboard/ARIA support.
- Persist theme choice in `localStorage`.
- Replace hard-coded backgrounds with CSS variables.
Out-of-scope:
- Additional themes beyond light/dark, major visual redesigns.

## Stakeholders
- Product Owner: (you)
- Developer: implements code changes
- QA: verifies functionality, accessibility, persistence
- Designer: optional color & contrast review

## User Stories
- As a user in low light, I want a dark theme so the UI is easier on my eyes.
- As a returning user, I want my theme choice saved so I don't reselect it.
- As an assistive-tech user, I want keyboard and ARIA support so the toggle is discoverable.

## Functional Requirements
- Toggle: A theme toggle control in the header; operable by mouse and keyboard; exposes `aria-pressed` and label.
- Persistence: Save selected theme under `memoryGameTheme` in `localStorage` and apply on load.
- OS Preference: Default to `prefers-color-scheme` when no saved preference.
- Theming: Use CSS custom properties (`:root`) and a `.dark` override for colors.
- Non-regression: Game logic, animations, and local score storage unchanged.

## Non-Functional Requirements
- Performance: Theme switch must be instantaneous with no page reload.
- Compatibility: Works on modern browsers (Chrome, Safari, Firefox, Edge).
- Size: Minimal file-size impact; prefer small inline CSS/JS edits.

## Accessibility
- Contrast: All foreground/background combinations meet WCAG AA.
- Keyboard: Toggle focusable and operable with Enter/Space.
- ARIA: Toggle has `aria-pressed` and accessible label.
- Motion: Honor `prefers-reduced-motion` for animations if applicable.

## Design & Implementation Notes
- Keep current `:root` as light defaults; place dark values under `body.dark`.
- Replace `background: white` usages with `background: var(--card-front)`.
- Add a small icon/text toggle (`🌙` / `☀️`) in the header.
- JS: `applyTheme(theme)` helper, read/write `localStorage`, respect `prefers-color-scheme`.
- Persistence key: `memoryGameTheme`.

## Implementation Plan (Tasks)
1. Update CSS variables and add `.dark` overrides.
2. Replace fixed backgrounds to use variables.
3. Add toggle button markup and styles.
4. Add JS for load/save theme and toggle handler.
5. QA: visual, keyboard, accessibility checks; adjust colors for contrast.

## Milestones & Timeline
- Day 0: PRD approved.
- Day 1: Development + basic manual tests.
- Day 2: QA & accessibility fixes.
- Day 3: Merge and release.

## Risks
- Contrast failures requiring designer adjustments.
- Visual regressions in elements that used implicit white backgrounds.
- `localStorage` unavailable (handle gracefully by falling back to OS pref).

## Acceptance Criteria
- Toggle exists and is keyboard operable.
- Theme persists across reloads and sessions.
- No regressions to gameplay or layout.
- Accessibility: `aria-pressed` present and color contrast AA.
- QA sign-off completed.

## Deliverables
- `memory-game.html` updated with theme variables, toggle UI and JS logic.
- `PRD-dark-mode.md` (this file).
- QA checklist (visual, keyboard, contrast, persistence).
- Release note: "Adds dark mode toggle with persisted theme preference."

---

If you want, I can also open a PR for the existing branch `feat/dark-mode` and attach this PRD to it. Let me know.