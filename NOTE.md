# Bundle Builder Keyboard Accessibility Fix

## What I picked

Two WCAG 2.1 AA violations in the Bundle Builder's interactive product cards:

1. **WCAG 2.1.1 Keyboard** — Cards have `role="button"` and `tabindex="0"` but no `keydown` handler, so pressing Enter or Space does nothing.
2. **WCAG 2.4.7 Focus Visible** — No `:focus-visible` CSS on cards, tabs, or the CTA button. The global rule in `base.css` uses `currentcolor` — near-invisible against the white border.

## Why it's highest impact

The Bundle Builder is the site's primary revenue feature — a custom multi-select interface where customers choose knives and unlock tiered discounts. Every other page uses standard Shopify components. This is the one hand-rolled widget, and it is completely unusable via keyboard:

- Tab lands on a card → Enter/Space → nothing happens
- No visible focus ring → user cannot tell where they are in the grid
- WCAG 2.1.1 is a Level A (must-fix) criterion; failure means the entire feature is inaccessible to keyboard and switch-access users

The fix is fewer than 25 lines across two files with zero regressions for mouse users.

## What I did

**`assets/bundle-builder.js`** — Added `#initKeyboardNav()` called from `connectedCallback()`. It attaches a `keydown` listener to every `.bundle-card` and dispatches a synthetic `MouseEvent('click')` on Enter or Space, delegating to the existing `handleCardClick` handler.

**`assets/bundle-builder.css`** — Added `3px solid #FFD380` outlines via `:focus-visible` on `.bundle-card`, `.bundle-tabs__tab`, and `.bundle-summary__cta`. The golden accent colour gives strong contrast against the dark background.

## What I'd do next

- Add `aria-live="polite"` to the progress text so screen readers announce selection count changes without moving focus
- Test with NVDA + Chrome and VoiceOver + Safari to verify role announcements are correct
- Fix the cart drawer shipping-threshold bug (`>` should be `>=`) — silently under-reports free-shipping eligibility
