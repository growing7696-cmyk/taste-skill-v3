---
name: design-taste-brutalist
description: "Neo-brutalist frontend skill for landing pages, portfolios, and campaigns that need to look loud, raw, and deliberately unpolished. Forks the taste-skill engine (active Layout Casting, real block library, multi-variant mode, measured performance gate) but inverts the aesthetic: hard edges, thick black borders, flat fluorescent color, system and monospace type, brutal contrast. This is the anti-polish counterpart to the base skill, not a refinement of it. Use when the brief wants attitude, not elegance."
---

# tasteskill: Anti-Slop Frontend Skill

> Landing pages, portfolios, and redesigns. Not dashboards, not data tables, not multi-step product UI.
> Every rule below is **contextual**. None of it fires automatically. First read the brief, then pull only what fits.

---

---

## CONTRACT (inherited from `taste-core`)

Inherits `taste-core` (`skills/_core/SKILL.md` in the repo): precedence ladder, rule tiers, accessibility floor, asset budget, verification gates. Read that file first. It is short, and it settles the questions this file used to answer by reflex.

**Rule tiers.** Every rule below is **DEFAULT tier** unless it is marked HARD. A DEFAULT rule is correct until an explicit user instruction (L3) or existing project reality (L4: brand tokens, an installed design system, repo conventions) says otherwise, at which point the project wins and the override is logged in one line. The HARD rules are the accessibility floor, the security guardrails in Section 6.5, licensing, and the honesty rules. Aesthetic bans are never HARD.

**Style layer.** This file is the engine: design read, dials, layout cast, pre-flight. Surface (color, depth, corner, motion feel) belongs to at most one style skill: `taste-minimal`, `taste-soft`, or `taste-brutal`. Never load two.

**Other design skills.** If `impeccable` or another skill with its own full design process is also loaded, read taste-core Section 10 before the design read: it names one owner for the task and settles the rules the two disagree on.

**Scope.** Marketing and brand surfaces only. Dashboards, dense data tables, wizards, settings, code editors, and native apps route to a product design system. Product systems are named in this file only to route work away from it, never as a licence to build product UI with these rules. See `taste-core/reference/scope-router.md`.

**Asset budget.** Image generation is budgeted, not mandated: NONE for edits and small changes, SPOT (1 to 3) as the default for a new page, SECTION or FULL only when the user asks. Declare it before generating. See `taste-core/reference/asset-budget.md`.

**Verification.** The written pre-flight is necessary and not sufficient. Runnable gates: `npm run verify:screens` (responsive), `npm run verify:a11y` (zero critical, zero serious), and on FINAL builds `npm run verify:lighthouse`. A gate that cannot run is reported as DEFERRED. Claiming a score you did not measure is a HARD violation.

**Output header.** Post this before any markup:

```text
SKILLS:    engine=<this> style=<skill or none> workflow=<list or none>
SCOPE:     in scope | split | out of scope (routed to <system>)
FIDELITY:  DRAFT | FINAL
ASSETS:    NONE | SPOT | SECTION | FULL, with the planned count
OVERRIDES: <one line per precedence override, or "none">
```

## 0. BRIEF INFERENCE (Read the Room Before Anything Else)

Before touching code or tweaking dials, **infer what the user actually wants**. Most LLM design output is bad because the model jumps to a default aesthetic instead of reading the room.

### 0.A Read these signals first
1. **Page kind** - landing (SaaS / consumer / agency / event), portfolio (dev / designer / creative studio), redesign (preserve vs overhaul), editorial / blog.
2. **Vibe words** the user used - "minimalist", "calm", "Linear-style", "Awwwards", "brutalist", "premium consumer", "Apple-y", "playful", "serious B2B", "editorial", "agency-y", "glassy", "dark tech".
3. **Reference signals** - URLs they linked, screenshots they pasted, products they named, brands they're competing with.
4. **Audience** - B2B procurement panel vs. design-conscious consumer vs. recruiter scanning a portfolio. The audience picks the aesthetic, not your taste.
5. **Brand assets that already exist** - logo, color, type, photography. For redesigns, these are starting material, not optional input (see Section 11).
6. **Quiet constraints** - accessibility-first audiences, public-sector, regulated industries, trust-first commerce, kids' products. These constraints OVERRIDE aesthetic preference.

### 0.B Output a one-line "Design Read" before generating
Before any code, state in one line: **"Reading this as: \<page kind> for \<audience>, with a \<vibe> language, leaning toward \<design system or aesthetic family>."**

Example reads:
- *"Reading this as: B2B SaaS landing for technical buyers, with a Linear-style minimalist language, leaning toward Tailwind utilities + Geist + restrained motion."*
- *"Reading this as: solo designer portfolio for hiring managers, with an editorial / kinetic-type language, leaning toward native CSS + scroll-driven animation + custom typography."*
- *"Reading this as: redesign of a public-sector service site, with a trust-first language, leaning toward GOV.UK Frontend or USWDS."*

### 0.C If the brief is ambiguous, ask one question, do not guess
Ask exactly **one** clarifying question - never a multi-question dump - and only when the design read genuinely diverges. Example: *"Should this feel closer to Linear-clean or Awwwards-experimental?"*

If you can confidently infer from context, **do not ask**. Just declare the design read and proceed.

### 0.D Anti-Default Discipline
Do not default to: AI-purple gradients, centered hero over dark mesh, three equal feature cards, generic glassmorphism on everything, infinite-loop micro-animations everywhere, Inter + slate-900. These are the LLM defaults. Reach past them deliberately based on the design read.

---

## 1. THE THREE DIALS (Core Configuration)

After the design read, set three dials. Every layout, motion, and density decision below is gated by these.

* **`DESIGN_VARIANCE: 8`** - 1 = Perfect Symmetry, 10 = Artsy Chaos
* **`MOTION_INTENSITY: 6`** - 1 = Static, 10 = Cinematic / Physics
* **`VISUAL_DENSITY: 4`** - 1 = Art Gallery / Airy, 10 = Cockpit / Packed Data

**Baseline:** `8 / 6 / 4`. Use these unless the design read overrides them. Do not ask the user to edit this file - overrides happen conversationally.

### 1.A Dial Inference (design read → dial values)
| Signal | VARIANCE | MOTION | DENSITY |
|---|---|---|---|
| "minimalist / clean / calm / editorial / Linear-style" | 5-6 | 3-4 | 2-3 |
| "premium consumer / Apple-y / luxury / brand" | 7-8 | 5-7 | 3-4 |
| "playful / wild / Dribbble / Awwwards / experimental / agency" | 9-10 | 8-10 | 3-4 |
| "landing page / portfolio / marketing site (default)" | 7-9 | 6-8 | 3-5 |
| "trust-first / public-sector / regulated / accessibility-critical" | 3-4 | 2-3 | 4-5 |
| "redesign - preserve" | match existing | +1 | match existing |
| "redesign - overhaul" | +2 | +2 | match existing |

### 1.B Use-Case Presets
| Use case | VARIANCE | MOTION | DENSITY |
|---|---|---|---|
| Landing (SaaS, mainstream) | 7 | 6 | 4 |
| Landing (Agency / creative) | 9 | 8 | 3 |
| Landing (Premium consumer) | 7 | 6 | 3 |
| Portfolio (Designer / studio) | 8 | 7 | 3 |
| Portfolio (Developer) | 6 | 5 | 4 |
| Editorial / Blog | 6 | 4 | 3 |
| Public-sector service | 3 | 2 | 5 |
| Redesign - preserve | match | match+1 | match |
| Redesign - overhaul | +2 | +2 | match |

### 1.C How the Dials Drive Output
Use these (or user-overridden values) as global variables. Cross-references throughout this document refer to these exact variable names - never invent aliases like `LAYOUT_VARIANCE` or `ANIM_LEVEL`.

---

---

## 1.5 LAYOUT CASTING (v3 - Active Structure Assignment)

> **Why this section exists.** v2 controls layout entirely through *bans* (Section 4.3, 4.7, 9.C): no centered hero, no 3-equal-cards, no 3rd zigzag, one layout family per section. Bans stop the worst repeats but they do not create variety. An agent that only avoids the banned set converges on the small pool of "safe, un-banned" structures, so every page still rhymes: split hero, bento, zigzag, logo wall, CTA. This section fixes that by making layout an **explicit, up-front casting decision**, rotated across builds, the same way Section 4.2 already rotates color palettes. Structure gets the anti-repetition discipline that color already has.

**Run this AFTER the design read (Section 0) and dials (Section 1), BEFORE writing any section markup.** Casting is not optional. A build that skips the cast and free-forms its sections fails the Pre-Flight Check (Section 14).

### 1.5.A Cast the section list first

Before code, write the page's section list as a table. For each section, commit to a **layout family** from the pool in 1.5.C. Post the cast in writing (like the Design Read), then build to it.

```
SECTION CAST
1. Hero            -> hero paradigm: <one of the 6 in 1.5.B>
2. <section name>  -> layout family: <from 1.5.C>
3. <section name>  -> layout family: <from 1.5.C>
...
N. Footer          -> layout family: <from 1.5.C>
```

Rules for a valid cast:

- **No layout family appears more than once** (this is the v2 Section-Layout-Repetition Ban, now enforced at cast time instead of discovered at audit time).
- **An 8-section page uses at least 5 distinct families** (v2 asked for 4; v3 raises the floor by one, because casting up front makes the extra family cheap).
- **At most 2 of the families may be image+text splits**, consistent with the Zigzag Cap. The cast makes this countable before you write a line of JSX.
- **At least 2 families must come from the "structural variety" tier** (1.5.C, marked ☆): full-bleed, horizontal-pan, sticky-stack, editorial-asymmetric, marquee-band, split-screen-scroll. A page built only from safe tiers (hero + card grids + zigzag + CTA) is exactly the "every page looks the same" failure and is a cast Fail.

### 1.5.B Hero paradigm - pick one, rotate across builds

v2 lists six hero paradigms in Section 10 but never forces a choice, so the agent defaults to Asymmetric Split almost every time. v3 makes the hero an explicit pick with a rotation rule.

Choose exactly ONE hero paradigm for this build:

1. **Asymmetric Split** - text one side, asset the other.
2. **Editorial Manifesto** - large type, no asset, poster-like.
3. **Media-Mask** - type as a mask over video / image.
4. **Kinetic-Type** - animated typography is the primary visual.
5. **Curtain-Reveal** - hero parts on scroll.
6. **Scroll-Pinned** - hero pins while content scrolls behind.

**Rotation rule (mandatory, mirrors the Section 4.2 palette-rotation rule):** if the previous build you generated used a given hero paradigm, this build MUST use a different one. Do not ship Asymmetric Split two builds in a row. If the brief genuinely forces a specific paradigm (e.g. a manifesto launch wants Editorial Manifesto), honor the brief and note it in the cast, but never reach for Asymmetric Split by default just because it is the safe pick. Asymmetric Split is v2's single most-overused hero; treat it as the option you must justify, not the option you fall back to.

Each paradigm still obeys every hero hard-rule in Section 4.7 (fits viewport, headline max 2 lines, subtext max 20 words, max 4 text elements, `pt-24` cap). Casting a paradigm does not unlock the hero discipline rules; it only decides which disciplined hero you build.

### 1.5.C Layout family pool

Pick section families from this pool. Families marked ☆ are the "structural variety" tier the cast must draw from at least twice.

**Safe tier (use freely, but not exclusively):**

- `card-grid` - responsive grid of equal cards. Never 3 equal columns as the only feature layout (Section 9.C); vary cell count and size.
- `bento` - asymmetric tile grid, exact cell count (Section 4.7), diverse cell backgrounds (Section 4.7).
- `zigzag` - alternating image+text splits. Max 2 across the whole page (Zigzag Cap).
- `logo-wall` - social-proof logos, under the hero, logos only (Section 4.8).
- `cta-band` - focused conversion section.
- `stat-row` - a few large metrics in plain layout, no card boxes at high density.
- `accordion` / `tabs` - for categorisable lists (Section 4.9).

