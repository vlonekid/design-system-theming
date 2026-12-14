# Design System Reference

## 1. Semantic tokens

```css
:root {
  --bg: #071006;
  --surface: #0d1a0f;
  --surface-2: #122416;
  --text: #f3f7f1;
  --text-muted: #9fb3a8;
  --border: rgba(255, 255, 255, 0.10);
  --brand: #b6ff3c;
  --brand-ink: #071006;
  --danger: #ff6b6b;
  --radius-sm: 10px;
  --radius-md: 16px;
  --radius-lg: 24px;
  --shadow-1: 0 8px 30px rgba(0, 0, 0, 0.25);
  --container: 1240px;
  --space-1: 4px;
  --space-2: 8px;
  --space-3: 12px;
  --space-4: 16px;
  --space-6: 24px;
  --space-8: 32px;
  --space-12: 48px;
  --space-16: 64px;
  --ease: cubic-bezier(0.2, 0.8, 0.2, 1);
  color-scheme: dark;
}

[data-theme="light"] {
  --bg: #f6f4ec;
  --surface: #fffdf7;
  --surface-2: #eeeade;
  --text: #101a12;
  --text-muted: #536157;
  --border: rgba(7, 16, 6, 0.12);
  --brand: #58b800;
  --brand-ink: #071006;
  --shadow-1: 0 8px 30px rgba(7, 16, 6, 0.10);
  color-scheme: light;
}
```

Rules:

- Components use semantic tokens (`--surface`, `--text-muted`), never palette names.
- Check contrast for text, icons, focus rings, badges, and disabled states in both themes.
- Do not invert the whole page for dark mode. Define a real palette.
- Keep the brand accent recognizable. In light mode, use a darker readable green for text and the bright green for fills/badges.

## 2. Typography

- One primary family; two only with a clear role split.
- Self-host fonts; avoid blocking third-party requests.
- `font-display: swap`; preload the main weight only.
- Persian/Arabic body line-height: roughly `1.8`–`2.0`; headings `1.3`–`1.5`.
- No negative letter-spacing for Persian/Arabic.
- Body text ≥ 16px on mobile; inputs ≥ 16px to prevent iOS zoom.
- Use `Intl.NumberFormat("fa-IR")` or server-side formatting for Persian digits.
- Test long titles, mixed Persian/English, and numbers inside RTL text.

## 3. Dark/light theme without a flash

Put this in `<head>` before or right after the stylesheet:

```html
<script>
(function () {
  try {
    var saved = localStorage.getItem("site-theme");
    var theme = saved === "light" || saved === "dark"
      ? saved
      : (matchMedia("(prefers-color-scheme: light)").matches ? "light" : "dark");
    document.documentElement.dataset.theme = theme;
  } catch (e) {}
})();
</script>
```

Toggle with a circular reveal from the button, with a reduced-motion fallback:

```js
function setTheme(next, x, y) {
  const apply = () => {
    document.documentElement.dataset.theme = next;
    try { localStorage.setItem("site-theme", next); } catch (e) {}
  };

  const reduce = matchMedia("(prefers-reduced-motion: reduce)").matches;
  if (!document.startViewTransition || reduce) {
    apply();
    return;
  }

  const radius = Math.hypot(
    Math.max(x, innerWidth - x),
    Math.max(y, innerHeight - y)
  );

  const transition = document.startViewTransition(apply);
  transition.ready.then(() => {
    document.documentElement.animate(
      {
        clipPath: [
          `circle(0px at ${x}px ${y}px)`,
          `circle(${radius}px at ${x}px ${y}px)`
        ]
      },
      {
        duration: 450,
        easing: "ease-out",
        pseudoElement: "::view-transition-new(root)"
      }
    );
  });
}
```

Rules:

- Persist the choice; default to system preference or the brand default.
- Keep a fallback for browsers without View Transitions.
- Respect `prefers-reduced-motion`.
- Do not animate full-page screenshots or huge blurs on low-end phones.
- Test theme changes on every critical page and the mobile drawer.

## 4. Layout and responsive rules

```text
small:  ≤ 480px
mobile: 481–767px
tablet: 768–1023px
desktop: 1024–1439px
wide:   ≥ 1440px
```

