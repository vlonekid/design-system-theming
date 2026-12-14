---
name: "Design System & Theming"
description: "Build a token-driven design system for a website: color and type scales, dark/light themes without flash, spacing and layout, reusable components, motion with reduced-motion fallbacks, and accessibility baseline. Use before writing UI code or when unifying an inconsistent interface."
license: MIT
compatibility: OpenCode, Claude Code, Codex, Cursor
metadata:
  version: "1.0.0"
  skill: "design-system-theming"
  part: "02/13 — Website Builder Skills"
  tags: "design-system, css, design-tokens, dark-mode, theming, components, frontend"
---

# Design System & Theming

Build the visual system before the pages: semantic tokens, typography, themes, layout rules, and a small set of reusable components. The goal is consistency and speed, not a 200-component library.

## When to use this skill

- Starting UI work on a new site or redesign.
- The site has inconsistent colors, spacing, buttons, or cards.
- You need dark/light theming with no flash and a smooth toggle.
- You are building forms, tabs, menus, drawers, modals, or toasts and want them accessible by default.
- You want to hand off a token sheet to another developer.

For Persian/RTL specifics, use the companion skill `persian-rtl-ui`.

## Workflow

### 1. Define semantic tokens

Name tokens by role (`--bg`, `--surface`, `--text`, `--text-muted`, `--border`, `--brand`, `--brand-ink`, `--danger`), never by palette (`--green-500`). Components consume roles only.

Set `color-scheme` on each theme so native controls match.

### 2. Typography and spacing

- One primary font (two only with a clear role split). Self-host; `font-display: swap`; preload the main weight.
- Use a modular scale and consistent line heights. Persian body text needs more line height (~1.8–2.0).
- Spacing scale: 4/8/12/16/24/32/48/64px.
- Radii, shadows, container width, and breakpoints as tokens.

### 3. Themes

- Define a real light palette; never `filter: invert()` the whole page.
- Keep the brand accent recognizable in both themes; use a darker readable variant for text on light surfaces.
- Apply the saved theme before first paint with a tiny blocking script.
- Toggle with a circular reveal using View Transitions and a fallback when unsupported.
- Respect `prefers-reduced-motion` and persist the user's choice.
- Test both themes on every critical page and state.

### 4. Layout and responsive

- Fluid container padding, CSS grid with `minmax(0, 1fr)` tracks.
- Breakpoints: 480 / 768 / 1024 / 1440. Test 320, 390, 768, 1024, 1440.
- Zero horizontal overflow at every width.
- Touch targets ≥ 44×44px; sticky headers must not hide anchor targets.

### 5. Component inventory

Header, nav, mega menu, mobile drawer, hero, product/content cards, filters, tabs, forms, buttons, badges, modal, toast, pagination/load-more, quantity stepper, reviews, footer. Define states for each: default, hover, focus-visible, active, disabled, loading, error, empty.

### 6. Motion

120–250ms for UI feedback, 300–500ms for theme/page transitions; animate `transform`/`opacity` only; disable non-essential motion under `prefers-reduced-motion`. Never make content depend on an animation to become visible.

### 7. Accessibility baseline

Contrast 4.5:1 for text / 3:1 for large text and UI edges; visible `:focus-visible`; skip link; landmarks; labels for every control; `aria-live` for dynamic results and toasts; `role="dialog"` + focus trap for modals.

## Deliverables

- Token sheet (CSS custom properties for both themes).
- Type and spacing scale.
- Component state inventory.
- One responsive page rendered in both themes as proof.
- Short usage notes: do and don't per component.

## References

| File | Contents |
|---|---|
| `references/design-system.md` | Full token examples, theme script, reveal toggle, responsive rules, component patterns, accessibility and content design checklists |

## Output contract

Report: tokens defined, themes verified, viewports tested, components built and their states, and any accessibility or contrast issues still open. Do not call the UI "systematized" if components still hardcode colors or spacing.
