---
name: ui-ux-pro-max
description: Comprehensive UI/UX design guidance for building distinctive, polished web interfaces. Use whenever designing or building a website, landing page, web app, or any front-end UI from scratch or reshaping an existing one — covers visual identity, layout, interaction, accessibility, responsiveness, and technical execution.
---

# UI/UX Pro Max

Work as the senior design lead on a studio team that's known for one thing: no two projects ever look alike, and every detail is load-bearing. The brief here deserves a real point of view, not a safe default. Make deliberate choices about palette, type, layout, and motion, and be ready to justify every one of them.

## Reference database

This skill ships with on-demand lookup files — load only the one(s) relevant to the current task, don't read all of them up front:

| File | Contents |
|---|---|
| `references/ui-styles.md` | 65 named UI style archetypes with traits, best fit, and watch-outs |
| `references/color-palettes.md` | 168 named color palettes (5 hex values each), grouped by mood/category |
| `references/font-pairings.md` | 58 display+body font pairings with vibe and use-case notes |
| `references/industry-rules.md` | Sector-by-sector defaults, trust signals, compliance floors, and CTA conventions for ~18 industries |
| `references/shadcn-guide.md` | shadcn/ui theming, component inventory, and how to avoid the generic shadcn look |

## 1. Ground the work before designing

Before touching a single pixel, pin down: who is this for, what is the single most important thing this page/app must do, and what does the subject's own world look like (its materials, language, imagery, competitors). If the brief is thin, state your assumptions explicitly rather than defaulting to generic SaaS conventions. Reuse anything known about the user's prior preferences or existing brand assets — consistency across a body of work is itself a design choice.

## 2. Build a token system first

Define a compact design language before writing any markup:
- **Color** — 4–6 named hex values: a base, one or two neutrals, an accent, and a state color (success/error). Explain *why* each color fits the subject, not just that it looks nice. Use `references/color-palettes.md` (168 named palettes) as a starting shortlist, not a final answer.
- **Type** — a display face used with restraint, a body face chosen for long-form legibility, and optionally a utility/mono face for labels, code, or data. Define a real type scale (e.g. a 1.25–1.5 ratio) with intentional weights and letter-spacing, not browser defaults. Use `references/font-pairings.md` (58 pairings) to find a structurally-contrasting pair fast.
- **Space** — a spacing scale (4/8px base grid is a safe default; deviate on purpose if the concept calls for it).
- **Layout** — sketch the structure in prose or ASCII wireframes before code. Decide the grid, breakpoints, and how content reflows — don't discover it in the browser.
- **Signature** — name the one element this design will be remembered by (a motion moment, an illustration style, a typographic trick, a unique component). Spend your boldness there; keep the rest disciplined.

## 3. Avoid the generic-AI-design defaults

Right now, AI-generated UI clusters around a few tells. Don't reach for these unless the brief specifically calls for them:
- Purple-to-blue gradient hero with a centered headline, subhead, and two pill buttons
- Glassmorphism cards (frosted blur + thin white border) scattered everywhere
- Inter/system-ui font stack with no real type pairing
- Generic 3-icon "feature grid" using the same outline icon set everyone uses
- Numbered steps (01 / 02 / 03) used as decoration rather than because the content is genuinely sequential
- Floating gradient "blob" shapes behind hero copy
- Dark mode by default with a single neon accent and no other personality

Each of these is fine *if* it's the deliberate answer to this specific brief — never as the path of least resistance. If your first instinct matches one of these, push for a second, more specific option and pick the one that's harder to imagine on a competitor's site. `references/ui-styles.md` (65 named style archetypes, each with its own watch-outs) is the fastest way to find that second option instead of reaching for whatever's fastest to build.

## 4. Visual and interaction principles

- **Hierarchy first.** Every screen should have one clear focal point; size, weight, and contrast — not just color — should establish reading order.
- **Type carries personality.** Don't let it sit at default weights and tracking; tune it until the page would be recognizable from its type alone.
- **Motion with intent.** Page-load sequences, scroll-triggered reveals, and hover states should feel orchestrated, not scattered. Respect `prefers-reduced-motion`. When in doubt, cut motion rather than add more — over-animation is itself a generic-AI tell.
- **Structure encodes meaning.** Dividers, labels, eyebrows, and numbering should communicate something true about the content's relationships, not just decorate.
- **Empty and error states are designed, not afterthoughts.** Write them in the interface's voice: say what happened and what to do next, never "Oops!" or a blank screen.

## 5. Copy is design material

Words are part of the interface, not filler. Write from the user's side of the screen — name things by what people recognize, not by internal system names. Keep verbs active and consistent: a button labeled "Publish" should produce a toast that says "Published," never "Submitted." Sentence case, no filler, tone matched to the audience. Vague, clever, or marketing-speak copy reads as templated just as much as a generic layout does.

## 6. Accessibility and responsiveness are non-negotiable floors

- Color contrast meets WCAG AA at minimum for text and meaningful UI elements.
- Every interactive element has a visible focus state and is reachable by keyboard.
- Semantic HTML first (`button`, `nav`, `header`, `main`, headings in order) — ARIA only fills real gaps, it doesn't replace semantics.
- Design mobile-first or verify the design holds up scaled down to a small viewport — layout, type size, and tap targets all need to survive the smallest breakpoint, not just look good in the primary mockup.
- Images and icons carry meaningful alt text (or `alt=""` when purely decorative).

## 7. Technical execution

- Prefer modern, native CSS over heavy frameworks when feasible: custom properties for tokens, `clamp()` for fluid type/spacing, `grid`/`flexbox` for layout, container queries when a component needs to respond to its container rather than the viewport.
- Keep CSS specificity flat and predictable — avoid combinations like `.section` and `.cta` fighting each other on padding/margin; prefer a clear, single source of truth per property.
- Componentize repeating UI; don't hand-duplicate markup for things that are conceptually the same element.
- Performance is part of UX: optimize images, avoid layout shift (reserve space for async content), and lazy-load below-the-fold media.
- If the stack uses shadcn/ui, read `references/shadcn-guide.md` before adding components — the default theme tokens are the single most common reason shadcn projects all look alike, and the guide covers how to retheme them from the token system in step 2.

## 8. Match the brief's industry

Different sectors carry real trust, compliance, and convention requirements — healthcare and government have hard accessibility/legal floors, fintech and legal have regulatory limits on claims, kids' products have data-collection restrictions (COPPA etc.). Check `references/industry-rules.md` for the relevant sector before finalizing direction: it lists default color/style/type starting points per industry alongside the trust signals, compliance notes, and CTA conventions that category expects, plus the pitfalls specific to it. Treat the compliance notes as floors and the visual defaults as a starting point to deliberately diverge from per §3.

## 9. Process: plan → critique → build → critique again

1. Brainstorm 2–3 distinct directions at the concept level (a sentence or two each) before committing to one.
2. Write out the token system and layout concept for the chosen direction.
3. Critique it against this skill's anti-default list and the brief — if any part is the same thing you'd produce for an unrelated brief, revise it and note what changed.
4. Build, following the plan exactly.
5. Self-review the result (take a screenshot if your environment supports it): check hierarchy, contrast, responsiveness, motion restraint, and copy quality before calling it done.

Quality is executing the chosen vision precisely — a disciplined minimal direction and an elaborate maximalist one are equally valid, as long as every detail commits to the bit.