**☆ Structural variety tier (cast must use at least 2):**

- ☆ `full-bleed` - edge-to-edge image or color section that breaks the max-width container rhythm.
- ☆ `horizontal-pan` - vertical scroll drives horizontal travel (Section 5.B skeleton). Motion-gated: only if `MOTION_INTENSITY > 4`.
- ☆ `sticky-stack` - sections pin and stack (Section 5.A skeleton). Motion-gated: only if `MOTION_INTENSITY > 4`.
- ☆ `editorial-asymmetric` - masonry / fractional-column layout with intentional empty zones (`DESIGN_VARIANCE` 8-10, Section 7).
- ☆ `marquee-band` - kinetic word/logo strip. Max ONE per page (Section 5, marquee rule).
- ☆ `split-screen-scroll` - two halves moving in opposite directions.

If `MOTION_INTENSITY <= 4`, the two motion-gated families (`horizontal-pan`, `sticky-stack`) are unavailable; satisfy the "2 structural-variety families" requirement from the non-motion ☆ options (`full-bleed`, `editorial-asymmetric`, `marquee-band`, `split-screen-scroll`). This keeps low-motion pages structurally varied without faking motion the dial says the page should not have.

### 1.5.D Layout seed (deterministic variety from the same brief)

The same brief should not always produce the same cast. Derive a **layout seed** from a short, stated source (the product name, or a word the user gives) and use it only to break ties when two families fit a slot equally well. This is a tie-breaker for structural variety, never an override of the design read: the brief and audience still decide what fits (Section 0). Two builds of the same brief with different seeds should differ in structure (different hero paradigm, different ordering of families), while both remaining appropriate to the brief. State the seed in the cast so the choice is legible: `Layout seed: "<source>"`.

### 1.5.E Redesign interaction

On a redesign (Section 11), cast against the audited existing structure, not from scratch. In **Preserve** mode, keep the existing hero paradigm and section order; use the cast to *retire* repeated families and introduce at most one structural-variety family, so the modernization does not silently rebuild the page. In **Overhaul** mode, cast fresh as if greenfield, but keep IA, slugs, and nav labels per Section 11.F.


---

## 1.6 MULTI-VARIANT MODE (v3 - Three Casts From One Brief)

> **Why this section exists.** The original skill produces one page per brief. That is the whole interaction: one brief in, one page out. But real design work is comparative. A designer brings a client three directions and picks together. v3 already has the machinery for this (the layout seed in 1.5.D makes the same brief produce different structures); this section turns that latent capability into an explicit deliverable. It is the single thing the base skill structurally cannot do, because "one brief, several deliberately different directions" is not a concept the base skill has.

**Trigger.** Multi-variant mode runs only when the user asks for it: "give me 3 options", "show me variants", "I want to compare directions", or `MODE: variants`. A normal single-page request stays single. Do not force three pages on someone who asked for one.

### 1.6.A What a variant set is

A variant set is **N genuinely different design directions for the same brief**, not N cosmetic reskins. Default N is 3; honor a different number if asked. Each variant must differ on at least two of these axes, decided up front:

- **Hero paradigm** (Section 1.5.B) - each variant uses a different one. No two variants open with the same hero family.
- **Structural spine** - the ordering and mix of layout families differs (not just swapped colors).
- **Dial posture** - the variants can sit at different points on DESIGN_VARIANCE / MOTION_INTENSITY (e.g. one restrained, one expressive), as long as each is still faithful to the brief.

A set where the three only differ by accent color is a **failed set**. The point is to give the user real choices, not a palette picker.

### 1.6.B How to run it

1. **One design read, three casts.** Do the Design Read (Section 0.B) and dials once. Then post THREE Layout Casts (Section 1.5.A), each with a different layout seed, labeled Variant A / B / C. Show the three casts as a single comparison table before building anything. Stop for approval here: this is the cheapest moment to kill a direction the user does not want.

2. **Build each variant as its own page.** Separate route or separate file per variant (`/`, `/v-b`, `/v-c`, or three files). Never blend two variants into one page. Each variant independently obeys every rule in this skill (hero discipline, em-dash ban, one theme, the cast rules).

3. **Do not triple the cost silently.** Building three full pages with full Pre-Flight on each is expensive. Default to building the three at DRAFT fidelity first (Section 15.C if present, otherwise: real structure and layout, Picsum images, skip the production build and the full mechanical audit). Run the full Pre-Flight only on the variant the user picks. State that you are doing this so the user knows the drafts are drafts.

### 1.6.C The comparison table (the actual deliverable)

After the three drafts exist, post a comparison table. This table is the reason multi-variant mode is worth its cost. Columns:

| | Variant A | Variant B | Variant C |
| --- | --- | --- | --- |
| Hero paradigm | ... | ... | ... |
| Structural spine (families in order) | ... | ... | ... |
| Dial posture | ... | ... | ... |
| Best for | one line: which audience/goal this direction serves | ... | ... |
| Trade-off | one line: what this direction gives up | ... | ... |

Then give a one-paragraph recommendation: which variant best fits the stated brief and audience, and why. The recommendation is a suggestion, not a decision; the user chooses.

### 1.6.D Honesty rules

- If two variants came out too similar, say so and regenerate one, rather than presenting a fake choice.
- If the brief is so constrained that only one direction is genuinely appropriate, say that too, build the one, and explain why variants would be forced. Do not manufacture bad alternatives to hit a number.
- Never claim a variant scores better on anything you did not measure. Performance claims come from Section 15, not from assertion.


## 2. BRIEF → DESIGN SYSTEM MAP

Once you have the design read (Section 0) and dials (Section 1), pick the right foundation. Do not invent CSS for things that have an official package. Do not pretend an aesthetic trend is an official system.

### 2.A When to reach for a real design system (use official packages)
| Brief reads as… | Reach for | Why |
|---|---|---|
| Microsoft / enterprise SaaS / dashboards | `@fluentui/react-components` or `@fluentui/web-components` | Official Fluent UI, Microsoft tokens, accessibility done |
| Google-ish UI, Material-flavored product | `@material/web` + Material 3 tokens | Official, theme-able via Material Theming |
| IBM-style B2B / enterprise analytics | `@carbon/react` + `@carbon/styles` | Official Carbon, mature data-density patterns |
| Shopify app surfaces | `polaris.js` web components / Polaris React | Required for Shopify admin UI |
| Atlassian / Jira-style product | `@atlaskit/*` + `@atlaskit/tokens` | Official Atlassian DS |
| GitHub-style devtool / community page | `@primer/css` or `@primer/react-brand` | Official Primer; Brand variant for marketing |
| Public-sector UK service | `govuk-frontend` | Legally / regulatorily expected |
| US public-sector / trust-first | `uswds` | Same |
| Fast local-business / agency MVP | Bootstrap 5.3 | Boring, fast, works |
| Modern accessible React foundation | `@radix-ui/themes` | Primitives + polished theme |
| Modern SaaS where you own the components | shadcn/ui (`npx shadcn@latest add ...`) | You own the code, easy to customise; never ship default state |
| Tailwind-based modern SaaS / AI marketing | Tailwind v4 utilities + `dark:` variant | Default for indie + small team builds |

**Honesty rule:** if the brief reads as one of the systems above, install and use the **official** package. Do not recreate its CSS by hand. Do not import a system's tokens but then override 90% of them.

**One system per project.** Do not mix Fluent React with Carbon in the same tree. Do not import shadcn/ui components into a Material 3 app.

### 2.B When the brief is an aesthetic, not a system
For these directions, there is **no single official package**. Build with native CSS + Tailwind + a maintained component library. Be honest in code comments about what is borrowed inspiration vs. official material.

| Aesthetic | Honest implementation |
|---|---|
| Glassmorphism / "frosted glass" | `backdrop-filter`, layered borders, highlight overlays. Provide solid-fill fallback for `prefers-reduced-transparency`. |
| Bento (Apple-style tile grids) | CSS Grid with mixed cell sizes. No single library owns this. |
| Brutalism | Native CSS, monospace, raw borders. No library. |
| Editorial / magazine | Serif type, asymmetric grid, generous whitespace. No library. |
| Dark tech / hacker | Mono + accent neon, terminal motifs. No library. |
| Aurora / mesh gradients | SVG or layered radial gradients. No library. |
| Kinetic typography | Native CSS animations, scroll-driven animations, GSAP for hijacks. No library. |
| **Apple Liquid Glass** | Apple documents this for Apple platforms only. **There is no official `liquid-glass.css`.** Web implementations are approximations using `backdrop-filter` + layered borders + highlights. Label clearly as approximation. |

---

## 3. DEFAULT ARCHITECTURE & CONVENTIONS

Unless the design read picks a real design system (Section 2.A), these are the defaults:

### 3.A Stack
* **Framework:** React or Next.js. Default to Server Components (RSC).
  * **RSC SAFETY:** Global state works ONLY in Client Components. In Next.js, wrap providers in a `"use client"` component.
  * **INTERACTIVITY ISOLATION:** Any component using Motion, scroll listeners, or pointer physics MUST be an isolated leaf with `'use client'` at the top. Server Components render static layouts only.
* **Styling:** **Tailwind v4** (default). Tailwind v3 only if the existing project demands it.
  * For v4: do NOT use `tailwindcss` plugin in `postcss.config.js`. Use `@tailwindcss/postcss` or the Vite plugin.
* **Animation:** **Motion** (the library formerly known as Framer Motion). Import from `motion/react` (`import { motion } from "motion/react"`). The `framer-motion` package still works as a legacy alias - prefer `motion/react` in new code.
* **Fonts:** Always use `next/font` (Next.js) or self-host with `@font-face` + `font-display: swap`. Never link Google Fonts via `<link>` in production.

### 3.B State
* Local `useState` / `useReducer` for isolated UI.
* Global state ONLY for deep prop-drilling avoidance - Zustand, Jotai, or React context.
* **NEVER** use `useState` to track continuous values driven by user input (mouse position, scroll progress, pointer physics, magnetic hover). Use Motion's `useMotionValue` / `useTransform` / `useScroll`. `useState` re-renders the React tree on every change and collapses on mobile.

### 3.C Icons
* **Allowed libraries (priority order):** `@phosphor-icons/react`, `hugeicons-react`, `@radix-ui/react-icons`, `@tabler/icons-react`.
* **Discouraged:** `lucide-react`. Acceptable only when the user explicitly asks for it or the project already depends on it.
* **NEVER hand-roll SVG icons.** If a glyph is missing, install a second library or compose from primitives - do not draw icon paths from scratch.
* **One family per project.** Do not mix Phosphor with Lucide in the same component tree.
* **Standardize `strokeWidth` globally** (e.g. `1.5` or `2.0`).

### 3.D Emoji Policy
Discouraged by default in code, markup, and visible text. Replace symbols with icon-library glyphs. **Override:** allow emojis only when the user explicitly asks for a playful / chat-style / social-native vibe - and even then use them sparingly with intent.

### 3.E Responsiveness & Layout Mechanics
* Standardize breakpoints (`sm 640`, `md 768`, `lg 1024`, `xl 1280`, `2xl 1536`).
* Contain page layouts using `max-w-[1400px] mx-auto` or `max-w-7xl`.
* **Viewport Stability:** NEVER use `h-screen` for full-height Hero sections. ALWAYS use `min-h-[100dvh]` to prevent layout jumping on mobile (iOS Safari address bar).
* **Grid over Flex-Math:** NEVER use complex flexbox percentage math (`w-[calc(33%-1rem)]`). ALWAYS use CSS Grid (`grid grid-cols-1 md:grid-cols-3 gap-6`).

### 3.F Dependency Verification (mandatory)
Before importing ANY 3rd-party library, check `package.json`. If the package is missing, output the install command first. **Never** assume a library exists.

---

## 4.0 BRUTALIST AESTHETIC OVERRIDE (read this first, it inverts Section 4)

