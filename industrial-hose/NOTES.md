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
