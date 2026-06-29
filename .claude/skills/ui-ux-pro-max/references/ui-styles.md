# UI Style Database (65 archetypes)

A catalogue of named UI style directions. Pick one (or a deliberate hybrid of two) as the concept anchor in step 2 of `SKILL.md` — never default to whichever is fastest to build. Each entry: **traits → best fit → watch out for**.

## Foundational / Modernist

1. **Swiss / International Typographic** — grid-driven, sans-serif (Helvetica/Akzidenz lineage), strong baseline alignment, red/black/white accents. → Editorial, institutional, portfolio. Watch: can read as cold without a warm accent or photography.
2. **Bauhaus** — primary colors, geometric shapes (circle/triangle/square as motifs), Futura-like geometric sans. → Arts, education, creative tools. Watch: avoid kitsch by keeping the palette to 3 hues max.
3. **Minimalism** — extreme negative space, one accent color, restrained type scale. → Luxury, productivity tools. Watch: can feel empty without a strong signature element.
4. **Scandinavian Minimalism** — soft neutrals, warm wood-tone accents, generous whitespace, rounded sans. → Home, wellness, lifestyle. Watch: avoid pure white-on-white with zero warmth.
5. **Japanese Minimalism (Ma)** — asymmetric negative space used as a compositional element, vertical rhythm, muted ink tones. → Editorial, craft, hospitality. Watch: needs real typographic discipline or it just looks unfinished.
6. **Flat Design** — no shadows/gradients, solid fills, iconography-led. → Mobile apps, dashboards. Watch: can feel dated post-2015 unless paired with strong color work.
7. **Material Design (Google)** — elevation via shadow, 8dp grid, ripple feedback, bold primary color. → Android-first products, enterprise tools. Watch: defaulting to stock Material looks templated; customize shape/elevation tokens.
8. **Material You (Material 3)** — dynamic color extraction, expressive shapes, personalized theming. → Consumer apps wanting per-user personalization. Watch: needs a real theming engine, not just a paint job.
9. **Fluent Design (Microsoft)** — acrylic blur, depth, light reveal on hover, light/dark parity. → Productivity suites, enterprise. Watch: acrylic effects are expensive; use sparingly.
10. **iOS Human Interface style** — SF Pro type, blur navigation bars, large titles, spring animations. → iOS-first consumer apps. Watch: don't reuse on web without adapting interaction model.

## Texture & Depth

11. **Neumorphism (Soft UI)** — low-contrast embossed shadows on a single-hue background. → Settings panels, controls, niche product UI. Watch: fails accessibility contrast almost by design — use only for low-stakes secondary controls.
12. **Claymorphism** — puffy rounded shapes, soft drop shadows, saturated pastel fills, 3D clay look. → Playful consumer apps, kids products. Watch: heavy to render at scale; keep to hero elements.
13. **Skeuomorphism** — real-world material textures (leather, paper, brushed metal) mapped onto UI. → Niche nostalgia products, music/creative tools. Watch: avoid wholesale unless ironically/intentionally retro.
14. **Glassmorphism** — frosted blur, translucency, thin light border, vivid background bleed-through. → Overlays, OS-level chrome, music players. Watch: among the most overused "AI default" looks — justify it or skip it.
15. **3D Isometric** — isometric illustration system for hero/feature sections, soft global lighting. → B2B SaaS explaining a process, fintech. Watch: commission/build a real illustration system, don't mix stock isometric packs.
16. **Holographic / Iridescent** — shifting gradient foils, chrome reflections, duotone shimmer. → Beauty, music, Gen-Z consumer. Watch: needs careful contrast control for text legibility.
17. **Liquid / Fluid Motion** — morphing blob shapes, metaball transitions, organic SVG animation. → Creative agencies, music, wellness. Watch: performance cost on lower-end devices.

## Bold & Maximal

18. **Brutalism (Web Brutalism)** — raw HTML aesthetic, default system fonts and borders used deliberately, harsh contrast, no border-radius. → Art portfolios, statement brands, editorial provocation. Watch: must look intentional, not unfinished.
19. **Maximalism** — dense layering of pattern, type, and color with no single focal restraint. → Fashion, music, entertainment. Watch: needs a strict internal grid to avoid chaos.
20. **Memphis Design** — squiggles, confetti shapes, clashing pastels and primaries, postmodern playfulness. → Creative agencies, youth brands. Watch: easy to tip into visual noise — anchor with one neutral zone.
21. **Collage / Cut-paper** — layered photography, torn-edge shapes, handmade textures. → Zines, music, nonprofit storytelling. Watch: requires real asset production, not stock clip-art.
22. **Y2K Revival** — chrome gradients, bubble type, low-poly 3D, frosted plastic. → Gen-Z fashion, nostalgia campaigns. Watch: easy to look costume-y without a modern technical execution.
23. **Vaporwave** — pastel pink/cyan gradients, Greek statuary, glitch type, VHS grain. → Music, niche entertainment. Watch: extremely genre-specific; rarely fits a general brief.
24. **Cyberpunk / Neon** — near-black backgrounds, magenta/cyan neon accents, glitch and scanline texture. → Gaming, Web3, entertainment. Watch: a single neon-on-black accent is the most common AI-default dark theme — push for a second distinguishing trait.
25. **Bold Color Block** — large flat panels of saturated, contrasting color dividing the page. → Campaign sites, events, youth brands. Watch: needs a strict 60/30/10 ratio or it overwhelms.
26. **Industrial / Raw Concrete** — exposed grid lines, concrete/metal textures, monospace labels. → Architecture, manufacturing, technical products. Watch: keep body text highly legible against textured backgrounds.

