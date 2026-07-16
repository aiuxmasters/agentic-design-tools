---
name: design-system-audit
description: Use when auditing a frontend codebase for design-system drift — hardcoded colors/spacing instead of tokens, duplicate one-off components that should use a shared primitive, or inconsistent variant naming across components. Triggers on requests like "audit our design system usage", "find token violations", "check for hardcoded styles".
---

# Design system audit

Audit a codebase against its design system and report drift — do not fix anything automatically unless asked.

## What to check

1. **Hardcoded values instead of tokens.** Search styles (CSS/SCSS/CSS-in-JS/Tailwind config) for raw hex colors,
   raw px spacing, and raw font sizes where a token exists that matches or is close to that value. Flag each with
   file:line and the token it should probably be.
2. **Duplicate primitives.** Look for components that reimplement something the design system already provides
   (e.g. a hand-rolled button, badge, or modal instead of importing the shared one). Flag by name and location.
3. **Variant/prop naming drift.** Compare prop names and enum values across similar components (e.g. `size` vs
   `variant` vs `type` used inconsistently, or `sm/md/lg` vs `small/medium/large` mixed across the codebase).
4. **Accessibility regressions relative to the system's primitives.** If a one-off component skips focus states,
   ARIA attributes, or color-contrast handling that the shared primitive provides, flag it.

## How to report

Group findings by severity (breaks visual consistency > breaks a11y > minor naming nit), each with:
- file:line
- what's wrong
- what it should be instead (the token, the shared component, the consistent name)

Do not restyle or refactor unless the user explicitly asks you to apply fixes after reviewing the findings.
