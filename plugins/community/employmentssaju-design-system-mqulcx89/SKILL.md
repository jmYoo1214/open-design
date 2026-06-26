---
name: employments-saju-design-system
description: Source-backed design system extracted from jmYoo1214/EmploymentsSaju for 직장인 치트키 / App-in-Toss style prototypes.
user-invocable: true
---

# EmploymentsSaju Design System

## What is inside

- `DESIGN.md`: canonical tokens and usage rules.
- `colors_and_type.css`: importable CSS variables and utility component classes.
- `brand.html`: Korean brand-kit preview.
- `brand-spec.md`: OKLCH core palette and posture rules.
- `source_examples/`: preserved source evidence components.
- `context/github/`: bounded GitHub intake snapshots.

## Source context

Extracted from `https://github.com/jmYoo1214/EmploymentsSaju` using git-clone intake. Key evidence: `client/src/styles/global.css`, `style.css`, `client/src/components/ShareCard.jsx`, `client/src/components/Header.jsx`, and `client/src/data/iljuAnimals.js`.

## When to use this skill

Use it for 직장인 치트키 / EmploymentsSaju / App-in-Toss prototypes, landing pages, mobile utility screens, calculator flows, fortune/result cards, and shareable mini-game interfaces.

## How to use

1. Read `DESIGN.md` first.
2. Import `colors_and_type.css` in HTML prototypes.
3. Use neutral app surfaces for utility screens.
4. Reserve five-element gradients for fortune/result/share cards.
5. Keep mobile touch targets at least 44px and primary actions blue.

## Design system highlights

- Toss-like blue action system: `#3182F6` / `#1B64DA`.
- Korean mobile typography: Pretendard + system fallback.
- App background: `#F9FAFB`; card surface: `#FFFFFF`; text: `#191F28`.
- Radius ladder: 8, 12, 16, 24px.
- Share card motif: 24px radius, gradient background, central animal/result, watermark.

## Provenance

Formalized by Open Design from candidate 1ba8eed9-82e3-4af8-81c9-4e2776aecaa6.