- Max-width container + fluid padding: `padding-inline: clamp(16px, 4vw, 48px)`.
- CSS grid for page layout; avoid absolute positioning for content.
- `minmax(0, 1fr)` in grid tracks prevents overflow from long words.
- Test 320, 390, 768, 1024, 1440. No horizontal scroll at any width.
- Touch targets ≥ 44×44px with spacing.
- Sticky headers must not cover anchor targets; use `scroll-margin-top`.
- Mobile drawers lock body scroll, trap focus, close on Escape, and restore focus.

## 5. Component inventory and states

Header, mega menu, age gate, cards, quantity stepper, filters, tabs, forms, reviews, toast, footer.

### Header

- Logo, primary nav, search, account, wishlist, cart, theme toggle.
- Sticky with a compact state on scroll.
- Mobile: menu button, drawer, close button, focus trap, `aria-expanded`.
- Cart count comes from the platform, not hardcoded.

### Mega menu

- Trigger with hover and keyboard focus.
- `aria-expanded`, `aria-controls`, visible focus state.
- Escape closes; focus returns to the trigger.
- Essential navigation must not live only in hover menus.

### Age gate

- `role="dialog"`, `aria-modal="true"`, labelled title, focus trap.
- Remember choice in `localStorage`; state it is a courtesy gate, not legal verification.
- Do not block crawlers from underlying content unless the business requires it.

### Product/content card

- Fixed aspect ratio image with `object-fit: cover`.
- Badges use text, not color alone.
- Title link, price/meta, rating, stock state.
- Add-to-cart/wishlist actions have accessible names.
- Never nest interactive elements inside a link.

### Quantity stepper

- `inputmode="numeric"`, `min`, `max`, `step`, visible label.
- Buttons have accessible names; disabled states are real.
- Debounce network updates; do not fire on every keystroke.

### Filters

- Work as a normal GET form without JavaScript.
- Enhance with AJAX only after the server-side version is correct.
- Preserve state in the URL; show active filters and reset.
- Use `aria-live` for result counts.

### Tabs

- `role="tablist"`, `role="tab"`, `role="tabpanel"`, `aria-selected`.
- Arrow keys, Home, End.
- Prefer URL-addressable states for crawlable or shareable content.

### Forms

- Visible label for every input; placeholder is not a label.
- Inline error text linked with `aria-describedby`; error summary for long forms.
- Loading state on submit; prevent double-submit.
- Success/failure messages announced with `aria-live`.

### Toast

- `aria-live="polite"` for success, `assertive` only for errors.
- Auto-dismiss with enough time; pause on hover/focus.
- Never the only place an error is shown.

## 6. Motion

- Duration: 120–250ms for UI feedback, 300–500ms for page/theme transitions.
- One or two easing curves, used consistently.
- Animate `transform` and `opacity`, not layout properties.
- Respect `prefers-reduced-motion: reduce`.
- No autoplay video with sound.
- Never hide content until JavaScript reveals it. If using reveal animations, add a no-JS fallback and a safety timeout.

## 7. Accessibility baseline

- WCAG 2.2 AA for core flows.
- Contrast 4.5:1 normal text, 3:1 large text/UI boundaries.
- Visible `:focus-visible` on every interactive element.
- Skip link to main content.
- Landmarks: header, nav, main, footer; one `h1` per page.
- Images: meaningful `alt`; decorative `alt=""`.
- Forms: labels, instructions, errors, autocomplete.
- Keyboard: everything reachable; no keyboard traps.
- `lang` on the document and foreign-language passages.

## 8. Content design

- Real copy, not lorem ipsum, in the final layout.
- Persian punctuation: «» quotes, ؛ semicolon, ، comma.
- No machine-translated checkout text; install the language pack or translate specific strings.
- Label demo products, prices, reviews, and contact details.
- Age-restricted products need a policy page and disclaimer; a client-side gate is not legal verification.

## 9. Exit gate

- [ ] Tokens are defined and used by components.
- [ ] Both themes pass contrast and visual checks.
- [ ] Breakpoints from 320 to 1440 have no horizontal overflow.
- [ ] Keyboard navigation and focus states work.
- [ ] Mobile drawer and mega menu are keyboard accessible.
- [ ] Reduced-motion mode is usable.
- [ ] Real content is rendered in every component state.
