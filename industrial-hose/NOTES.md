# Industrial Hose Landing Page - Notes

## Round 1 (2026-07-20)

**Changed:** `modules/module-01-hero.html` (Hero with video background)

- Fonts: added explicit `"din-2014", "DIN 2014", "DIN Next", "Helvetica Neue", Helvetica, Arial, sans-serif` stack to every text element (eyebrow, h1, both subheadline paragraphs, both CTA buttons) instead of relying on inheritance.
- Colors: replaced off-brand teal `#007680` with brand primary teal `#007b85`, and off-brand hover `#005f68` with brand teal hover `#005662`. Replaced banned gold `#fdb81e` on the eyebrow with brand teal `#007b85`.
- Weights: bumped eyebrow from `font-weight: 600` to `700` (kit only ships 400/700).
- Buttons:
  - "Talk to an Expert" (primary): fill/border now `#007b85`, border-radius `4px` -> `6px`, transition `0.3s` -> `0.25s`, resting drop shadow removed, hover now adds the brand glow `0 6px 20px rgba(0, 123, 133, 0.50)` and updates fill + border together; mouseout restores all of it.
  - "Find a Hose Shop Near You" (hero secondary): converted from transparent/white-outline to the spec'd hero-secondary style (white fill, teal text, white border), hover inverts to teal fill/white text/teal border with the same glow; mouseout restores fill, text color, border, and shadow together.
- No copy, layout, animation, or script changes.

## Round 2 (2026-07-20)

**Changed:** `modules/module-04-stocked-brands.html` (Stocked Brands You Know)

- Fonts: added explicit `din-2014` stack to the eyebrow, heading, and body paragraph.
- Colors: replaced off-brand teal `#007680` with brand primary teal `#007b85` on the eyebrow; replaced off-brand navy `#1b0f3a` on the h2 with black `#000000` (headings on light/white sections are always black); replaced non-palette gray `#666666` on the body paragraph with the approved ramp gray `#757575` (600).
- Weight: bumped eyebrow from `font-weight: 600` to `700`.
- Sizing: h2 changed from a fixed `40px` to the template-standard responsive `clamp(1.75rem, 4vw, 2.5rem)` (2.5rem = 40px, so desktop size is unchanged; it now scales down on smaller viewports).
- Brand logo cards, links, and grid layout untouched.

## Round 3 (2026-07-20)

**Changed:** `modules/module-02-conditions.html` (Built for the Conditions You Work In)

- Fonts: added explicit `din-2014` stack to the eyebrow, h2, h3, and both body paragraphs.
- Colors: off-brand teal `#007680` eyebrow -> `#007b85`; off-brand navy `#1b0f3a` on both the h2 and h3 -> `#000000` (headings on white sections are black); non-palette gray `#666666` (18px lead paragraph) -> approved ramp gray `#757575` (600); non-palette gray `#555555` (16px supporting paragraph) -> approved ramp gray `#616161` (700).
- Weights: eyebrow bumped `600` -> `700`; h3 dropped from `font-weight: 800` (unsupported by the Typekit kit, was rendering in Helvetica) to `700`.
- Sizing: h2 changed from fixed `40px` to responsive `clamp(1.75rem, 4vw, 2.5rem)` (2.5rem = 40px, desktop size unchanged). h3 left at fixed `22px` since it doesn't correspond to a template clamp endpoint.
- Applications list, image gallery, and layout untouched.

## Round 4 (2026-07-20)

**Changed:** `modules/module-03-hose-types.html` (Explore Industrial Hose Types)

