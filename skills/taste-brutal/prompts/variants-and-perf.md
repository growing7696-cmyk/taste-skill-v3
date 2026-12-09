# Multi-variant + performance-gated prompt (v3 exclusive)

This prompt uses the two things the base skill cannot do: three directions from one brief (Section 1.6) and a measured performance guarantee on the chosen one (Section 15). Paste after taste-brutal is loaded.

In the look-and-fix step, loud and raw is the brief, not a defect. What counts as AI-generated here is the stock brutalist kit any model ships: black boxes, one fluorescent, a hard offset shadow on every card, and nothing from this product in it.

Three variants built from a thin brief tend to be three versions of the same average page in different colors. The brief asks for real material so every variant has something specific to build with, and the agent compares screenshots, not only tables, to prove the three really differ.

## Prompt

```
I have loaded taste-brutal (design-taste-brutalist) as my only source of design rules.

MODE: variants (3)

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
  - <site or product>: <the one thing>
  - <site or product>: <the one thing>
- Signature moment: <one interaction or visual only this page could have, or "each variant proposes its own">
- Vibe words: <2 to 4 concrete adjectives>
- Avoid: <slop patterns to not default to>

Step 1. One Design Read and one set of dials for the brief. Stop.

Step 2 (after my OK). Post THREE Layout Casts (Variant A/B/C), each with a different layout seed and a different hero paradigm, as one comparison table. No two variants share a hero family; each differs on at least two axes (hero, structural spine, dial posture). Stop.

Step 3 (after my OK). Build all three at DRAFT fidelity (real structure and layout, the real material above, no production build, no full audit). Any stock or Picsum placeholder is listed as a placeholder. Then:
- Render each variant at 1280 and 390 and open the screenshots side by side. If two variants look alike at a glance, say so and rework one before going on (Section 1.6.D).
- Run one quick look-and-fix round per variant (Section 13.5): the three spots that look most AI-generated, fixed.
- Post the Section 1.6.C comparison table (hero / spine / dial posture / best-for / trade-off) with the screenshot paths for each variant, and a one-paragraph recommendation. Stop.

Step 4 (after I pick one). Take the chosen variant to FINAL fidelity:
- Full look and fix (Section 13.5): up to two rounds at 1280 and 390, each round reported.
- Full Pre-Flight Check (Section 14), every box Pass or Fail.
- Performance Gate (Section 15): production build, run Lighthouse, report real Performance / A11y / Best Practices / SEO plus LCP / CLS / TBT. If Performance < 90 or any of A11y/BP/SEO < 95, fix the specific failing metric, rebuild, re-measure, and report the before to after numbers. If Lighthouse cannot run here, say so explicitly and list the deferred checks rather than claiming a score.

Any Fail blocks completion.
```

## Notes

- The draft-first flow is deliberate: building three full pages with full audits is expensive, so the variants are cheap drafts and only the winner pays for the gate.
- Drafts still get one look-and-fix round. A cheap draft is fine; a draft you choose from without having seen it is not, because the screenshots are what you are choosing between.
- The recommendation in Step 3 is a suggestion. You choose in Step 4.
- The performance numbers in Step 4 are measured, not asserted. That is the whole point of the gate: a green-tier score you can trust, or an explicit statement that it was not measured.
