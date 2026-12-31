# Siren homepage redesign

A single-page redesign proposal for [sirenaffiliates.com](https://www.sirenaffiliates.com), affiliate and partner management software by Novatorius (founder Alex Standiford).

Live preview: https://siren-affiliates.vercel.app

![Preview](og/og-preview.gif)

## Concept

Siren's headline promises you'll know who to pay, how much and why. The current page never shows it. Here the answer is the hero: one sale comes in, three partners helped, and each one lights up by what they earned. Pick a different rule and the money moves.

The jellyfish are Siren's own artwork, promoted from faint decoration to the main character. One color rule holds the page together: mint light means earned money.

## Brand read

- **Who it's for:** store owners, course creators, SaaS teams and RevOps leads who reward several kinds of partners and can't explain the totals.
- **Voice:** direct and a little blunt ("Most Affiliate Programs Suck"), backed by real math.
- **Proud of:** stacking programs on one sale, five ways to split credit, never taking a cut, founder-level support.
- **Positioning:** the one that shows its math. Peers lead with a split hero and a dashboard screenshot.
- **Brand tier: Keep.** Real logo, navy, mint, coral pink and DM Sans carry over. Text weight goes from 200 to 400 and up, and pink buttons use navy text to pass contrast.

## Composition

Panorama stack (headline over a wide scene, rule picker docked below), then a path that follows a sale: split, stack, click to payout, programs, screens, price. Chosen over a full-bleed split hero and a typographic index because it answers the headline on the first screen.

## Audit summary (checked Dec 31, 2026)

1. The homepage claims "50+ integrations." The Integrations page lists 27 entries, including catch-alls like "anything with an API."
2. The strongest proof (five credit splits, stacking, live dollar math) is only on the Features page.
3. "Never takes a cut" appears only in the Pricing page FAQ.
4. The homepage says "two ways to run it." Pricing sells three editions. No prices on the homepage.
5. About 150 homepage text elements use font weight 200, many at 12 to 16px.
6. White on the pink button (#F6287C) is 3.8:1. The minimum for that size is 4.5:1.
7. Structured data still describes a WordPress-only plugin founded in 2024. The media kit says August 2023, and Cloud isn't mentioned.
8. The phone homepage is about 12,600px long.
9. The hero dashboard is a 1,023px image, so it looks soft on high-density screens.

## Content notes

- Every number comes from Siren's Features and Pricing pages. Maya, Devon and Priya are Siren's own demo names.
- The founder section is assembled from lines on Siren's Partner First Approach page. Alex should approve the wording.
- Two review quotes are shortened. None are reworded.
- Buttons and links go to the existing live pages.

## Before launch

- Export the artwork and product screens from Siren's masters. The files in `img/` were captured from the live site.
- Confirm plan prices, what Full-Service includes, the integration list and the 5.0 WordPress.org rating.
- Replace `https://siren-affiliates.vercel.app` with the real domain in `index.html`.

## Social preview and metadata

`og/og-video.mp4` (1200x630, 60 fps, 8 seconds) and `og/og-image.jpg` are rendered from `og/og-video.html`. JSON-LD covers the organization, software, video and FAQ.

## Checks

- axe-core (WCAG 2.2 AA and best practices): no page violations at 1440px. At 390px one target-size flag, caused by the fixed tab bar overlapping a footer link mid-scroll.
- No horizontal overflow at 1440, 390 and 360px. No measured layout shift.
- Works with reduced motion, keyboard and no JavaScript.

## Pattern references

ClickUp and Teak (interactive calculators), Retool and Lightdash (hosted vs. self-hosted pricing). Structure only.