## Editorial & Content-led

27. **Broadsheet / Newspaper** — multi-column text, hairline rules, serif headlines, zero radius. → Long-form journalism, publishing. Watch: another common AI-default — only use when content is genuinely column-friendly long-form.
28. **Magazine Editorial** — large pull-quotes, asymmetric photo crops, oversized folio numbers. → Culture, lifestyle, agency case studies. Watch: needs real photography direction, not generic stock.
29. **Typographic Poster** — type as the entire visual system, minimal imagery, dramatic scale contrast. → Events, single-product launches. Watch: requires a genuinely strong typeface pairing to carry the whole page.
30. **Storytelling / Scrollytelling** — sequential scroll-triggered narrative sections, sticky visuals. → Long-form explainers, nonprofit impact reports. Watch: high build cost; degrade gracefully without JS/motion.
31. **Dark Academia** — deep burgundy/forest neutrals, serif display, vintage illustration, ornate dividers. → Publishing, education, literary brands. Watch: can skew too somber for commercial conversion goals.
32. **Hand-drawn / Sketch** — illustrated icons, imperfect line work, marker-style highlights. → Education, indie products, community platforms. Watch: commission a consistent illustrator style, don't mix sources.

## Grid & Layout Systems

33. **Bento Grid** — modular boxed grid of varied-size cards, each holding one idea/feature. → SaaS feature overviews, portfolios. Watch: extremely common right now — differentiate via content density and corner/shadow treatment, not the grid itself.
34. **Asymmetric Grid** — deliberately broken column alignment, overlapping elements. → Creative portfolios, fashion. Watch: needs an underlying grid discipline so "asymmetric" doesn't read as "misaligned."
35. **Split-screen Layout** — two-pane composition (image/copy or light/dark) used throughout. → Comparison products, dual-audience sites (e.g. consumer + business). Watch: collapse order matters a lot on mobile.
36. **Full-bleed Photography** — edge-to-edge imagery with minimal chrome, type overlaid directly. → Travel, hospitality, real estate. Watch: needs genuinely strong photography or it falls flat.
37. **Card-based App Store style** — rounded cards with consistent iconography, ratings, badges. → Marketplaces, app directories. Watch: default shadcn/Material card styling here looks generic — customize radius/elevation.
38. **Dashboard / Data-dense Enterprise** — dense tables, sparklines, sidebar nav, compact type scale. → Admin panels, analytics, B2B ops tools. Watch: information hierarchy matters more than decoration; test with real data volume.
39. **Sticky Sidebar Docs Layout** — fixed left nav, scrollable content, right-hand on-page TOC. → Documentation, knowledge bases. Watch: keep nav state and scroll-spy in sync.
40. **Single-page Long-scroll Landing** — one continuous narrative scroll, section-per-message. → Product launches, app marketing. Watch: needs clear section delineation so it doesn't blur into a wall of scroll.

## Tech / Product Conventions