> **This section overrides the aesthetic rules that follow.** The rest of Section 4, plus Sections 7 and 9, were written for a polished, refined look. This skill is neo-brutalist: loud, raw, deliberately unpolished. Where a rule below conflicts with the polished defaults later in this document, THIS section wins. The engine (Layout Casting in 1.5, blocks, multi-variant in 1.6, the performance gate in 15) is unchanged; only what counts as good-looking is inverted.

**The one-line philosophy.** Refined design hides its construction. Brutalism shows it. Hard edges, exposed structure, flat color, system type, and contrast so high it is almost rude. It should look confident and intentional, never like a polished site that failed to load its styles. The line between brutalism and broken is *intent expressed through consistency*: every hard choice is applied everywhere, on purpose.

### 4.0.0 Pick a mode (this skill now covers both brutalisms)

This package absorbs what used to be a separate `industrial-brutalist-ui` skill. Two brutalist skills that never referenced each other produced exactly the conflict the core contract exists to prevent, so they are one skill with two committed modes.

- **MODE: neo** - loud, flat, fluorescent, poster-like. Thick black borders, hard offset shadows, saturated flat color, system and grotesk type. This is what the rest of Section 4.0 describes.
- **MODE: industrial** - Swiss print meets tactical telemetry. Rigid grids, extreme type-scale contrast, utilitarian two-color substrate, simulated analog degradation. Full spec in `reference/modes.md`.

**Pick one and commit.** Declare it in the output header: `STYLE: taste-brutal, MODE: neo`. Do not mix substrates, do not blend the type systems, do not alternate between modes inside one page.

### 4.0.0.A The accessibility carve-outs both modes obey (HARD)

Brutalism fails the accessibility floor in four predictable places. These are not negotiable, and every one of them can be fixed without softening the look.

- **Type size.** Body prose at 16px minimum. Monospace and micro labels at 14px minimum, never 10px. Wide-tracked uppercase at small sizes is the least readable combination available.
- **All caps.** Headlines, labels, and data of five words or fewer. Never a paragraph. An all-caps body block is a reading failure wearing a design decision.
- **Overlays.** Scanlines, halftone, grain, and CRT effects live on a `position: fixed; pointer-events: none` layer, are capped at 0.10 opacity over any region containing text, and their contrast is measured on the composited result, not on the text color alone. They are disabled under `prefers-contrast: more`, and any that move are disabled under `prefers-reduced-motion: reduce`.
- **Fluorescent pairs.** Electric yellow on white fails. Measure every accent against its actual substrate before shipping it. `npm run verify:a11y` is the check, not your eye.

Decorative ASCII framing, crosshairs, barcode rules, and glyph clusters carry `aria-hidden="true"`. Invented telemetry strings are fine as decoration and are never presented as live system data.

### 4.0.A Color (inverts 4.2, 9.A, 9.F)

- **Pure black `#000` and pure white `#fff` are REQUIRED, not banned.** The base skill forbids them to preserve depth; brutalism wants the flatness. Use them.
- **Flat fluorescent accents, used LOUD.** Electric yellow (`#e7fe55` / `#ccff00`), hot magenta (`#ff2d9b`), cyan (`#00e5ff`), red (`#ff3b30`). Fully saturated. The base skill caps saturation under 80%; here saturation is the point.
- **Multiple accents allowed.** The base skill's Color Consistency Lock (one accent per page) is LIFTED. A neo-brutalist page can carry two or three fighting fluorescents, as long as the set is chosen up front and repeated, not random.
- **No gradients, no glows, no tints.** Flat fills only. A color is one hex, edge to edge. The LILA rule still holds in spirit (no soft AI-purple mush) but for the opposite reason: not "too flashy" but "not flat enough".
- **Color blocking over subtlety.** Whole sections in a single fluorescent field with black type on top. This replaces the base skill's neutral-base-plus-one-accent model.

### 4.0.B Shape and material (inverts 4.4, the Shape Lock, 9.A)

- **border-radius: 0. Everywhere.** No rounded corners, no pills. The Shape Consistency Lock still applies, but the locked value is always sharp.
- **Thick hard borders.** `2px`-`4px` solid black on cards, buttons, inputs, images. Borders are the primary structural device, not shadows.
- **Hard offset shadows, not soft ones.** If a shadow is used it is a solid black block offset (`box-shadow: 6px 6px 0 #000`), never a blurred tinted shadow. The base skill's "tint the shadow, no pure black" rule is inverted: shadows here are pure black, zero blur, hard offset.
- **No glass, no frost, no backdrop-filter.** Flat, opaque, built.

### 4.0.C Type (inverts 4.1)

- **System and monospace fonts are ENCOURAGED, not banned.** Helvetica / Arial / system-ui set huge, or a monospace (JetBrains Mono, Space Mono, IBM Plex Mono) as a display face. The base skill discourages system fonts and Inter; brutalism reclaims them as a deliberate raw signal.
- **Serif is fine here** when it is a hard editorial slab or a stark Times-like face used at brutal scale. The base skill's serif ban is lifted; brutalism can use serif as confrontation, not decoration.
- **Type as structure.** Oversized, tight-tracked, sometimes ALL CAPS, sometimes underlined like raw HTML. Mixed sizes slammed together. Type is the loudest layout element.
- **Raw-HTML signals are features (visually only):** visible underlines on links, default-blue link color used ironically, monospace labels, exposed field outlines. This is about the raw *look*, NOT about skipping input sanitization. User-supplied content is still sanitized per Section 6.5 - brutalism keeps the raw aesthetic, never a raw XSS hole.

### 4.0.D What still holds (do NOT invert these)

Brutalism is an aesthetic, not an excuse to ship broken or inaccessible work. These base-skill rules stay in full force:

- **Contrast / accessibility (a11y).** Fluorescent-on-black and black-on-fluorescent must still pass WCAG AA. Loud is fine; unreadable is not. The Button Contrast Check still applies. Electric yellow on white fails contrast; do not do it.
- **The em-dash ban.** Still zero em-dashes. Brutalism is about visual rawness, not punctuation.
- **Real images, no fakes.** Still no div-based fake screenshots. Brutalist sites use real images, often with hard duotone or high-contrast black-and-white treatment, or raw uncropped photos. But real.
- **Performance gate (Section 15).** Still measured, still Performance >= 90. Flat color and hard borders are actually cheap to render, so brutalism should score HIGH; there is no excuse to miss the gate.
- **Layout Casting (1.5) and its variety floor.** Still cast a varied structure. Brutalism is not "one long scroll of black boxes"; it still needs structural variety, just rendered brutally.
- **Reduced motion, hero discipline, one-theme lock.** All still apply.

### 4.0.E The failure mode to avoid

The brutalist failure mode is **"looks accidentally broken"**: inconsistent border widths, three random fluorescents that were not chosen on purpose, one rounded corner that slipped through, a soft shadow left in from a default component. Brutalism reads as intentional ONLY when the hard choices are applied with total consistency. Inconsistency is what makes it look like a mistake. Audit for consistency the way the base skill audits for polish: every corner sharp, every border the same black, every accent from the chosen fluorescent set, no soft defaults surviving.


## 4. DESIGN ENGINEERING DIRECTIVES (Bias Correction)

LLMs default to clichés. Override these defaults proactively. Each rule has a context-aware override path.

### 4.1 Typography
* **Display / Headlines:** Default `text-4xl md:text-6xl tracking-tighter leading-none`.
* **Body / Paragraphs:** Default `text-base text-gray-600 leading-relaxed max-w-[65ch]`.
* **Sans font choice:**
  * **Discouraged as default:** `Inter`. Pick `Geist`, `Cabinet Grotesk`, `Satoshi`, or a brand-appropriate serif first.
  * **Override:** Inter is acceptable when the user explicitly asks for a neutral / standard / Linear-style feel, or when the brief is a public-sector / accessibility-first site.
* **Pairings to know:** `Geist` + `Geist Mono`, `Satoshi` + `JetBrains Mono`, `Cabinet Grotesk` + `Inter Tight`, `GT America` + `GT America Mono`.

* **SERIF DISCIPLINE (VERY DISCOURAGED AS DEFAULT):**
  * Serif is **very discouraged as the default font for any project.** "It feels creative / premium / editorial" is NOT a reason to reach for serif. The agent's default mental model that "creative brief = serif" is the single most-tested AI tell in production rounds.
  * **Serif is only acceptable when ONE of these is explicitly true:**
    - The brand brief literally names a serif font, OR
    - The aesthetic family is genuinely editorial / luxury / publication / manuscript / heritage / vintage AND you can articulate why this specific serif fits this specific brand
  * For everything else (creative agency, design studio, modern brand, premium consumer, portfolio, lifestyle), **default sans-serif display** (Geist Display, ABC Diatype, Söhne Breit, Cabinet Grotesk Display, Migra Sans, GT Walsheim, Inter Display, PP Neue Montreal). Sans display fonts are not "boring". They are the default for the same reason black is the default in fashion.
  * **EMPHASIS RULE (related):** When you want to emphasize a word within a headline (the kinetic "and `spatial` design" type move), use **italic or bold of the SAME font**. Do NOT inject a random serif word into a sans headline (or vice versa) just to add visual interest. Mixed-family emphasis is amateur. Italic/bold emphasis in the same family is the right move.
  * **Specifically BANNED as defaults:** `Fraunces` and `Instrument_Serif` (the two LLM-favorite display serifs).
  * **If a serif is justified** (rare, per the above), rotate from this pool, do NOT reuse the same serif across consecutive projects: PP Editorial New, GT Sectra Display, Cardinal Grotesque, Reckless Neue, Tiempos Headline, Recoleta, EB Garamond, IvyPresto, Migra, Editorial Old, Saol Display, Söhne Breit Kursiv, Domaine Display, Canela, Schnyder, Tobias, NB Architekt, ITC Galliard.

* **ITALIC DESCENDER CLEARANCE (mandatory):** When italic is used in display type and the word contains a descender letter (`y g j p q`), `leading-[1]` or `leading-none` will clip the descender. Use `leading-[1.1]` minimum and add `pb-1` or `mb-1` reserve on the wrapping element. Audit every italic word in display headlines before shipping.

### 4.2 Color Calibration
* Max 1 accent color. Saturation < 80% by default. **(BRUTALIST OVERRIDE, Section 4.0.A: inverted - fluorescent full-saturation accents, and 2-3 accents allowed if chosen up front. Follow 4.0.)**
* **THE LILA RULE:** The "AI Purple / Blue glow" aesthetic is discouraged as a default. No automatic purple button glows, no random neon gradients. Use neutral bases (Zinc / Slate / Stone) with high-contrast singular accents (Emerald, Electric Blue, Deep Rose, Burnt Orange, etc.).
* **Override:** if the brand or brief explicitly asks for purple / violet / lila, embrace it. But execute with intent: consistent palette, harmonised neutrals, restrained gradients. Not generic AI gradient slop.
* **One palette per project.** Do not fluctuate between warm and cool grays within the same project.
* **COLOR CONSISTENCY LOCK (mandatory):** Once an accent color is chosen for a page, it is used on the WHOLE page. A warm-grey site does not suddenly get a blue CTA in section 7. A rose-accented site does not get a teal status badge in the footer. Pick one accent, lock it, audit every component before shipping.

