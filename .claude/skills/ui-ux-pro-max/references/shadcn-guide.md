# shadcn/ui Guide

## What it actually is

shadcn/ui is not an installed dependency — it's a CLI that **copies component source code directly into your repo** (under e.g. `components/ui/`). The components are built on **Radix UI primitives** (for accessible behavior: focus management, keyboard nav, ARIA) styled with **Tailwind CSS**, using **class-variance-authority (cva)** for variants and **tailwind-merge + clsx** (via a `cn()` helper) for conditional class composition. Because the code lives in your repo, you own it outright — there's no version to bump, but also no automatic upgrades.

## Setup

```bash
npx shadcn@latest init
npx shadcn@latest add button card dialog dropdown-menu
```

`init` creates `components.json` (paths, Tailwind config location, aliasing) and a base `globals.css` with CSS-variable tokens. `add <component>` copies that component's source plus any Radix dependency it needs.

Works with Next.js, Vite, Remix, Astro, Laravel+Inertia, and others — it adapts import aliases and the Tailwind config path per framework during `init`. Requires Tailwind CSS v3 or v4 (v4 uses CSS-first `@theme` config instead of `tailwind.config.js` — check which one a given `init` produced before hand-editing config).

## Theming via CSS variables — this is the step most people skip

All color is driven by HSL/OKLCH CSS variables in `globals.css`, switched by a `.dark` class (or `data-theme` attribute):

```css
:root {
  --background: 0 0% 100%;
  --foreground: 222 47% 11%;
  --primary: 222 47% 11%;
  --primary-foreground: 210 40% 98%;
  --secondary: 210 40% 96%;
  --muted: 210 40% 96%;
  --accent: 210 40% 96%;
  --destructive: 0 84% 60%;
  --border: 214 32% 91%;
  --input: 214 32% 91%;
  --ring: 222 47% 11%;
  --radius: 0.5rem;
}
.dark {
  --background: 222 47% 11%;
  --foreground: 210 40% 98%;
  /* ...etc */
}
```

**This is the actual integration point with the rest of this skill.** Take the palette chosen from `color-palettes.md` and the radius/shape direction chosen for the UI style in `ui-styles.md`, convert to HSL/OKLCH, and overwrite every token here. Shipping the default zinc/slate palette and `0.5rem` radius unchanged is the single biggest reason shadcn projects all look alike — see "Avoiding the generic shadcn look" below.

Typography is not themed via these variables — set the font through Tailwind's `fontFamily` config (or CSS `@theme` in v4) using the pairing chosen from `font-pairings.md`, loaded via `next/font`, Fontshare, or self-hosted files.

## The `cn()` utility and variant pattern

```ts
import { clsx } from "clsx"
import { twMerge } from "tailwind-merge"
export function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
```

Used everywhere to let a component's default classes be safely overridden by consumer-passed `className` props without specificity fights. Variants (size, intent, etc.) are defined with `cva`:

```ts
const buttonVariants = cva("base classes...", {
  variants: {
    variant: { default: "...", destructive: "...", outline: "...", ghost: "..." },
    size: { default: "...", sm: "...", lg: "...", icon: "..." },
  },
  defaultVariants: { variant: "default", size: "default" },
})
```

To customize beyond tokens (e.g. a brand-specific button shape), edit the variant classes directly in `components/ui/button.tsx` — that file is yours to change, not a black box.

## Component inventory

**Inputs & forms**: Button, Input, Textarea, Checkbox, RadioGroup, Switch, Slider, Select, Combobox (Command + Popover), Form (react-hook-form + zod resolver wrapper), Calendar, Date Picker, Input OTP.

**Overlays**: Dialog, Alert Dialog, Sheet (slide-over panel), Drawer (mobile-friendly bottom sheet), Popover, Tooltip, Hover Card, Dropdown Menu, Context Menu, Command (cmdk-powered command palette).

**Navigation**: Navigation Menu, Menubar, Tabs, Breadcrumb, Pagination, Sidebar (composable app-shell sidebar block).

**Feedback & status**: Alert, Badge, Progress, Skeleton, Toast (the project has migrated to **Sonner** for toasts — prefer it over the older `use-toast` pattern in new builds).

**Data display**: Card, Table, Data Table (TanStack Table wrapper for sorting/filtering/pagination), Avatar, Separator, Scroll Area, Carousel, Accordion, Collapsible, Chart (Recharts wrapper with themeable tokens).

**Layout utility**: Resizable (panel groups), Aspect Ratio, Toggle, Toggle Group.

## Avoiding the generic shadcn look

The default theme (zinc neutrals, default `0.5rem` radius, Inter, default shadow scale) is now instantly recognizable as "unstyled shadcn." To avoid that:

1. Replace every CSS variable token with values derived from your chosen palette (`color-palettes.md`) — don't leave zinc/slate defaults.
2. Change `--radius` deliberately to match the UI style direction: near-0 for Brutalism/Swiss minimal, 0.75rem+ for Claymorphism/Playful, asymmetric per-component overrides for a more custom feel.
3. Swap the font from Inter to the pairing chosen in `font-pairings.md` and re-check type scale — shadcn's default text sizing assumes Inter's metrics.
4. Reconsider the shadow/elevation scale — default shadows are very subtle; a Neumorphism or Claymorphism direction needs custom shadow tokens, not the default `shadow-sm`/`shadow-md` utilities untouched.
5. Customize at least one signature component (per `SKILL.md` §2's "signature element") rather than shipping every component at stock appearance.

## Pitfalls

- **No auto-updates.** Since code is copied in, upstream fixes/improvements don't propagate — periodically re-`add` a component (carefully diffing your customizations) if you need an upstream fix.
- **Version drift.** Components added months apart may rely on slightly different internal conventions (e.g. toast vs. sonner) — audit for consistency periodically.
- **Don't break Radix's accessibility for free.** These primitives ship correct focus trapping, `aria-*` wiring, and keyboard nav out of the box — if you override `focus-visible` styles, replace them with an equally visible alternative, don't delete them.
- **Don't fight Tailwind's cascade with another component library's CSS** (e.g. importing a separate Bootstrap/MUI alongside shadcn) — pick one system per project to avoid specificity wars, consistent with the CSS-specificity caution in `SKILL.md` §7.
- **Tailwind v3 vs v4 config drift.** If a codebase mixes both `tailwind.config.js` (v3 style) and `@theme` CSS blocks (v4 style) after an upgrade, tokens silently stop applying — confirm which version a project is on before adding new design tokens.

## Blocks and registries

Beyond individual components, the ecosystem provides pre-assembled **blocks** (full sections like a dashboard layout, login page, or pricing table) and third-party **registries** (custom component sets installable via the same `shadcn add <url>` CLI flow). Useful for scaffolding quickly — but always run them through the same customization pass above before shipping, since blocks ship with the same default theme tokens.
