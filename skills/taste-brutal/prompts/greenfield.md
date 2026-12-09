# Greenfield prompt (new build)

Paste this into a Claude Code / Cursor / Codex session after taste-brutal is loaded. Fill the brief, then run it. The prompt forces the v3 Layout Cast step so structure does not collapse to the same defaults, and ends with a look-and-fix loop on the rendered page.

In the look-and-fix step, loud and raw is the brief, not a defect. What counts as AI-generated here is the stock brutalist kit any model ships: black boxes, one fluorescent, a hard offset shadow on every card, and nothing from this product in it.

The brief matters more than the rules. The skill decides how to build; it cannot invent what only you know. A page built from a thin brief gets filled with averages, and averages are what reads as AI-made. Spend your time on **Real material**, **References**, and **Signature moment**.

## Blank prompt (fill the brief)

```
I have loaded taste-brutal (design-taste-brutalist) as my only source of design rules.

Brief:
- Page kind: <landing / portfolio / marketing>
- Brutal mode: <neo / industrial> (reference/modes.md)
- Product: <name and one-line description>
- Audience: <who reads this, and what they must believe or do after reading>
- Real material (the skill cannot invent this):
  - Facts only this product can claim: <3 concrete facts, numbers, or capabilities>
  - Assets: <paths or URLs to real photos, screenshots, logo, video, or "none, generate them">
  - Voice: <one sentence the brand would really say, or a link to existing copy>
- References (2 or 3, and the one thing to take from each, not "the vibe"):
  - <site or product>: <the one thing, e.g. "the hero's type scale">
  - <site or product>: <the one thing, e.g. "how sections hand off on scroll">
- Signature moment: <one interaction or visual only this page could have, or "propose three and let me pick">
- Vibe words: <2 to 4 concrete adjectives, e.g. "loud, raw, high-contrast">
- Avoid: <slop patterns this build should NOT default to>

Step 1. Design read: state it in one sentence, then the three dial values with one-line reasoning each. Stop.

Step 2 (after my OK). LAYOUT CAST (Section 1.5). Post, in writing, before any code:
- Layout seed: <derive from the product name>
- Hero paradigm: <one of the 6 in 1.5.B, and NOT the one you used last build>
- Section cast table: every section with its layout family. No family used twice. At least 5 distinct families for an 8-section page. At least 2 families from the structural-variety tier (1.5.C). At most 2 image+text splits.
- Where the signature moment lives in the cast.
Stop.

Step 3 (after my OK). Ship a single Next.js page built exactly to the cast, from the real material above. Generate an image only where no real asset exists; any stock or Picsum placeholder is listed as a placeholder in the handoff. Lock one theme for the whole page.

Step 4. Look and fix (Section 13.5). Render the page, open screenshots at 1280 and 390, list the three spots that look most AI-generated with a fix for each, fix them, and look again. Two rounds at most. Report what each round found.

Step 5. Run in writing:
- Layout Cast audit (list each section's family, confirm no duplicates, confirm the structural-variety floor)
- Hero paradigm audit (which paradigm, why it differs from a default split)
- Em-dash audit (zero U+2014 and U+2013 anywhere)
- Pre-Flight Check (Section 14, every box Pass or Fail with one-line justification)

Any Fail blocks completion.
```

## Filled example (portfolio)

```
I have loaded taste-brutal (design-taste-brutalist) as my only source of design rules.

Brief:
- Page kind: portfolio
- Brutal mode: industrial
- Product: Mara Vieno, independent motion designer, 6 years, works with music labels and indie games
- Audience: creative directors and studio hiring leads who scan fast and judge on craft. After reading they should book a call for a title sequence or a music video
- Real material:
  - Facts only she can claim: 40+ music videos and title sequences since 2019; motion for 4 indie games shipped on Steam; delivers web loops under 2 MB
  - Assets: /assets/reels/*.mp4 (8 clips, 6 to 12 s each), /assets/stills/*.jpg (20 frames). No logo: her name set in type is the mark
  - Voice: "Motion for records and games. Short loops, long nights."
- References:
  - Aristide Benoist: oversized project titles that double as navigation
  - Cuberto case studies: how a case study opens out of its grid thumbnail
- Signature moment: project titles scrub the matching reel as you hover or scroll past them
- Vibe words: kinetic, confident, dark, precise
- Avoid: centered hero over a gradient, three equal project cards in a row, an eyebrow above every section, agency locale/time strips

Step 1. Design read: state it in one sentence, then the three dial values with one-line reasoning each. Stop.

Step 2 (after my OK). LAYOUT CAST (Section 1.5). Post, in writing, before any code:
- Layout seed: derive from "Mara Vieno"
- Hero paradigm: one of the 6 in 1.5.B, and NOT a default Asymmetric Split unless you justify it
- Section cast table: every section with its layout family. No family used twice. At least 5 distinct families. At least 2 from the structural-variety tier. At most 2 image+text splits.
- Where the title-scrub moment lives in the cast.
Stop.

Step 3 (after my OK). Ship a single Next.js page built exactly to the cast, using the reels and stills above. One dark theme, locked.

Step 4. Look and fix (Section 13.5): screenshots at 1280 and 390, the three most AI-looking spots fixed, two rounds at most, each round reported.

Step 5. Run in writing: Layout Cast audit, Hero paradigm audit, Em-dash audit, Pre-Flight Check (Section 14). Any Fail blocks completion.
```

## Why the two-stop structure

The cast is posted and approved BEFORE any markup exists. That is the whole point of v3: if the agent free-forms the sections and only checks for repetition afterward, it has already reached for its safe defaults. Reviewing the cast at Step 2 is your cheapest chance to push for variety. If the cast looks safe (split hero, bento, zigzag, logo wall, CTA), say so and ask for a reroll of the seed or a different hero paradigm before it writes a single line.

## Why real material and the look-and-fix step

Most of what reads as AI-made is not layout. It is copy any competitor could print, images unrelated to the product, and spacing nobody looked at. Real material closes the first two; only you have it. Step 4 closes the third: a written checklist cannot see pixels, so the agent has to render the page and look before it is allowed to grade itself.
