# Redesign prompt (existing site)

Paste this after taste-brutal is loaded. The agent audits first, declares the mode, casts against the existing structure (not from scratch), implements without silently breaking URLs or brand, then looks at the rendered result before and after.

In the look-and-fix step, loud and raw is the brief, not a defect. What counts as AI-generated here is the stock brutalist kit any model ships: black boxes, one fluorescent, a hard offset shadow on every card, and nothing from this product in it.

A redesign drifts toward generic in a way a greenfield build does not: the old site's character gets sanded off along with its problems. The brief names what makes the brand recognizable today and the real material to build with, so the agent has something better than averages to reach for.

## Blank prompt (fill the brief)

```
I have loaded taste-brutal (design-taste-brutalist) as my only source of design rules.

Brief:
- Site: <URL or repo path>
- Mode: <preserve brand / overhaul / unsure>
- Brutal mode: <neo / industrial> (reference/modes.md)
- Audience: <who reads this>
- What works today: <2 to 3 specifics to keep>
- What is broken today: <2 to 3 specifics to fix>
- SEO constraint: <routes, headings, or anchors that must not change>
- Recognizable today: <the one trait a regular visitor would miss if it vanished, e.g. "the hand-drawn product labels">
- Real material:
  - Facts only this product can claim: <3 concrete facts, numbers, or capabilities, or "use the ones on the current site">
  - Assets: <real photos, screenshots, video worth keeping or adding, or "only what the site has">
  - Voice: <one sentence of current copy that sounds right, or one that sounds wrong>
- References (2 or 3, and the one thing to take from each, not "the vibe"):
  - <site or product>: <the one thing>

Step 1. Run the Section 11.B audit:
- Brand tokens in use (primary, accent, type stack, radii)
- Information architecture (page tree, nav, conversion paths)
- Patterns to preserve, patterns to retire
- Inferred dials of the current site (DESIGN_VARIANCE, MOTION_INTENSITY, VISUAL_DENSITY)
- Current layout inventory: list the layout family of every existing section, and flag repeats
- SEO baseline (ranking pages, titles, anchors)
- Before screenshots: render the current site at 1280 and 390 and open them. List the three spots that look most templated or AI-generated today, and the parts that carry the brand's character
Post the audit in writing. Stop.

Step 2 (after my OK). Declare the mode. Then LAYOUT CAST against the audited structure (Section 1.5.E), not from scratch:
- Preserve mode: keep the existing hero paradigm and section order, use the cast to retire repeated families and introduce at most one structural-variety family
- Overhaul mode: cast fresh as greenfield, but keep IA, slugs, nav labels
Post the cast and the modernisation levers (Section 11.D) you will apply, in priority order. Stop.

Step 3 (after my OK). Implement. Keep URL structure, primary nav labels, form field names, brand logo, and legal copy unchanged unless I explicitly approve a change.

Step 4. Look and fix (Section 13.5). Render the new page at 1280 and 390 and open the screenshots next to the before screenshots from Step 1. List the three spots that look most AI-generated, and check that the trait under "Recognizable today" survived. Fix them, look again, two rounds at most, each round reported. Fixes stay inside the preservation rules in Step 3.

Step 5. Run in writing:
- Layout Cast audit (families before vs after, confirm repeats retired)
- Em-dash audit
- Pre-Flight Check (Section 14)
- Preservation audit: list every URL, nav label, form field, anchor changed. Empty unless I approved.
- Brand fidelity audit: brand accent, type stack, logo treatment survived.

Any Fail blocks completion.
```

## Note on redesigns

The before and after screenshots are the cheapest check that the redesign improved the site instead of making it look like every other site. If the after-state could belong to a competitor and the before-state could not, the redesign removed the brand along with the problems; fix that before anything else.

v3 casting behaves differently on a redesign than on a greenfield build. In Preserve mode the cast is a scalpel: it retires the families that repeat and adds at most one structural-variety section, so the page is modernized without being silently rebuilt. In Overhaul mode it casts fresh, but the preservation rules in Section 11.F (URLs, nav labels, form fields, logo, legal copy) still hold. If the audit shows the current site already has healthy layout variety, do not add structural-variety families just to hit a number; the floor is for pages that are too uniform, not a quota to force onto pages that are already fine.
