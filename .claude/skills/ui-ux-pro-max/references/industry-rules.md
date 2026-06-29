# Industry-Specific Design Rules

Sector conventions exist for a reason (trust signals, regulatory context, audience expectations) — but "convention" is a starting point to deliberately work with or against, not a cage. Each entry: **defaults that work → trust/compliance notes → common pitfalls → CTA conventions**. Cross-references point to `ui-styles.md`, `color-palettes.md`, and `font-pairings.md`.

## SaaS / B2B Tech

- **Defaults**: Bento Grid or Dashboard layout (ui-styles #33, #38); Cool Tech/Corporate Blue or Dark Mode palettes (color-palettes groups 3, 6); Modern Tech font pairings (font-pairings group A).
- **Trust**: customer logos, quantified outcomes ("40% faster"), security/compliance badges (SOC 2, GDPR) above the fold for enterprise buyers.
- **Pitfalls**: the purple-gradient-hero default (ui-styles #41) is now the single most recognizable "AI-made SaaS site" tell — only use deliberately. Feature grids with generic 3-icon sets read as templated.
- **CTA**: primary action should name the next concrete step ("Start free trial," "Book a demo"), not "Get Started" with no object.

## Fintech / Banking

- **Defaults**: Trust Blue, Banking Trust, or Wealth Navy & Gold palettes (group 11); conservative grotesk or serif/sans pairing (font-pairings #1, #49); Enterprise Corporate Blue or Minimalism style (ui-styles #44, #3).
- **Trust**: licensing/regulatory disclosures, encryption/security iconography, real (not stock) leadership/team photography for credibility.
- **Pitfalls**: over-designing erodes trust here more than under-designing; avoid playful illustration styles (Corporate Memphis, ui-styles #53) for anything handling money. Never bury fee/rate disclosures in low-contrast type — many jurisdictions require legibility.
- **CTA**: "Open an account," "See your rate" — specific and low-friction; avoid hype language ("Get rich," "10x your money").

## Healthcare / Medical

- **Defaults**: Health Calm Blue, Clinical Mint, or Medtech Clinical palettes (group 11); High-Contrast Accessibility-first style (ui-styles #59); Warm Humanist or clean grotesk pairing.
- **Trust**: clinical credentials, HIPAA/privacy statements, real provider photography over illustration where possible.
- **Compliance**: accessibility is often a legal requirement, not a nice-to-have (Section 508/ADA in the US) — meet WCAG AA minimum as a floor, not a target. Avoid color as the sole carrier of meaning (e.g. red/green status).
- **Pitfalls**: overly clinical/cold execution increases anxiety for patient-facing products — balance trust signals with warmth (rounded type, human photography).
- **CTA**: "Book an appointment," "Talk to a provider" — reduce perceived friction and wait-time anxiety in the copy itself.

## E-commerce / Retail

- **Defaults**: E-commerce Product-first style (ui-styles #48); palette driven by product category (Vibrant for youth/fashion, Luxury for premium, Pastel for beauty); font pairing matched to brand tier.
- **Trust**: reviews/ratings visible near price, clear return policy, secure-checkout iconography at point of payment.
- **Pitfalls**: inconsistent product photography (lighting, crop ratio, background) undermines perceived quality faster than any layout choice. Avoid cluttered cross-sell modules that distract from primary purchase intent.
- **CTA**: "Add to cart" stays "Add to cart" through the whole flow — never relabel the same action differently on different screens.

## Education / EdTech

- **Defaults**: Playful Rounded or Hand-drawn style for K-12 (ui-styles #52, #32); more restrained Bento/Editorial for higher-ed and adult learning; Playful or Warm Humanist font pairings depending on age group.
- **Trust**: outcomes data (completion rates, accreditation), instructor credentials, accessibility statement (many districts mandate WCAG/Section 508 compliance for procurement).
- **Pitfalls**: same illustration style across every age group reads as condescending for adult learners; verify reading level of copy matches the actual audience, not the marketing team's voice.
- **CTA**: "Start learning," "Try a free lesson" — emphasize low commitment for first-time visitors.

## Legal Services

- **Defaults**: Legal Navy Serif or Law Firm Burgundy palette (group 11); serif-led, Editorial or Minimalism style; conservative font pairing (font-pairings group B or D).
- **Trust**: bar credentials, case outcomes (where ethically permitted), clear practice-area navigation.
- **Pitfalls**: many jurisdictions restrict result/outcome claims in attorney advertising — verify copy against local bar rules before publishing testimonials or "won X" claims.
- **CTA**: "Schedule a consultation" — never "Buy now"-style urgency language, which reads as inappropriate for the category.

## Real Estate

- **Defaults**: Full-bleed Photography style (ui-styles #36); Real Estate Trust palette (group 11) or Warm Hospitality (group depending on tier); legible serif/sans pairing.
- **Trust**: licensing info, verified listing data freshness ("Updated 2 hours ago"), agent credentials and direct contact.
- **Pitfalls**: photography quality variance across listings is the most common trust-breaker; map/search UX matters more than decorative flourishes.
- **CTA**: "Schedule a tour," "Contact agent" — always paired with a visible phone/contact channel, not buried in a form.

## Hospitality / Restaurant / Travel

- **Defaults**: Warm Hospitality or Travel & Hospitality palette (groups 9, 12); Full-bleed Photography or Art Deco style for upscale (ui-styles #36, #63).
- **Trust**: real interior/food/room photography (never generic stock), reviews, clear location/hours/booking info above the fold.
- **Pitfalls**: rustic-chalkboard and "hand-lettered script everywhere" clichés are heavily overused in this category — push for a more specific visual identity tied to the actual place.
- **CTA**: "Reserve a table," "Check availability" — date/time pickers should be the most frictionless element on the page.

## Nonprofit / NGO

- **Defaults**: Storytelling/Scrollytelling style (ui-styles #30) for impact reporting; Nature/Organic or Wildflower-style palettes for environmental causes; Collage style for grassroots/community orgs (ui-styles #21).
- **Trust**: transparent use-of-funds data, third-party ratings (Charity Navigator etc.), real beneficiary stories told with consent and dignity (avoid "poverty porn" imagery tropes).
- **Pitfalls**: donation flow friction directly costs conversions — minimize fields and steps more aggressively here than almost any other category.
- **CTA**: "Donate now," "Give monthly" — recurring-gift framing should be offered but never defaulted-into without clear consent.

## Creative Agency / Portfolio

- **Defaults**: widest latitude of any category — Brutalism, Maximalism, Asymmetric Grid, or Kinetic Typography (ui-styles #18, #19, #34, #60) are all legitimate; this is the category where taking a real risk is expected, not optional.
- **Trust**: case studies with real outcomes/process, not just polished final shots; client logos where permitted.
- **Pitfalls**: a portfolio that looks like a templated SaaS site undermines the agency's core credibility claim — genericness is the single worst failure mode here.
- **CTA**: "View work," "Start a project" — low-pressure, since the audience is evaluating taste, not ready to transact yet.

## Gaming

- **Defaults**: Cyberpunk/Neon, Retro Gaming/Pixel Art, or Gaming Neon Dark palette (ui-styles #24, #54; color-palettes group 12); Brutalist/Mono or Creative/Display-heavy font pairing.
- **Trust**: age ratings (ESRB/PEGI) clearly displayed, platform availability, community/social proof (player counts, Discord links).
- **Pitfalls**: motion-heavy pages need real performance budgets — a gaming audience notices jank immediately and it undercuts the product's own technical credibility.
- **CTA**: "Play now," "Wishlist," "Join the Discord" — community-oriented CTAs perform alongside or above direct purchase CTAs.

## Kids / Family

- **Defaults**: Playful Rounded style (ui-styles #52); Kids Playground or Toy Box Primary palette (group 12); Playful font pairing (group C).
- **Compliance**: COPPA (US) and equivalent regs restrict data collection from children — design forms and onboarding to collect the legal minimum, and route any account creation through a parent/guardian flow.
- **Pitfalls**: dense text, low-contrast color choices, and tiny tap targets fail this audience (and often the accompanying parent) — keep targets large and language simple regardless of how playful the visual skin is.
- **CTA**: action-first, icon-supported language ("Play," "Watch," "Start") — assume pre-literate or early-literate users alongside parents.

## Luxury / Fashion

- **Defaults**: Luxury Minimal style (ui-styles #49); Luxury/Elegant palette (group 7); Luxury font pairing (group D).
- **Trust**: editorial-quality photography is non-negotiable; provenance/craftsmanship storytelling substitutes for the discount/urgency tactics used elsewhere.
- **Pitfalls**: any cluttered layout, stock discount badge, or countdown timer instantly breaks the luxury read — restraint is the trust signal in this category.
- **CTA**: quiet and confident ("Discover the collection") rather than urgent ("Shop now, limited time!").

## Government / Civic Tech

- **Defaults**: Government/Civic style (ui-styles #64); Civic/Gov Plain palette (group 11); plain-language, high-contrast type.
- **Compliance**: accessibility compliance is typically a hard legal requirement (Section 508, EN 301 549, WCAG 2.1 AA or higher) — treat as a blocking requirement, not a polish pass. Plain-language writing standards often apply to copy as well as visuals.
- **Pitfalls**: task-completion rate matters far more than visual distinctiveness — don't let a design system override clarity or proven form patterns.
- **CTA**: literal and unambiguous ("Apply for benefits," "Renew your license") — never clever or branded language that obscures the actual action.

## Web3 / Crypto

- **Defaults**: Web3/Crypto Futuristic style (ui-styles #43); Neon/Cyberpunk palette (group 10); Brutalist/Mono or Geometric/Retro font pairing.
- **Trust**: audit reports, team transparency (or clearly stated pseudonymity), tokenomics disclosed in full rather than buried in a PDF.
- **Compliance**: regulatory language varies sharply by jurisdiction — avoid "investment," "guaranteed returns," or similar terms that may trigger securities regulation without legal review.
- **Pitfalls**: the dark-background-plus-gradient-orb look is extremely saturated in this category specifically — push harder than usual on the anti-default guidance in `SKILL.md` §3.
- **CTA**: "Connect wallet," "Launch app" — be explicit about what permissions a wallet connection grants; never obscure this for the sake of a cleaner flow.

## Food & Beverage / CPG

- **Defaults**: Bakery Warm Cream, Coffeehouse Roast, or Organic Grocer palette (group 12); Warm Hospitality or Biophilic style depending on positioning (ui-styles #50, #56).
- **Trust**: ingredient/sourcing transparency, certifications (organic, fair-trade) shown clearly, not as tiny disclaimers.
- **Pitfalls**: generic "rustic farm" visual tropes are heavily overused — ground the design in the specific product and brand voice instead.
- **CTA**: "Find in stores," "Order online," "Subscribe and save" depending on channel — match the CTA to the actual purchase path, not a generic "Shop."

## Beauty / Wellness

- **Defaults**: Beauty Blush Gold or Skincare Clean palette (group 12); Pastel Soft UI or Holographic style depending on positioning (ui-styles #61, #16).
- **Trust**: dermatologist/clinical testing claims must be substantiated; before/after imagery should disclose conditions (lighting, filters) per most ad-platform and consumer-protection norms.
- **Pitfalls**: unrealistic retouching undermines trust faster in this category than almost any other, given heightened consumer skepticism.
- **CTA**: "Find your routine," "Take the quiz" — personalization-driven CTAs convert well in this category specifically.

## Manufacturing / Industrial B2B

- **Defaults**: Industrial/Raw Concrete or Dashboard/Data-dense style (ui-styles #26, #38); Steel & Cyan or Accounting Slate palette; conservative grotesk pairing.
- **Trust**: technical spec sheets, certifications (ISO etc.), case studies with quantified operational results.
- **Pitfalls**: this audience actively distrusts over-designed marketing gloss — prioritize information density and findability (spec search, filterable catalogs) over hero-section spectacle.
- **CTA**: "Request a quote," "Download spec sheet" — B2B industrial buyers expect a sales-assisted path, not a self-serve checkout.

## Applying this file

1. Start from the matched industry's defaults, but treat them as a floor — combine with a specific UI style/palette/font choice from the other reference files that reflects this particular brief's subject, not just its category.
2. Compliance notes (healthcare, kids, government, fintech, crypto) are floors, not creative constraints — meet them fully, then differentiate everywhere else.
3. When a brief spans two industries (e.g. healthcare fintech), satisfy the stricter compliance bar from both and blend the visual language deliberately.