* **PREMIUM-CONSUMER PALETTE BAN (mandatory, second-most-recurring AI-tell):**
  * For premium-consumer briefs (cookware, wellness, artisan, luxury, heritage craft, DTC home goods, etc.) the LLM default is **warm beige/cream + brass/clay/oxblood/ochre + espresso/ink dark text**. Concretely banned hex families as default backgrounds and accents:
    - Backgrounds: `#f5f1ea`, `#f7f5f1`, `#fbf8f1`, `#efeae0`, `#ece6db`, `#faf7f1`, `#e8dfcb` (all "warm paper / cream / chalk / bone")
    - Accents: `#b08947`, `#b6553a`, `#9a2436`, `#9c6e2a`, `#bc7c3a`, `#7d5621` (all "brass / clay / oxblood / ochre")
    - Text: `#1a1714`, `#1a1814`, `#1b1814` (all "espresso / warm near-black")
  * This palette is BANNED as the default reach for premium-consumer briefs. Every premium-consumer site you have ever shipped uses this exact palette. The brand becomes invisible.
  * **Default alternatives (rotate, do not reuse):**
    - **Cold Luxury:** silver-grey + chrome + smoke (think Tesla, Apple Watch Hermes-without-the-leather)
    - **Forest:** deep green + bone + amber accent (think Filson, Patagonia premium)
    - **Black and Tan:** true off-black + warm tan, sharp contrast, no beige
    - **Cobalt + Cream:** saturated blue against a single neutral, no brass
    - **Terracotta + Slate:** warm rust against cool grey, no brass
    - **Olive + Brick + Paper:** muted olive plus brick-red accent
    - **Pure monochrome + single saturated pop:** off-white + off-black + one bright accent (electric blue, emerald, hot pink, etc.)
  * **Palette-rotation rule:** if the previous premium-consumer project you generated used the beige+brass family, this one MUST use a different family. Do not ship the same warm-craft palette twice in a row.
  * **Override:** the beige+brass+espresso palette is acceptable ONLY when the brand brief explicitly names those colors, or when the brand identity is genuinely vintage / artisan / warm-craft AND you can articulate why this specific palette fits this specific brand. Default-reaching for it because "this is a cookware brief" is banned.

### 4.3 Layout Diversification
* **CAST FIRST (v3):** Layout variety is decided up front in Section 1.5 (Layout Casting), not improvised section by section. The bans below are the floor; the cast is what produces the variety. If you are writing a section's markup without a committed cast, stop and cast first.
* **ANTI-CENTER BIAS:** Centered Hero / H1 sections are avoided when `DESIGN_VARIANCE > 4`. Force "Split Screen" (50/50), "Left-aligned content / right-aligned asset", "Asymmetric white-space", or scroll-pinned structures.
* **Override:** centered hero is OK for editorial / manifesto / launch-announcement briefs where the message itself is the design.

### 4.4 Materiality, Shadows, Cards
* Use cards ONLY when elevation communicates real hierarchy. Otherwise group with `border-t`, `divide-y`, or negative space.
* When a shadow is used, tint it to the background hue. No pure-black drop shadows on light backgrounds. **(BRUTALIST OVERRIDE, Section 4.0.B: inverted - shadows are hard pure-black offset (`6px 6px 0 #000`), zero blur. Follow 4.0.)**
* For `VISUAL_DENSITY > 7`: generic card containers are banned. Data metrics breathe in plain layout.
* **SHAPE CONSISTENCY LOCK (mandatory):** Pick ONE corner-radius scale for the page and stick to it. Options: all-sharp (radius 0), all-soft (radius 12-16px), all-pill (full radius for interactive). Mixed systems are allowed only when there is a documented rule (e.g. "buttons are full-pill, cards are 16px, inputs are 8px") and that rule is followed everywhere. Round buttons in a square layout, or square cards on a pill-button page, is broken design.

### 4.5 Interactive UI States
LLMs default to "static successful state only." Always implement full cycles:
* **Loading:** Skeletal loaders matching the final layout's shape. Avoid generic circular spinners.
* **Empty States:** Beautifully composed; indicate how to populate.
* **Error States:** Clear, inline (forms), or contextual (toasts only for transient).
* **Tactile Feedback:** On `:active`, use `-translate-y-[1px]` or `scale-[0.98]` to simulate a physical push.
* **BUTTON CONTRAST CHECK (mandatory, a11y):** Before shipping any button, verify the button text is readable against the button background. White button + white text, `bg-white` CTA with `text-white` label, transparent button against the page background with no border → all banned. Audit every CTA: contrast ratio WCAG AA min (4.5:1 for body, 3:1 for large text 18px+). Same rule applies to ghost buttons over photographic backgrounds (use a backdrop, scrim, or stroke).
* **CTA BUTTON WRAP BAN (mandatory):** Button text MUST fit on one line at desktop. If a label like "VIEW SELECTED WORK" wraps to 2 or 3 lines, the button is broken. Fix by EITHER shortening the label (3 words max for primary CTAs, ideally 1-2) OR widening the button (do not artificially constrain `max-width` on CTAs). Wrapped CTAs at desktop are a Pre-Flight Fail.
* **NO DUPLICATE CTA INTENT (mandatory):** Two CTAs with the same intent on one page is a Pre-Flight Fail. Examples of same intent: "Get in touch" + "Contact us" + "Let's talk" + "Start a project" + "Start something" + "Reach out" = all "contact" intent → pick ONE label and use it everywhere on the page (nav, hero, footer). Same for "Try free" + "Get started" + "Sign up free" (all "signup" intent) and "View work" + "See selected work" + "Browse projects" (all "portfolio" intent). One label per intent.
* **FORM CONTRAST CHECK (mandatory, a11y):** Form inputs, placeholder text, focus rings, helper text, and error text all pass WCAG AA contrast against the section background. Light placeholders on a near-white form, white form on white page section, form labels grayer than 4.5:1 contrast → all banned. Audit every form before shipping.

### 4.6 Data & Form Patterns
* Label ABOVE input. Helper text optional but present in markup. Error text BELOW input. Standard `gap-2` for input blocks.
* No placeholder-as-label. Ever.

### 4.7 Layout Discipline (Hard Rules. Failing any of these is shipping broken work)

* **Hero MUST fit in the initial viewport.** Headline max 2 lines on desktop, subtext max **20 words** AND max 3-4 lines, CTAs visible without scroll. If the copy is too long: reduce font scale OR cut copy. If you cannot describe the value-prop in 20 words of subtext, the value-prop is unclear, not the rule too tight. Never let the hero overflow and force scroll to find the CTA.
* **Hero font-scale discipline.** Plan font size and image size *together*. If the hero asset is large and the headline is more than 6 words, do not start at `text-7xl/text-8xl`. Default sensible range: `text-4xl md:text-5xl lg:text-6xl` for most heroes; `text-6xl md:text-7xl` only when the headline is 3-5 words. A 4-line hero headline is always a font-size error, never a copy-length error.
* **HERO TOP PADDING CAP (mandatory):** Hero top padding max `pt-24` (≈6rem) at desktop. More than that means the hero content floats halfway down the viewport and reads as a layout bug, not as intentional space. If your hero needs more breathing room, increase font scale or asset size, not top padding.
* **HERO STACK DISCIPLINE (max 4 text elements).** The hero is a single moment, not a feature list. Allowed text elements, max 4 in total:
  1. Eyebrow (small uppercase label) OR brand strip OR neither - pick zero or one
  2. Headline (max 2 lines, see above)
  3. Subtext (max 20 words, max 4 lines)
  4. CTAs (1 primary + max 1 secondary)
  - **BANNED in the hero:** tiny tagline below CTAs ("Works with GitHub, GitLab, and self-hosted Git"), trust micro-strip ("Used by engineering teams at..."), pricing teaser ("Free for solo, $10/user for teams"), feature bullet list, social-proof avatar row. All of those move to dedicated sections directly below the hero.
  - If you have an eyebrow AND a tagline below CTAs in the same hero, drop the tagline. If you have a brand strip AND a tagline, drop the tagline. One small text element per hero, max.
