---
name: handoff-spec
description: Use when turning a design (Figma link/description, screenshot, or rough sketch) into a structured developer handoff spec — props/API, states, tokens, responsive behavior. Triggers on requests like "write a handoff spec for this component", "spec this out for engineering", "turn this design into dev-ready documentation".
---

# Design-to-dev handoff spec

Produce a structured spec an engineer can implement from without asking clarifying questions. If the source
design is ambiguous on a point below, ask rather than guessing — a wrong guess here becomes a wrong component.

## Spec structure

1. **Component name & purpose** — one line.
2. **Anatomy** — the named parts (e.g. "icon slot, label, trailing chevron") and which are optional.
3. **Props / API** — name, type, default, description. Reuse existing design-system naming conventions for
   `variant`/`size`/`state` rather than inventing new ones — check [[design-system-audit]] conventions if this
   codebase has an existing component library.
4. **States** — default, hover, focus, active, disabled, loading, error — only the ones that actually apply.
   For each, note what visually changes (which token/style, not just "looks different").
5. **Tokens used** — the actual design tokens (color, spacing, radius, typography) referenced, not raw values.
   Flag anything that doesn't map to an existing token as a new-token request.
6. **Responsive / adaptive behavior** — breakpoints where layout or sizing changes, if any.
7. **Accessibility notes** — semantic element, required ARIA, keyboard behavior. Hand off to the `a11y-review`
   skill for a full pass if this is a net-new interactive pattern.
8. **Content/copy rules** — truncation, max length, pluralization, empty states.

## Output format

Markdown, one section per heading above. Skip sections that don't apply rather than padding them out.
