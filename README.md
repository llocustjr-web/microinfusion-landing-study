# Micro-Infusion Landing Page — Structural Study

A from-scratch recreation of the **structure** of an affiliate advertorial
landing page, built to study how such pages are assembled. The reference was
a Funnelish-built promo page for a micro-infusion skincare system, reached
through an affiliate link on 2026-12-04.

**What this is:** the same section architecture, order, and mechanics,
rebuilt with original placeholder copy, a fictional placeholder brand
("Veluna"), CSS gradient blocks in place of photos, and no copied assets.

**What this is not:** a copy of the original page. None of its text,
testimonials, images, logos, prices, or branding are reproduced here.

## Section inventory (in page order)

1. Sticky sale banner (seasonal sale, % off, free shipping)
2. Logo + horizontally scrolling image gallery strip
3. Star-rating bar (score + user count)
4. Hero headline, subhead, 2×2 benefit grid, risk-free guarantee line
5. "How it works, in brief" explainer (usage cadence, pain, areas, kit, shipping)
6. Review cards (3-up; on the original this row repeats as a carousel
   and returns in full later — noted on the page)
7. "Professional technology" framing + 4 percentage stat blocks
8. Dual-action system: Step 1 micro-channels, Step 2 serum delivery
9. Results timeline: first 24 hours / 1–2 weeks / 2–8 weeks, each with
   a 4-item checkmark list and a supporting quote on the original
10. Advantage list (5 checkmarks) + serum technology (dosage / absorption / waste)
11. Ingredients grid (6 cards)
12. Three-step usage: Prepare / Infuse / Glow + stock line
13. Pricing packages: 4 tiers with anchor strikethrough pricing,
    "Save" deltas, one tier flagged MOST POPULAR, guarantee under each
14. Zero-risk guarantee block + 3 trust badges
15. Do's and Don'ts (two columns)
16. FAQ accordion (7 questions here; ~10 on the original)
17. Countdown timer + final CTA + low-stock line (repeated twice on the original)
18. Footer: policy links, copyright

## Mechanics reproduced

- Live countdown timer (JavaScript, counts to end of day)
- FAQ accordion (native `<details>` elements)
- Sticky top banner, anchor-priced tier cards, anchor-link CTA buttons

## Reference

- Reference page (base URL, tracking parameters removed):
  https://about.try-glamory.com/s/gu/microinfusion-promo-2
- Platform identified from asset hosts: Funnelish (img.funnelish.com),
  with review videos on a Shopify CDN.
