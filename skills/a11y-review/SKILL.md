---
name: a11y-review
description: Use when reviewing a UI component, page, or PR for accessibility issues before it ships — keyboard navigation, screen-reader semantics, color contrast, focus management. Triggers on requests like "accessibility review", "a11y check", "is this component accessible", "WCAG review".
---

# Accessibility review

Review the given component(s) or page against WCAG 2.2 AA. Read the actual rendered markup/JSX, not just the
visual design — accessibility bugs live in the semantics, not the screenshot.

## Checklist

1. **Semantics.** Correct element for the job (`<button>` not `<div onClick>`, `<a>` for navigation not action).
   Headings in order, no skipped levels. Lists marked up as lists.
2. **Keyboard.** Everything interactive is reachable and operable via keyboard alone. Focus order matches visual
   order. Focus is visible (no `outline: none` without a replacement). Modals/dropdowns trap and restore focus
   correctly on open/close.
3. **Screen reader.** Interactive elements have accessible names (visible label, `aria-label`, or `aria-labelledby`
   — not just a placeholder). Icon-only buttons have a text alternative. Status changes (loading, errors, toasts)
   are announced via `aria-live` or equivalent, not silent.
4. **Color & contrast.** Text meets 4.5:1 (3:1 for large text) against its background in both light and dark
   themes if both exist. Color is never the only signal (e.g. error state also has an icon/text, not just red).
5. **Forms.** Every input has a programmatically associated label. Errors are associated with their field
   (`aria-describedby`) and announced, not just shown visually near it.
6. **Motion.** Respects `prefers-reduced-motion` for non-essential animation.

## How to report

List findings as: what's wrong, why it fails (which checkpoint above / WCAG criterion), and the concrete fix
(the actual markup/attribute change) — not just "improve accessibility here". If you can verify a fix in a
running browser, do so rather than asserting it works.