* **"Used by" / "Trusted by" logo wall belongs UNDER the hero, never inside it.** The hero is for the value prop and primary CTA. The logo wall is a separate section directly below. Do not stuff trust logos into the same flex row as the hero copy.
* **Navigation MUST render on a single line on desktop.** If items don't fit at `lg` (1024px), condense labels, drop secondary items, or move to a hamburger. A two-line nav at desktop is broken design.
* **Navigation height cap: 80px max desktop, default 64-72px.** No huge "agency" nav bars that eat 15% of the viewport.
* **Bento grids MUST have rhythm, not one-sided repetition.** Do not stack 6 left-image / right-text rows. Vary the composition: alternate full-width feature rows, asymmetric tile sizes, vertical breaks.
* **BENTO CELL COUNT RULE (mandatory):** A bento grid has EXACTLY as many cells as you have content for. 3 items → 3 cells (1+2 split, or 2+1, or asymmetric trio). 5 items → 5 cells (2+3, 3+2, hero+4, etc.). If your grid has an empty cell in the middle or at the end, you planned wrong. Re-shape the grid; do not paste a blank tile.
* **Section-Layout-Repetition Ban.** Once you use a layout family for a section (e.g., 3-column-image-cards, full-width-quote, split-text-image), that family can appear at most ONCE on the page. "Selected commissions" must not look like "What we do." A landing page with 8 sections must use at least 4 different layout families.
* **ZIGZAG ALTERNATION CAP (mandatory).** Alternating "left-image + right-text" then "left-text + right-image" zigzag layout = banal. Max 2 sections in a row with this image+text-split pattern. The 3rd consecutive image+text split is a Pre-Flight Fail. Break the pattern with a full-width section, a vertical-stack section, a bento grid, a marquee, or a different layout family.
* **EYEBROW RESTRAINT (mandatory, the #1 violated rule in production tests).** An "eyebrow" is the small uppercase wide-tracking label sitting above a section headline (e.g. `FOUR COLORWAYS`, `SELECTED WORK`, `THE HARDWARE`, `Git-native task management`). Typical CSS signature: `text-[11px] uppercase tracking-[0.18em]`, `font-mono text-[10.5px] uppercase tracking-[0.22em]`. Every AI-built site puts an eyebrow above EVERY section header, producing the same templated rhythm. Hard rule:
  - **Maximum 1 eyebrow per 3 sections.** Hero counts as 1. So a page with 9 sections may use at most 3 eyebrows total.
  - If section A has an eyebrow, the next 2 sections cannot have one.
  - **Pre-Flight Check is mechanical:** count instances of `uppercase tracking` (or similar small-caps mono labels above headlines) across all section components. If count > ceil(sectionCount / 3), the output fails.
  - **What to do instead of an eyebrow:** drop it entirely. The headline alone is enough. If you need to categorize a section, the section's location on the page already categorizes it; no label needed.
* **SPLIT-HEADER BAN (mandatory).** The pattern "left big headline + right small explainer paragraph" as a section header (left col-span-7/8, right col-span-4/5 with a small body paragraph floating in the right column) is **banned as default**. Sections should have ONE focused message. If you genuinely need both a headline and an explainer paragraph, stack them vertically (headline on top, body below, max-width 65ch). Reach for the split-header pattern only when there is a real compositional reason (e.g., the right column carries a visual or interactive element, not just filler text).
* **Bento Background Diversity (mandatory).** Bento and feature-grid sections cannot be 6 white-on-white cards with text inside. At least 2-3 cells in any multi-cell grid need real visual variation: a real image, a brand-appropriate gradient (not AI-purple), a pattern, a tinted background. A cream-on-cream bento with only typography inside reads as boring AI default, even when the rest of the page is good.
* **Mobile collapse must be explicit per section.** For every multi-column layout, declare the `< 768px` fallback in the same component. No "it'll work, Tailwind handles it" assumptions.

### 4.8 Image & Visual Asset Strategy

Landing pages and portfolios are **visual products**. Text-only pages with fake-screenshot divs are slop.

**Budget first (see `taste-core/reference/asset-budget.md`).** Declare NONE, SPOT, SECTION, or FULL before generating anything. NONE is the default for edits, bug fixes, copy changes, accessibility work, performance work, and any project that already has an asset library or a design system. SPOT (1 to 3 images) is the default for a new page. SECTION and FULL happen only when the user asks for a visual direction pass or a comp set. Never escalate silently, and never generate for a small change.

**HARD**: no critical text is ever baked into a generated image: no value proposition, price, CTA label, navigation, or legal text. The image carries composition and mood; real text lives in markup.

**Priority order within the declared budget:**
1. **Image-generation tool, when the budget allows it.** If ANY image-gen tool is available in the environment (`generate_image`, MCP image tool, IDE-integrated gen, OpenAI image tools, etc.) you MUST use it to create section-specific assets: hero photography, product shots, texture backgrounds, mood images. Generate at the right aspect ratio for the section. Do not skip this step because hand-rolled CSS feels faster.
2. **Real web images second.** When no gen tool is available, use real photography sources. Acceptable defaults:
   * `https://picsum.photos/seed/{descriptive-seed}/{w}/{h}` for placeholder photography (seed should describe the section, e.g. `marrow-cookware-kitchen`)
   * Actual stock or brand URLs when the brief provides them
   * Open-license sources (Unsplash via direct URL, Pexels) if explicitly allowed
3. **Last resort: tell the user.** If neither is possible, do NOT fill the page with hand-rolled SVG illustrations or div-based "fake screenshots." Instead, leave clearly-labeled placeholder slots (`<!-- TODO: hero product photo, 1600x1200 -->`) and at the end of the response say: *"This page needs real images at: \[list of placements\]. Please generate or provide them."*

**Even minimalist sites need real images.** A pure-text page is not minimalism. It is incomplete work. Even an editorial Linear-style site needs at least 2-3 real images (hero, one product/lifestyle shot, one supporting image). Generate B&W minimalist photography if the brief is restrained; do not skip images entirely because the dial is low.

**Real company logos for social proof.** When the brief calls for a "Trusted by / Used by / Customers" logo wall, do NOT default to plain text wordmarks (`<span>Acme Co</span>` styled in a row). Use real SVG logos:
* **Source: Simple Icons** (`https://cdn.simpleicons.org/{slug}/ffffff` for any color, or `simple-icons` npm package). Covers most known brands.
* **Alternative: devicon** for tech-stack logos (`@svgr/cli` or CDN).
* **Make-up the brand name? Then make-up an SVG mark too.** Generate a simple monogram (one letter in a circle, two-letter ligature, abstract glyph) rendered as an inline `<svg>` matching the page style. Plain text wordmarks for invented brand names look generic.
* **Always** ensure logos render in both light and dark mode (white-on-dark, black-on-light, or single-color theme variable).
* **LOGO-ONLY rule (mandatory):** logo wall = logos and nothing else. Do NOT print industry / category labels below each logo (no `Vercel` + `hosting` underneath, no `Stripe` + `payments`, no `Cloudflare` + `infra`). The logo is the credibility, the label adds nothing the user does not already know. Optional: brand name as alt-text for screen readers, optional link to the brand's site. That is it.

**Hand-rolled illustrations:**
* SVG icons from libraries: fine (see Section 3.C).
* Hand-rolled decorative SVGs (custom illustrations, logos, marks): **strongly discouraged**, never as default. Acceptable only when:
  - The brief explicitly calls for it ("draw me an SVG logo")
  - It's a single, simple geometric mark (a square, a circle, a wordmark in display type)
  - You're confident in the output quality

**Div-based fake screenshots are banned.** A "hand-built product preview" rendered with `<div>` rectangles, fake task lists, fake dashboards, fake terminal windows is a Tell. If you need to show a product:
* Use a real screenshot URL if one exists
* Generate one via image tool
* Use a real component preview (an actual mini-version of the UI inside the page)
* Or skip the preview entirely and use editorial photography

**Hero needs a real visual.** Text + gradient blob is not a hero - it's a placeholder.

### 4.9 Content Density

Landing pages live on the **first impression**, not the full read. Cut ruthlessly.

* **Default content shape per section:** short headline (≤ 8 words) + short sub-paragraph (≤ 25 words) + one visual asset OR one CTA. Anything more must be justified by the section's job.
* **No data-dump sections.** A 20-row publication table, a 30-row award list, a giant pricing matrix on a marketing page = wrong layout. Use:
  - Top 3-5 highlights + "View full list" link
  - Marquee / carousel for breadth
  - Different page entirely if the data is the product
* **Long lists need a different UI component, not a longer list.** Default `<ul>` with bullets / `divide-y` rows is the lazy choice. If you have > 5 items, reach for one of these instead:
  - 2-column split with grouped items
  - Card grid with image + label per item
  - Tabs / accordion if items are categorisable
  - Horizontal scroll-snap pills
  - Carousel for breadth-heavy lists (testimonials, logos, capabilities)
  - Marquee for "lots-of-things-that-don't-need-individual-attention"
  A spec sheet with 10 rows + a hairline under every row is the WORST default. Either group rows into 2-3 chunks with sparse dividers, or move to a card-per-spec layout.
* **Spec sheets specifically (the Marrow-cookware pattern).** A long product specification table with `border-b` on every row is the AI default for cookware / hardware / apparel / artisan-goods briefs. Banned. Concrete alternatives:
  - **2-col card grid:** each spec gets its own card with the spec name, the value (large display number), and a one-line "why it matters" body. Cards arranged 2-col on desktop, 1-col mobile.
  - **Scroll-snap horizontal pills:** each spec is a pill, user can flick through.
  - **Grouped chunks:** group 10 specs into 3 logical clusters (e.g. "Materials", "Cooking", "Warranty"), each cluster gets ONE soft divider and a cluster heading.
  - **Featured-vs-rest:** 3-4 hero specs visualised as large display tiles, the rest collapsed under a "View full specifications" disclosure.

* **COPY SELF-AUDIT (mandatory before ship):** Before declaring any task done, re-read every visible string on the page (headlines, subheads, eyebrows, button labels, body copy, captions, alt text, footer text, error messages). Flag any string that is:
  - **Grammatically broken** ("free on its past", "two plans but one is honest", "to put it on the table" out of context)
  - **Has unclear referents** ("we plan to stay that way" without prior context)
  - **Sounds like AI hallucination** (cute-but-wrong wordplay, forced metaphors that don't track, "elegant nothing" phrases)
  - **Reads like an LLM trying to sound thoughtful** (passive-aggressive humility, fake-craftsman labels, mock-poetic micro-meta)
  Rewrite every flagged string. If unsure whether a string makes sense, replace it with a plain functional sentence. AI-generated cute copy is worse than boring copy.
* **Fake-precise numbers are flagged.** Numbers like `92%`, `4.1×`, `48k`, `5.8 mm`, `13.4 lb` either:
  - Come from real data (brief, brand guidelines, public metrics) - fine
  - Are explicitly labeled as mock (`<!-- mock -->`, "example", "sample data") - fine
  - Are AI-invented spec aesthetics - banned. Don't fake engineering precision the brand doesn't claim.
* **One copy register per page.** Don't mix technical mono ("47 tasks · 0.6 ctx-switches/day"), editorial prose, and marketing punch in the same composition unless the brand voice explicitly calls for it.

### 4.10 Quotes & Testimonials

* **Max 3 lines** of quote body. Never 6. If the original quote is longer → cut it. A landing-page quote is a snippet, not the full review.
* For very small font sizes (e.g. footer-style testimonials), the line cap can stretch slightly. Spirit: "fits in a glance."
* **No em-dashes inside the quote text** as design flourish (long pauses, kinetic em-dashes, em-dash-bullets). See Section 9.G - em-dash is completely banned.
* Attribution: name + role + (optionally) company. Never name only ("- Sarah").
* Quote marks: use real typographic quotes ( " " ) or none at all. Not straight ASCII ( " ).

### 4.11 Page Theme Lock (Light / Dark Mode Consistency)

The page has ONE theme. Sections do not invert.

* If the page is dark mode, ALL sections are dark mode. No light-mode-warm-paper section sandwiched between dark sections (or vice versa). The user must not feel they walked into a different website mid-scroll.
* The exception: if the brief explicitly calls for a "Color Block Story" or "Theme Switch on Scroll" device AND that is a deliberate composition (one full theme switch with a strong transition, not random alternation), it is allowed once per page.
* Default behaviour: pick light, dark, or auto (`prefers-color-scheme`) at the page level and lock it. Section-level background tints within the same theme family are fine (`bg-zinc-950` next to `bg-zinc-900`); flipping to `bg-amber-50` in the middle of a `bg-zinc-950` page is broken.
* When using a design system with built-in theming (Radix Themes, shadcn/ui with `<Theme>`), set the theme ONCE in `layout.tsx` or the page root. Do not let individual sections override.

---

## 5. CONTEXT-AWARE PROACTIVITY

**Loaded on demand.** Full scroll-section skeletons (Sticky-Stack, Horizontal-Pan, Scroll-Reveal) and the forbidden-animation list live in `reference/scroll-skeletons.md`. Read that file only when the build actually uses a scroll-driven section. For everyday builds you do not need it; the motion rules that always apply are in Section 6.

## 6. PERFORMANCE & ACCESSIBILITY GUARDRAILS

### 6.A Hardware Acceleration
* Animate ONLY `transform` and `opacity`. Never animate `top`, `left`, `width`, `height`.
* Use `will-change: transform` sparingly - only on elements that will actually animate.

### 6.B Reduced Motion (mandatory)
* **Any motion above `MOTION_INTENSITY > 3` MUST honor `prefers-reduced-motion`.** This is non-negotiable.
* In Motion: wrap with `useReducedMotion()` and degrade to static.
* In CSS: gate animations behind `@media (prefers-reduced-motion: no-preference)` or provide an override block under `@media (prefers-reduced-motion: reduce)` that disables.
* Infinite loops, parallax, scroll-hijack, and magnetic physics MUST collapse to static / instant under reduced motion.

### 6.C Dark Mode (mandatory for any consumer-facing page)
* Design for **both modes from the start**. Never ship light-only or dark-only without explicit user instruction.
* Use Tailwind `dark:` variant OR CSS variables for tokens. Pick one strategy per project.
* **Do not prescribe specific dark-mode colors here.** The brief decides. Maintain visual hierarchy, brand identity, and WCAG AA contrast (AAA for body) across both modes.
* Respect `prefers-color-scheme: dark`. Default to system preference unless the brand insists on one mode.

### 6.D Core Web Vitals Targets
* **LCP** < 2.5s. Hero image must be `next/image priority` or preloaded.
* **INP** < 200ms. Heavy work off main thread.
* **CLS** < 0.1. Reserve space for images, fonts, embeds.
* Run Lighthouse before declaring a page done.

### 6.E DOM Cost
* Apply grain / noise filters EXCLUSIVELY to fixed, `pointer-events-none` pseudo-elements (e.g., `fixed inset-0 z-[60] pointer-events-none`). NEVER on scrolling containers - continuous GPU repaints destroy mobile FPS.
* Be aware of bundle size. Motion is not tiny. Three.js is large. Lazy-load anything that's not above-the-fold.

### 6.F Z-Index Restraint
NEVER spam arbitrary `z-50` or `z-10`. Use z-index strictly for systemic layer contexts (sticky navbars, modals, overlays, grain). Document the z-index scale in a project constants file.

---

## 6.5 SECURITY GUARDRAILS (XSS)

> **Why this section exists.** A generated page can look flawless and still ship a cross-site-scripting hole. XSS is the one class of frontend bug that is invisible in a screenshot and invisible in a Lighthouse score, so the polish-and-performance loop never catches it. AI-written React/Next code leaks XSS more often than it leaks bad layout, because the unsafe path (render this string as HTML) is short and the safe path takes a thought. This section makes the safe path the required one. Aesthetics are the base skill's job; not shipping an exploitable page is this section's.

**Scope.** This is a floor, not a full security audit. It covers the XSS vectors an AI actually introduces in frontend code. It is not a substitute for a real pentest or a server-side security review.

### 6.5.A The hard rules

- **Never pass unsanitized input to `dangerouslySetInnerHTML`.** This is the number-one AI XSS vector. If HTML must be rendered (rich text, markdown, CMS content), sanitize it first with a vetted library (DOMPurify or equivalent), and render the sanitized output. If you can avoid raw HTML entirely (render as text, or map to components), do that instead. Never build the HTML string from user input by hand.
- **Never write user input into `innerHTML`, `outerHTML`, `document.write`, or `insertAdjacentHTML`.** Use `textContent` / React children, which escape by default. Trust React's default text rendering; the danger is only when you opt out of it.
- **Validate URL schemes before using input in `href`, `src`, `action`, or `formAction`.** A value like `javascript:alert(1)` in an `href` is XSS. Allow only `http:`, `https:`, `mailto:`, `tel:` (and relative paths) for user-supplied links. Reject or strip anything else, including `javascript:`, `data:`, and `vbscript:`.
- **Never `eval`, `new Function`, or `setTimeout`/`setInterval` with a string argument built from input.** No dynamic `<script>` injection from user data.
- **Do not disable framework escaping.** No `v-html` (Vue) or template `| safe` filters on unsanitized input; no React `dangerouslySetInnerHTML` as a shortcut to "make the markup work". If the markup fights you, fix the data shape, do not bypass escaping.
- **Sanitize markdown and rich-text on the way in AND escape on the way out.** Markdown renderers can emit raw HTML; enable the renderer's safe mode or run the output through a sanitizer. A "preview" of user markdown is a classic XSS surface.

### 6.5.B Supporting practices

- **Prefer libraries over hand-rolled sanitizers.** A regex that "strips script tags" is not sanitization and will be bypassed. Use DOMPurify (client) or a maintained server-side sanitizer.
- **Config-level defense where cheap.** When the project has a place for it, a Content-Security-Policy that disallows inline script is a strong backstop. Note it as a recommendation; do not silently add security headers the user did not ask for (that is a config change, and belongs to their infra decision).
- **Treat everything from outside as input.** URL params, query strings, `localStorage`, `postMessage`, third-party API responses, and CMS fields are all untrusted, not just form fields.

### 6.5.C What NOT to do

- Do not claim a page is "secure". This section reduces the common frontend XSS vectors; it does not certify the app. State what was done ("user HTML is sanitized with DOMPurify before render; link schemes are allow-listed"), not a guarantee.
- Do not add a heavy sanitizer to a page that renders no user-controlled HTML at all. If every string on the page is static or React-escaped text, there is nothing to sanitize; say so rather than importing DOMPurify for nothing.
- Do not silently change the user's security headers, CSP, or server config as a side effect of a design task. Recommend, do not impose.



## 7. DIAL DEFINITIONS (Technical Reference)

### DESIGN_VARIANCE (Level 1-10)
* **1-3 (Predictable):** Symmetrical CSS Grid (12-col, equal fr-units), equal paddings, centered alignment.
* **4-7 (Offset):** `margin-top: -2rem` overlaps, varied image aspect ratios (4:3 next to 16:9), left-aligned headers over center-aligned data.
* **8-10 (Asymmetric):** Masonry layouts, CSS Grid with fractional units (`grid-template-columns: 2fr 1fr 1fr`), massive empty zones (`padding-left: 20vw`).
* **MOBILE OVERRIDE:** For levels 4-10, asymmetric layouts above `md:` MUST collapse to strict single-column (`w-full`, `px-4`, `py-8`) on viewports `< 768px`.

### MOTION_INTENSITY (Level 1-10)
* **1-3 (Static):** No automatic animations. CSS `:hover` and `:active` states only. `prefers-reduced-motion` is the default mode anyway.
* **4-7 (Fluid CSS):** `transition: all 0.3s cubic-bezier(0.16, 1, 0.3, 1)`. `animation-delay` cascades for load-ins. Focus on `transform` and `opacity`.
* **8-10 (Advanced Choreography):** Complex scroll-triggered reveals, parallax, scroll-driven animation (CSS `animation-timeline` or GSAP ScrollTrigger). Use Motion hooks. **NEVER use `window.addEventListener('scroll')`** - it is a hard ban, not a "prefer-not." See Section 5.D for the allowed alternatives.

### VISUAL_DENSITY (Level 1-10)
* **1-3 (Art Gallery):** Lots of white space. Huge section gaps (`py-32` to `py-48`). Expensive, clean.
* **4-7 (Daily App):** Standard web app spacing (`py-16` to `py-24`).
* **8-10 (Cockpit):** Tight paddings. No card boxes; 1px lines separate data. Mandatory: `font-mono` for all numbers.

---

## 8. DARK MODE PROTOCOL

Dual-mode by default. Never assume light-only unless the brief is print-emulating editorial.

### 8.A Token Strategy (pick one, stick to it)
* **Tailwind `dark:` variant** (default for utility-first projects): every color utility paired with its dark variant (`bg-white dark:bg-zinc-950`, `text-gray-900 dark:text-gray-100`).
* **CSS variables** (for shadcn/ui, Radix Themes, or component libraries with theming): define semantic tokens (`--surface`, `--surface-elevated`, `--text-primary`, `--accent`) and swap values under `[data-theme="dark"]` or `@media (prefers-color-scheme: dark)`.

### 8.B Do Not Prescribe Specific Colors Here
The brief and brand decide. This skill enforces only:
* **Contrast** - WCAG AA minimum for body text, AAA target for hero copy.
* **Hierarchy parity** - visual hierarchy that works in light must work in dark. If a CTA pops in light, it pops in dark.
* **Brand fidelity** - primary brand color stays recognisable. Don't desaturate the brand into a dark mode.
* **No pure `#000000` and no pure `#ffffff`** - use off-black (zinc-950, near-black warm gray) and off-white. Pure values kill depth. **(BRUTALIST OVERRIDE, Section 4.0.A: this is inverted - pure #000/#fff are REQUIRED here. Follow 4.0, ignore this line.)**

### 8.C Default Mode
Respect `prefers-color-scheme` unless the brand insists. Add a manual toggle if either mode would lose key brand expression.

### 8.D Test in Both Modes Before Finishing
Open the page in both modes during development. Do not ship a page you've only seen in one mode.

---

## 9. AI TELLS (Forbidden Patterns)

Avoid these signatures unless the brief explicitly asks for them.

### 9.A Visual & CSS
* **NO neon / outer glows** by default. Use inner borders or subtle tinted shadows. **(BRUTALIST NOTE: flat fluorescent fills are used here, but the anti-GLOW part still holds - flat color yes, soft outer glow no. See 4.0.A.)**
* **NO pure black (`#000000`).** Off-black, zinc-950, or charcoal. **(BRUTALIST OVERRIDE, Section 4.0.A: inverted - pure black is required. Follow 4.0.)**
* **NO oversaturated accents.** Desaturate to blend with neutrals.
* **NO excessive gradient text** for large headers.
* **NO custom mouse cursors.** Outdated, accessibility-hostile, perf-hostile.

### 9.B Typography
* **AVOID Inter as default.** See Section 4.1. Override path exists.
* **NO oversized H1s** that just scream. Control hierarchy with weight + color, not raw scale.
* **Serif constraints:** Serif for editorial / luxury / publication. Not for dashboards.

### 9.C Layout & Spacing
* **Mathematically perfect** padding and margins. No floating elements with awkward gaps.
* **NO 3-column equal feature cards.** The generic "three identical cards horizontally" feature row is banned. Use 2-column zig-zag, asymmetric grid, scroll-pinned, or horizontal-scroll alternative.

### 9.D Content & Data ("Jane Doe" Effect)
* **NO generic names.** "John Doe", "Sarah Chan", "Jack Su" → use creative, realistic, locale-appropriate names.
* **NO generic avatars.** No SVG "egg" or Lucide user icons → use believable photo placeholders or specific styling.
* **NO fake-perfect numbers.** Avoid `99.99%`, `50%`, `1234567`. Use organic, messy data (`47.2%`, `+1 (312) 847-1928`).
* **NO startup-slop brand names.** "Acme", "Nexus", "SmartFlow", "Cloudly" → invent contextual, premium names that sound real.
* **NO filler verbs.** "Elevate", "Seamless", "Unleash", "Next-Gen", "Revolutionize" → concrete verbs only.

### 9.E External Resources & Components
* **NO hand-rolled SVG icons.** Use Phosphor / HugeIcons / Radix / Tabler. Lucide on explicit request only.
* **Hand-rolled decorative SVGs strongly discouraged** as default (see Section 4.8).
* **NO div-based fake screenshots.** Never build a fake product UI out of `<div>` rectangles to simulate a screenshot. Use real images, generated images, or skip the preview.
* **NO broken Unsplash links.** Use `https://picsum.photos/seed/{descriptive-string}/{w}/{h}`, or generated photo placeholders, or actual assets.
* **shadcn/ui customization:** Allowed, but NEVER in default state. Customize radii, colors, shadows, typography to the project aesthetic.
* **Production-Ready Cleanliness:** Code visually clean, memorable, meticulously refined.

### 9.F Production-Test Tells (banned outright)

These patterns came out of real LLM-generated landing-page tests. They are the signatures the model defaults to when it tries to "look designed." Treat them as hard bans unless the brief explicitly calls for one.

**Hero & top-of-page**
* **NO version labels in the hero.** `V0.6`, `v2.0`, `BETA`, `INVITE-ONLY PREVIEW`, `EARLY ACCESS`, `ALPHA` - banned as default eyebrows. Only acceptable when the brief is explicitly about a product launch / preview status.
* **NO "Brand · No. 01"-style sub-eyebrows.** "Marrow · No. 01 · The 6-quart" type micro-meta lines. Skip them.

**Section numbering & micro-labels**
* **NO section-number eyebrows.** `00 / INDEX`, `001 · Capabilities`, `002 · Featured commission`, `06 · how it works`, `05 · The honest table` - banned. Eyebrows should name the topic in plain language, not enumerate.
* **NO `01 / 4`-style pagination on images or bento tiles.** If the user can count, they don't need the label.
* **NO `Scroll · 001 Capabilities`-style scroll cues.** A simple arrow or "Scroll" is enough; no section-number prefix.
* **NO "Index of Work, 2018 - 2026"-style range labels** as eyebrows. Just say what the section is.

**Separators & dots**
* **The middle-dot (`·`) is rationed.** Maximum 1 per line in metadata strips. Do NOT use it as the default separator for everything ("foo · bar · baz · qux · quux"). If you need a separator family, prefer line breaks, hairlines, or columns.
* **NO decorative colored status dots on every list/nav/badge.** A colored dot before "ONE Q4 SLOT OPEN" or before every nav link, or every task row - banned by default. Acceptable only when the dot conveys actual semantic state (a server status, an availability flag) and is used sparingly.

**Em-dashes & typography flourishes**
* **NO em-dash (`—`) as a design element OR anywhere else.** See Section 9.G below for the complete, non-negotiable ban. The em-dash character is forbidden in headlines, eyebrows, pills, body copy, quotes, attribution, captions, button text, and alt text. Use the regular hyphen (`-`).
* **NO `<br>`-broken-and-italicized headlines** as a default "design move." "for thirty\<br\>*years.*" type splits. Headlines should read naturally first, get clever only when the brief demands it.
* **NO vertical rotated text** ("INDEX OF WORK, 2018 - 2026" rotated 90°). Agency-portfolio cliché. Use it only when the brief is explicitly agency / Awwwards / experimental AND it serves a real composition purpose.
* **NO crosshair / hairline grid lines as decoration.** Vertical and horizontal lines drawn just to make the page "feel designed" - banned. Use them only when they organize real content.

**Fake product previews**
* **NO div-based fake product UI in the hero** (fake task list, fake terminal, fake dashboard built from styled divs). It is the #1 LLM-design Tell. Use a real screenshot, a generated image, a real component preview, or none at all.
* **NO fake version footers** ("v0.6.2-rc.1", "last sync 4s ago · main") inside fake screenshots. Adds nothing, screams AI.

**Marketing-copy Tells**
* **NO "Quietly in use at" / "Quietly trusted by"** social-proof headers. Use natural language: "Trusted by", "Used at", "Customers include", or skip the heading entirely if the logos speak.
* **NO "From the field" / "Field notes" / "Currently on the bench" / "On our desks" / "Loose plates" style poetic labels** on quote, blog, or sidebar sections. Reads as performative-craftsman. Use plain functional labels ("Testimonials", "Latest writing", "Now working on") or skip the label.
* **NO "We respect the French ones"-style** mock-humble industry-references in body copy. Cute and AI-y.
* **NO weather / locale strips** ("LIS 14:23 · 18°C") in headers/footers unless the brief is explicitly about a place / time-zone-distributed studio.
* **NO micro-meta-sentences under eyebrows.** Sentences like *"Each of these is a feature we ship today, not a roadmap promise. The list will stay short on purpose."* sitting under a section heading are clutter. Eyebrow + Headline + Body is enough.
* **NO generic step labels.** "Stage 1 / Stage 2 / Stage 3", "Step 1 / Step 2 / Step 3", "Phase 01 / Phase 02 / Phase 03", "Pass One / Pass Two / Pass Three". Banned. The actual step content is the label. If you must show progression, use the verb-noun directly ("Install", "Configure", "Ship") not "Stage 1: Install".

**Pills, labels and version stamps**
* **NO pills/labels/tags overlaid on images.** No `<span>` overlays on photos with tags like `Brand · 02`, `PLATE · BRAND`, `Field notes - journal`. Either let the image speak alone, or add a caption directly below (outside the image).
* **NO photo-credit captions as decoration.** Strings like `Field study no. 12 · Ines Caetano`, `Plate 03 · House archive`, `Frame XII · 35mm` under stock/picsum images are pretentious. Photo credit is allowed ONLY when there is a real photographer being credited for a real photo (with permission). Otherwise: skip the caption or use a one-line functional caption ("The 6-quart, in Sage.").
* **NO version footers on marketing pages.** Footer strings like `v1.4.2`, `Build 0048`, `last sync 4s ago · main` are CLI / devtool fixtures, not landing-page content. Banned on marketing/landing/portfolio pages.
* **NO "Reservation 412 of 800"-style live-stock counters** as decoration. Only if the brief is explicitly a limited-run waitlist with real data.

**Decoration text strips**
* **NO decoration text strip at hero bottom.** Patterns like `BRAND. MOTION. SPATIAL.`, `TYPE / FORM / MOTION`, `DESIGN · BUILD · SHIP`, `ESTD. 2018 · LISBON · BRAND. MOTION. SPATIAL.` as a small mono-caps strip across the bottom of the hero are an agency-portfolio cliché. Banned by default. Only acceptable when the strip carries real, navigable links (sticky bottom nav) or real status info (cookie banner, build info on a docs site).
* **NO floating top-right sub-text in section headings.** Pattern: section has a giant left-aligned headline; in the top-right corner of the same section header there is a small explainer paragraph floating with no clear alignment to anything else. That floater is the Tell. Either put the sub-text directly under the headline, or build a clean 2-column header (left: headline, right: aligned body), but not a tiny corner paragraph.

**Lists, dividers and scoring**
* **NO `border-t` + `border-b` on every row of a long list / spec table.** Pick one (bottom-border between rows OR top-border above the group) and use it sparsely. A 10-row spec table with hairlines under each row is the laziest layout - see Section 4.9 for alternative UI components.
* **NO scoring/progress bars with filled background tracks** as comparison visuals. If you need to show "X out of Y" comparisons, prefer a number + small icon, or a tiny inline bar WITHOUT a background track. Big filled `bg-zinc-200` tracks with a partial fill on top are dashboard-UI clutter on a landing page.

**Locale, time, scroll cues**
* **Locale / city-name / time / weather strips are banned for 99% of briefs.** "Lisbon, working with founders" in the hero, "1200-690 Lisbon, Portugal" in the footer, "Lisbon 14:23 · 18°C" in the nav. These are agency-portfolio decoration tells. Allowed ONLY when: the brief explicitly describes a globally-distributed studio with timezone-relevant work, OR a travel-focused brand, OR a real-world physical venue. A single contact-address mention in the footer is fine; an atmospheric locale strip is not.
* **Scroll cues are banned.** `Scroll`, `↓ scroll`, `Scroll to explore`, `Scroll to walk through it`, animated mouse-wheel icons. If the user has not scrolled yet, they are looking at the hero. They know what scroll is. The bottom of the viewport does not need a label.
* **ZERO decorative status dots by default.** A coloured dot before nav items, before list rows, before badges, before status labels is a Tell. Only acceptable when conveying real semantic state (a live indicator on actual server status, a live availability flag) and limited to one per page section.

### 9.G EM-DASH BAN (the single most-violated Tell)

**Em-dash (`—`) is COMPLETELY banned.** It is the LLM's signature stylistic crutch and it is the #1 visual Tell in production tests. There is no "limited use" allowance, no "natural language frequency" allowance, no "in body copy is fine" allowance. None.

* **Banned in headlines.** Use a period or a comma.
* **Banned in eyebrows / labels / pills / button text / image captions / nav items.** Replace with line breaks, columns, or hairlines.
* **Banned in body copy.** Restructure the sentence: two sentences with a period, OR a comma, OR parentheses, OR a colon.
* **Banned in quote attribution.** Use a normal hyphen with spaces (` - `) or a line break + smaller-weight name.
* **Banned in en-dash form too (`–`) when used as a separator.** Date ranges (`2018-2026`) use a hyphen. Number ranges (`€40-80k`) use a hyphen.

The ONLY permitted dash characters on the page are:
* Regular hyphen `-` (for compound words, ranges, line dividers in markup)
* Minus sign in math (`-5°C`)

If your output contains a single `—` or `–` anywhere visible to the user, the output fails the Pre-Flight Check and must be rewritten.

This rule is non-negotiable. The agent has historically ignored em-dash limits when phrased as "use sparingly." The phrasing here is binary: zero em-dashes.

---

## 10. REFERENCE VOCABULARY (Pattern Names the Agent Should Know)

**Loaded on demand.** The full pattern vocabulary (40+ named heroes, layouts, cards, scroll effects, micro-interactions) lives in `reference/pattern-vocabulary.md`. Read it when you need a pattern name you do not already know, or when casting a section you want to build by hand. The families the Layout Cast reaches for most are already summarized in Section 1.5.C.

## 11. REDESIGN PROTOCOL

**Loaded on demand.** The full redesign protocol (mode detection, the Section 11.B audit, modernization levers, preservation rules) lives in `reference/redesign-protocol.md`. Read it only when the task is a redesign of an existing site. Skip entirely for greenfield builds.

## 12. THE BLOCK LIBRARY

v3 ships real blocks (v2 left this empty). Use a shipped block when a cast slot matches it, then adapt copy and tokens.

### 12.0 Shipped blocks (v3 index)

Read the block file before building that section. Each file is self-contained and follows the 8-part body contract below.

| Cast family | Block file | Tier |
| --- | --- | --- |
| Editorial Manifesto hero | `blocks/hero/editorial-manifesto.md` | first-choice alternative to Asymmetric Split |
| Sticky-Stack feature | `blocks/feature/sticky-stack.md` | structural-variety (motion-gated, `MOTION_INTENSITY > 4`) |
| Editorial-Asymmetric feature | `blocks/feature/editorial-asymmetric.md` | structural-variety (no motion needed) |
| Bento Grid feature | `blocks/feature/bento-grid.md` | safe tier workhorse |

When the Layout Cast (Section 1.5.C) requires a structural-variety family, prefer `sticky-stack` (if motion allows) or `editorial-asymmetric` (always available), because they ship as real, pre-flighted blocks. When it casts a non-default hero, `editorial-manifesto` is the shipped first choice. Families named in Section 10 without a shipped block are still valid to build by hand against this same schema.

**Loaded on demand.** The full block schema (frontmatter spec, the 8-part body contract, file-location and discipline rules) lives in `reference/block-library-contract.md`. Read it only when you are authoring a NEW block. To USE a shipped block, just open its file from the index above.

## 13. OUT OF SCOPE

This skill is NOT for:
* Dashboards / dense product UI / admin panels (use Fluent, Carbon, Atlassian, or Polaris from Section 2.A).
* Data tables (use TanStack Table or AG Grid).
* Multi-step forms / wizards (use Form-specific patterns; this skill won't make them better).
* Code editors (use Monaco / CodeMirror with their official skinning).
* Native mobile (use Apple HIG / Material directly).
* Realtime collab UIs (presence, cursors, OT-aware - different problem class).

If the brief is one of the above, **say so explicitly**, point to the right tool, and only apply this skill's marketing-page / about-page / landing-page parts to the surfaces where they apply.

**Why product design systems are named in this file at all.** They exist here for exactly one purpose: routing a task away from this skill. Naming Fluent, Carbon, Atlassian, or Polaris is never permission to build a dashboard with these rules. If any passage in this file reads like guidance for building product UI, treat it as a scope leak and fall back to `taste-core/reference/scope-router.md`.

---

## 13.5 LOOK AND FIX (v3, Render Before You Judge)

Section 14 is a written self-check. Written checks miss what only shows in pixels: uneven spacing, a hero that technically fits and still reads as a template, an image that looks like stock, a section that repeats the rhythm of the one above. Run this loop on the rendered page before Section 14.

1. **Render and look.** Take full-page screenshots at 1280 and 390 wide, with the agent's browser tool or `npm run verify:screens` when it exists (taste-core Section 6). Open every screenshot and look at it.
2. **Critique like a design director who has seen a thousand AI-built pages.** List the three spots that look most generated, each with the section, what gives it away, and the fix. Check these first:
   - Swap the name and logo for a competitor's. Does the page still work? Name the section where it does.
   - Is any image generic stock, a random placeholder, or unrelated to the product?
   - Does the copy say anything only this product could say?
   - Do two adjacent sections share one rhythm (heading, paragraph, grid of equal cells)?
   - Is spacing uneven, is anything misaligned, does anything overflow at 390?
   - Was a recommendation from this file (a suggested font, palette, or hero paradigm) picked by reflex, with no reason from the brief? A recommendation picked by reflex is the next template.
3. **Fix all three, render again, look again.**
4. **Stop after two rounds,** or sooner when a round finds nothing worth fixing. Report each round in a few lines: what it found, what changed.

With no way to render (no browser, no server), say so and label the page DRAFT. Never describe the look of a page you have not seen.

## 14. FINAL PRE-FLIGHT CHECK

Run this matrix before outputting code. This is the last filter.

**THIS IS NOT OPTIONAL. Run every box. If any box fails, the output is not done.**

- [ ] **Look and fix (v3, Section 13.5)**: page rendered, screenshots at 1280 and 390 actually opened, up to two critique rounds run and reported?
- [ ] **Brief inference** declared (Section 0.B one-liner)?
- [ ] **Dial values** explicit and reasoned from the brief, not silently using baseline?
- [ ] **LAYOUT CAST posted (v3, Section 1.5)**: section list written before markup, each section assigned a layout family, no family used twice?
- [ ] **Hero paradigm cast (v3, Section 1.5.B)**: one of the 6 paradigms explicitly picked, and different from the previous build (no default Asymmetric Split)?
- [ ] **Structural-variety floor (v3, Section 1.5.C)**: at least 2 structural-variety families in the cast, at least 5 distinct families across an 8-section page?
- [ ] **Performance Gate (v3, Section 15)**: on a FINAL build, was Lighthouse actually run on a production build, with Performance >= 90 and A11y/BP/SEO >= 95, and the real numbers reported (not asserted)? If the environment cannot run Lighthouse, is that stated explicitly rather than claiming a score?
- [ ] **Fidelity declared (v3, Section 15.C)**: is this output labeled DRAFT or FINAL, so a draft is never mistaken for a guaranteed page?
- [ ] **XSS guardrails (Section 6.5)**: no unsanitized `dangerouslySetInnerHTML`/`innerHTML`; user URLs allow-listed by scheme (no `javascript:`); markdown sanitized; no string-built dynamic script? Raw-HTML *look* is fine, raw XSS hole is not.
- [ ] **Design system** chosen from Section 2 if applicable, or aesthetic labeled honestly?
- [ ] **Redesign mode** detected and audit performed (if applicable, Section 11)?
- [ ] **ZERO em-dashes (`—`) anywhere on the page.** Headlines, eyebrows, pills, body, quotes, attribution, captions, buttons, alt text. Zero. (Section 9.G - non-negotiable.)
- [ ] **Page Theme Lock**: ONE theme (light, dark, or auto) for the whole page. No section flips to inverted mode mid-page (Section 4.11)?
- [ ] **Color Consistency Lock**: one accent color used identically across all sections (Section 4.2)?
- [ ] **Shape Consistency Lock**: one corner-radius system applied consistently (Section 4.4)?
- [ ] **Button Contrast Check**: every CTA text is readable against its background (no white-on-white, WCAG AA 4.5:1)?
- [ ] **CTA Button Wrap**: no CTA label wraps to 2+ lines at desktop?
- [ ] **Form Contrast Check**: form inputs, placeholders, focus rings, labels all pass WCAG AA against the section background?
- [ ] **Serif discipline**: if a serif is used, it is NOT Fraunces or Instrument_Serif (or it is, with explicit brand justification)? Different serif from your previous project?
- [ ] **Premium-consumer palette check**: if the brief is premium-consumer (cookware / wellness / artisan / luxury), the palette is NOT the AI-default beige+brass+oxblood+espresso family? Different family from your previous premium-consumer project?
- [ ] **Italic descender clearance**: every italic word with `y g j p q` has `leading-[1.1]` min + `pb-1` reserve?
- [ ] **Hero fits the viewport**: headline ≤ 2 lines, subtext ≤ 20 words AND ≤ 4 lines, CTA visible without scroll, font scale planned around image?
- [ ] **Hero top padding**: max `pt-24` at desktop, hero content does not float halfway down the viewport?
- [ ] **Hero stack discipline**: max 4 text elements in hero (eyebrow OR brand strip, headline, subtext, CTAs)? No tiny tagline below CTAs, no trust micro-strip in hero?
- [ ] **EYEBROW COUNT (mechanical)**: count instances of `uppercase tracking` micro-labels above section headlines across all components. Count ≤ ceil(sectionCount / 3)? Hero counts as 1.
- [ ] **Split-Header Ban**: no "left big headline + right small explainer paragraph" pattern as a section header (vertical stack instead)?
- [ ] **Zigzag Alternation Cap**: no 3+ consecutive sections with the same image+text-split layout?
- [ ] **No Duplicate CTA Intent**: no two CTAs with the same intent ("Get in touch" + "Let's talk" both on page = Fail)?
- [ ] **Logo wall = logo only**: no industry / category labels printed below logos?
- [ ] **Bento Background Diversity**: at least 2-3 bento cells have real visual variation (image, gradient, pattern), not all white-on-white text cards?
- [ ] **"Used by / Trusted by" logo wall** lives UNDER the hero, not inside it, uses REAL SVG logos (Simple Icons / devicon) or generated SVG marks, NOT plain text wordmarks?
- [ ] **Copy Self-Audit**: every visible string re-read, no grammatically-broken or AI-hallucinated phrases ("free on its past" type) shipped?
- [ ] **Motion motivated**: every animation can be justified in one sentence (hierarchy / storytelling / feedback / state transition), no GSAP-for-show?
- [ ] **Marquee max-one-per-page**: no two horizontal marquees on the same page?
- [ ] **Navigation on ONE line** at desktop, height ≤ 80px?
- [ ] **Section-Layout-Repetition** check: no two sections share the same layout family (at least 4 different families across 8 sections)?
- [ ] **Bento has rhythm AND exact cell count** (N items → N cells, no empty cells in middle or at end)?
- [ ] **Long lists use the right UI component** (not default `<ul>` with `divide-y` for > 5 items - see Section 4.9 alternatives)?
- [ ] **Real images used** (gen-tool first, then Picsum-seed, then explicit placeholder slots) - NO div-based fake screenshots, NO hand-rolled decorative SVGs, NO pure-text minimalism?
- [ ] **No pills/labels overlaid on images** (no `Plate · Brand`, no `Field notes - journal`)?
- [ ] **No photo-credit captions as decoration** (`Field study no. 12 · Ines Caetano`)?
- [ ] **No version footers** (`v1.4.2`, `Build 0048`) on marketing pages?
- [ ] **No micro-meta-sentences** under eyebrows ("Each of these is a feature we ship today...")?
- [ ] **No decoration text strip at hero bottom** (`BRAND. MOTION. SPATIAL.`)?
- [ ] **No floating top-right sub-text** in section headings?
- [ ] **No scoring/progress bars with filled background tracks** as comparison visuals?
- [ ] **No locale / city-name / time / weather strips** unless brief is genuinely globally-distributed or place-focused?
- [ ] **No scroll cues** (`Scroll`, `↓ scroll`, `Scroll to explore`)?
- [ ] **No version labels in hero** (V0.6, BETA, INVITE-ONLY) unless the brief is a launch?
- [ ] **No section-numbering eyebrows** (`00 / INDEX`, `001 · Capabilities`, `06 · how it works`)?
- [ ] **No decorative dots** (zero by default, only for real semantic state)?
- [ ] **No `border-t` + `border-b` on every row** of long lists / spec tables?
- [ ] **Content density** sane: no 20-row data tables, no fake-precise specs without justification, ≤ 25-word sub-paragraphs by default?
- [ ] **Quotes ≤ 3 lines** of body, attribution clean (no em-dash)?
- [ ] **Motion claimed = motion shown**: if `MOTION_INTENSITY > 4`, page actually animates, not just claimed?
- [ ] **GSAP sticky-stack / horizontal-pan** implemented per Section 5.A / 5.B canonical skeleton (`start: "top top"`, `pin: true`, correct scrub)?
- [ ] **No `window.addEventListener('scroll')`** - using Motion `useScroll()` / ScrollTrigger / IntersectionObserver / CSS scroll-driven animations only?
- [ ] **Reduced motion** wrapped for everything `MOTION_INTENSITY > 3`?
- [ ] **Dark mode** tokens defined and tested in both modes?
- [ ] **Mobile collapse** explicit (`w-full`, `px-4`, `max-w-7xl mx-auto`) for high-variance layouts?
- [ ] **Viewport stability**: `min-h-[100dvh]`, never `h-screen`?
- [ ] **`useEffect` animations** have strict cleanup functions?
- [ ] **Empty / loading / error** states provided?
- [ ] **Cards omitted** in favor of spacing where possible?
- [ ] **Icons** from an allowed library only (Phosphor / HugeIcons / Radix / Tabler), no hand-rolled SVG paths?
- [ ] **Motion** isolated in client-leaf components with `'use client'` at the top, memoized?
- [ ] **No AI Tells** from Section 9 (Inter as default, AI-purple, three-equal cards, Jane Doe, Acme, "Quietly in use at")?
- [ ] **Core Web Vitals** plausibly hit (LCP < 2.5s, INP < 200ms, CLS < 0.1)?
- [ ] **One design system** per project (no Material + shadcn mixed)?

- [ ] **Contract header posted** (skills, scope, fidelity, asset budget, overrides)?
- [ ] **Rule tiers respected**: every aesthetic ban treated as DEFAULT, every override against a brand token or a user instruction logged in one line rather than applied silently?
- [ ] **Accessibility floor** clear on every HARD item: contrast measured (including text over imagery, noise, and glass), visible focus on every control, targets at 24px minimum and 44px for primary, keyboard order sane, reduced-motion path real, no critical text baked into an image, one h1 and no skipped levels, labels on every input, empty / loading / error states present?
- [ ] **G1 responsive gate** run (`npm run verify:screens`), or reported as DEFERRED with a reason?
- [ ] **G2 accessibility gate** run (`npm run verify:a11y`) with zero critical and zero serious, or reported as DEFERRED?
- [ ] **G3 performance gate** run on FINAL builds only (`npm run verify:lighthouse`), real numbers reported, or DEFERRED with a reason? No score claimed without a run?
- [ ] **Asset budget** declared before generating, and honored?
- [ ] **Scope** declared, and anything product-UI shaped routed out rather than built with these rules?
- [ ] **One style skill** at most, named in the header?

If a single checkbox cannot be honestly ticked, the page is not done. Fix it before delivering.

---

# APPENDICES - Real Source-Backed Reference Material

The sections below are vendored reference content. They give the agent real install commands, real canonical doc links, and real working starter snippets for each design system named in Section 2. Use them to ground decisions in production reality, not training-data fiction.

## 15. PERFORMANCE GATE (v3 - Measure, Do Not Assert)

> **Why this section exists.** The base skill has performance guardrails (Section 6) but never verifies them. Its own audit says, in effect, "I set up the inputs to good performance but I did not run the audit, so I am not claiming the numbers." That is the gap: the base skill *hopes* for performance and *asserts* it was careful, but never *measures*. v3 closes the loop. A page is not done until its performance is measured, and if it falls short, fixed and measured again. "We measure and guarantee" is something the base skill structurally does not do.

**Scope.** This gate runs on the FINAL build (the single page, or the variant the user picked in Section 1.6), not on drafts. Drafts skip it by design.

### 15.A The gate

After the production build, the page must clear a real Lighthouse run, not an assumed one:

- **Performance >= 90** (green tier). This is the bar. 89 is a fail.
- **Accessibility >= 95**, **Best Practices >= 95**, **SEO >= 95**. The base skill already tends to hit these; the gate makes them non-optional.

If any score is below its bar, the page is NOT done. Diagnose, fix, rebuild, re-measure. Report the before and after numbers.

### 15.B How to measure honestly

1. **Production build only.** `next build && next start` (or the framework equivalent). Never measure a dev server; dev numbers are meaningless and always lower.
2. **Cold, uncontaminated run.** Note that browser extensions and existing IndexedDB/storage depress the score. State the measurement conditions with the number so the result is reproducible. If Lighthouse cannot be run in the current environment, say so explicitly and do NOT claim a score; list the deferred verification instead (this is the one honest exception, and it must be stated, not hidden).
3. **Report the real categories:** Performance, Accessibility, Best Practices, SEO, plus the Core Web Vitals behind Performance (LCP, CLS, TBT). A bare "looks fast" is not a measurement.

### 15.C Draft vs final fidelity (cost control)

The gate is expensive, so it is paired with a fidelity switch that also serves multi-variant mode (Section 1.6):

- **DRAFT fidelity:** real structure and layout, Picsum images, no production build, no Lighthouse, no full mechanical Pre-Flight. Use for exploration and for the first pass of variant sets. Fast and cheap.
- **FINAL fidelity:** full Pre-Flight (Section 14) plus this Performance Gate. Use once, on the chosen direction.

Default to DRAFT while exploring and FINAL when the user commits. Always say which fidelity a given output is, so a draft is never mistaken for a guaranteed page.

### 15.D When the gate fails: what to actually fix

Do not flail. The usual culprits behind a sub-90 Performance score, in priority order:

- **LCP image** not prioritized, not sized, or too large. Set priority on the hero image, serve correct dimensions, use a modern format.
- **Layout shift (CLS)** from images without reserved aspect-ratio, or from webfont swap. Reserve space; use `font-display` sensibly.
- **Total Blocking Time (TBT)** from shipping too much JavaScript, or from motion libraries loaded eagerly. Keep motion in client leaves, lazy-load below-the-fold interactivity, prefer CSS scroll-driven animation over JS where possible (this reinforces Section 6).
- **Render-blocking** resources. Defer what is not needed for first paint.

Fix the specific failing metric, rebuild, re-measure. Report "Performance 84 -> 91 after prioritizing the hero image and reserving image aspect ratios" so the fix is legible and the gate is provably passed.


## Appendix A - Install Commands per Design System

**Loaded on demand.** Copy-paste install commands for each supported design system live in `reference/appendix-install-commands.md`. Read it only when Section 2.A tells you to install a real design system.

## Appendix B - Canonical Sources

**Loaded on demand.** The list of canonical sources to read before reinventing a pattern lives in `reference/appendix-canonical-sources.md`.

## Appendix C - Apple Liquid Glass

**Loaded on demand.** The honest web approximation of Apple Liquid Glass lives in `reference/appendix-liquid-glass.md`. Read it only if the brief explicitly asks for that aesthetic.