41. **Soft Gradient SaaS (2020s default)** — purple-to-blue mesh gradient hero, rounded pill buttons, Inter type. → Generic SaaS — flagged explicitly as the current AI/template default in the main skill; use only with a deliberate twist.
42. **Developer Tool / Terminal Aesthetic** — monospace type, dark terminal palette, command-line motifs. → CLIs, APIs, infra tooling. Watch: don't apply to consumer-facing marketing pages wholesale.
43. **Web3 / Crypto Futuristic** — dark backgrounds, gradient orbs, glassy cards, sci-fi sans display type. → Crypto, DeFi, NFT platforms. Watch: heavily saturated category — push for one unexpected material or color choice.
44. **Enterprise Corporate Blue** — navy/blue palette, conservative sans, stock photography of people in offices. → Legacy enterprise, B2B sales. Watch: instantly forgettable unless the type and photography are genuinely art-directed.
45. **No-code/Tool Builder UI** — drag-handles, dashed drop-zones, inline property panels. → Builders, editors, internal tools. Watch: affordances must be unmistakably clear (what's draggable, droppable, editable).
46. **API/Reference Docs Style** — three-pane layout (nav / content / code samples), syntax-highlighted blocks. → Developer documentation. Watch: code sample readability beats visual flourish every time.
47. **Onboarding Wizard / Stepped Flow** — progress indicator, one task per screen, large illustration per step. → Setup flows, signup. Watch: don't force linear steps where a single form would do.

## Commerce & Hospitality

48. **E-commerce Product-first** — large product photography grid, sticky add-to-cart, trust badges. → Retail, DTC brands. Watch: image consistency (lighting, crop ratio) across the whole catalog is non-negotiable.
49. **Luxury Minimal (Fashion)** — generous whitespace, thin serif/high-contrast display type, monochrome product shots. → High-end fashion, jewelry. Watch: any clutter or discount-style badge instantly breaks the luxury read.
50. **Warm Hospitality / Restaurant** — textured warm neutrals, script or serif accents, food photography close-ups. → Restaurants, hotels, cafés. Watch: avoid generic "rustic chalkboard" clichés unless truly on-brand.
51. **Marketplace Grid** — dense filterable card grid, faceted search sidebar, rating stars. → Two-sided marketplaces. Watch: filter UX is the product here — design it before the visual skin.

## Playful & Audience-specific

52. **Playful Rounded (Kids/Family)** — large rounded shapes, bright primary palette, friendly mascot illustration. → Kids products, family apps, games. Watch: must still meet tap-target and contrast accessibility minimums.
53. **Corporate Memphis (Flat Illustration)** — flat human figures with disproportionate limbs, single-hue skin tones, abstract backgrounds. → Was the dominant 2018-2022 SaaS illustration style — now reads as generic/dated; avoid unless brief specifically wants that era.
54. **Retro Gaming / Pixel Art** — pixel-grid icons, limited palette, chunky bitmap type. → Indie games, gaming community platforms. Watch: keep UI text in a readable companion font, not pure pixel font, for body copy.
55. **Gradient Mesh Hero** — organic multi-color gradient as hero background, often paired with #41. → Music, creative tools, events. Watch: ensure foreground text contrast holds across the whole gradient range.
56. **Biophilic / Nature-inspired** — organic curves, botanical illustration, earthy greens, textured paper. → Wellness, sustainability, outdoors brands. Watch: avoid stock-photo houseplants as the only nod to "nature."
57. **Monochrome** — a single hue at varying tints/shades plus black/white, no secondary accent. → Architecture, design studios, photography portfolios. Watch: needs strong type and layout to avoid monotony.
58. **Duotone** — two-color photographic treatment (e.g. navy + orange overlay on all imagery). → Campaign sites, music, editorial features. Watch: pick a duotone pair with enough contrast for legibility over text.
59. **High-Contrast Accessibility-first** — large type, AAA contrast ratios, minimal reliance on color alone for meaning. → Government, civic, healthcare, assistive tech. Watch: don't let "accessible" become a synonym for "undesigned" — it can still be distinctive.
60. **Kinetic Typography** — animated type as the primary visual event (scaling, splitting, tracking changes on scroll). → Music, film, agency reels. Watch: must remain readable at every animation keyframe, and respect reduced-motion.
61. **Pastel Soft UI** — low-saturation pastel fills, soft shadows, rounded sans type. → Wellness, beauty, baby/family products. Watch: ensure pastel-on-pastel still clears contrast minimums.
62. **Vibrant Bold Saturated** — high-chroma primary/secondary colors used at full strength, hard edges. → Youth brands, entertainment, sports. Watch: limit to 2-3 saturated hues plus a neutral, or it vibrates visually.
63. **Art Deco** — geometric symmetry, metallic gold/black, fan and chevron motifs, elegant serif/display type. → Hospitality, events, luxury goods. Watch: easy to tip into pastiche — use motifs sparingly as accents, not wallpaper.
64. **Government / Civic (Plain Language Design System)** — system fonts, high contrast, conservative color, form-first layout. → Government services, civic tech. Watch: clarity and task completion rate matter more than visual distinctiveness here.
65. **Print-inspired Editorial Web** — visible grid columns, folio/footnote conventions, CMYK-register color tricks. → Design studios, publishing, annual reports. Watch: translate print conventions to responsive behavior deliberately, don't just shrink a print layout.

## How to use this list

1. Shortlist 2-3 styles that fit the brief's subject and audience (see industry-rules.md for category defaults).
2. Don't apply a style "pure" — cross one structural style (section 5, "Grid & Layout Systems") with one textural/tonal style (sections 2-4) to get something that isn't a stock template.
3. Re-check the chosen combination against the anti-default list in `SKILL.md` §3 before building.