- This module ships with no inline styles at all (everything driven by classes: `.eyebrow`, `.lead`, `h2`/`h3`, `.aih-type-card`, `.aih-type-card--navy`, `.aih-type-card-desc`, `.aih-type-card-sublabel`, `.aih-type-card-list`) whose real definitions live in HEAD.html, which was not provided. Per direction, applied the style handout's rules directly as inline overrides so the module is correct regardless of what HEAD.html currently has (inline always wins the cascade):
  - Section header: `.eyebrow` set to the standard teal `#007b85` / 700 / uppercase pattern used on every other module; `h2` set to black `#000000` / 700 / responsive `clamp(1.75rem, 4vw, 2.5rem)`; `.lead` set to approved gray `#757575`, matching modules 2 and 4.
  - Card `h3` titles: black `#000000` on the three default (light) cards, white `#ffffff` on the two `.aih-type-card--navy` cards (Fluid Transfer, High Temperature), since navy is never a text color on light backgrounds and headings on dark sections must be white.
  - Card description paragraphs: approved gray `#616161` on light cards, `rgba(255,255,255,0.88)` on navy cards (same alpha as the hero's secondary paragraph).
  - "Common Types" sublabels: teal `#007b85` on every card (readable against both light and navy card backgrounds).
  - Card bullet lists: black `#000000` text on light cards, white `#ffffff` on navy cards.
  - `font-family` forced to the `din-2014` stack and `font-weight` capped at `700` on every text element above, since the kit has no 800/900 weight.
- Only font-family, font-weight, and color were added inline; existing font-size, margin, and layout spacing were left to the CSS classes, so no layout/sizing changed.
- **Follow-up needed:** please share HEAD.html so these class definitions can be checked/cleaned up directly instead of relying on inline overrides — there may be redundant or conflicting rules there now that every text element also carries an inline override.

## Round 5 (2026-07-20)

**Changed:** `modules/module-03-hose-types.html` (Explore Industrial Hose Types)

- Removed the `.aih-type-card-icon` emoji divs (💨 💧 🧼 🔥 ⛏️) from all five cards, per request.
- Fixed the "Common Types" sublabel color on the two navy cards (Fluid Transfer, High Temperature): the previous teal `#007b85` on the `#1E2F5C` navy card background comes out to roughly 2.6:1 contrast, well under the 4.5:1 minimum for legible text, so it read as muddy/low-contrast. Changed to white `#ffffff` on those two cards only, matching the already-white h3 and list text on the same navy background. Teal `#007b85` is kept for the sublabel on the three light cards, where it has good contrast.

## Round 6 (2026-07-20)

**Changed:** `modules/module-03-hose-types.html` (Explore Industrial Hose Types)

- Correction to Round 4/5: the `.aih-type-card--navy` cards (Fluid Transfer, High Temperature) do not actually render a navy card background, so the white h3/description/sublabel/list text applied on the assumption of a dark card background was wrong. Reverted those two cards to the same treatment as the three light cards: h3 black `#000000`, description gray `#616161`, sublabel teal `#007b85`, list black `#000000`. All five cards are now styled identically.

## Round 7 (2026-07-20)

**Changed:** `modules/module-05-matched-fabrication.html` (Matched to Your Application + Fabrication and Support)

- Removed the `.aih-info-card-icon` emoji divs (🎯 🔧) from both cards, per request.
- Fonts: added explicit `din-2014` stack to the eyebrow, h2, lead paragraph, both card `h3` titles, both `.intro`/`.closer` paragraphs, and both bullet lists (the card h3/intro/list/closer elements had no inline styling at all, same situation as module 3's cards, so the guide's rules were applied directly as inline overrides).
- Colors: off-brand teal `#007680` eyebrow -> `#007b85`; off-brand navy `#1b0f3a` on the h2 -> `#000000` (headings on white sections are black); non-palette gray `#666` on the lead paragraph -> approved ramp gray `#757575`. Card h3 titles set to black `#000000` (no navy/dark variant class on `.aih-info-card`, so no dark-background guesswork this time); intro/closer paragraphs and list items set to approved grays/black to match the card pattern used in module 3.
- Weights: eyebrow bumped `600` -> `700`; h2 dropped from `font-weight: 800` (unsupported by the Typekit kit) to `700`; both card h3 titles capped at `700`.
- Sizing: h2 changed from fixed `40px` to responsive `clamp(1.75rem, 4vw, 2.5rem)` (2.5rem = 40px, desktop size unchanged).
- Image, overlay badge ("500+ Hose Shop Locations"), and layout untouched.

## Round 8 (2026-07-20)

**Changed:** `modules/module-07-video-carousel.html` (Video Carousel)

- Marked "reused from parent page." Only one inline style existed in the whole module: the h2's inner span hardcoded off-brand navy `#1b0f3a`. Changed to black `#000000` (headings on light sections are black, and `#1b0f3a` is an explicitly banned legacy value) and added the `din-2014` font-family stack to that same span.
- Left the subtitle, video card titles/descriptions/categories, carousel nav buttons, and scroll indicator untouched — no inline styles or banned values present, and this is a reused functional component (same caution as the module-06 map/directory: no guessing at colors for a component that already works elsewhere).
- **Unrelated bug fixed while in the file:** all five YouTube iframe `src` attributes contained stray Markdown link syntax (e.g. `src="//[www.youtube.com/embed/opcOGwCZWcQ](https://www.youtube.com/embed/opcOGwCZWcQ)"`), which is invalid and would have broken every video embed. Cleaned up to plain URLs (`//www.youtube.com/embed/opcOGwCZWcQ`). Flagging this since it's outside the font/color/button scope of this task.

**Pending:** Module 6 (interactive map with tabs) was not yet completed — need to revisit and push it.
