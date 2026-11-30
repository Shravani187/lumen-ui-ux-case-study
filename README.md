# Lumen Skin — Skincare Product Page & One-Page Checkout

![Lumen Skin cover](social-preview-1280x640.png)

**A personal, AI-assisted UI/UX concept project** for a fictional direct-to-consumer skincare brand. It covers a responsive product page, a two-step skin quiz, a cart drawer and a one-page guest checkout.

> **Transparency:** this repository documents a design concept, not production software. Lumen Skin is a fictional brand. Research is simulated (desk research, a heuristic review and assumption-based proto-personas). There are no real users, clients or performance metrics. All product names, prices, ratings and order details in the screens are sample data.

[**Figma file**](https://www.figma.com/design/SOq11CYcL7itWGlXIbqsCr) · [**Prototype — mobile**](https://www.figma.com/proto/SOq11CYcL7itWGlXIbqsCr?node-id=1-730&starting-point-node-id=1%3A730) · [**Prototype — desktop**](https://www.figma.com/proto/SOq11CYcL7itWGlXIbqsCr?node-id=1-400&starting-point-node-id=1%3A400) · [**Full case study**](CASE-STUDY.md)

---

## At a glance
| | |
|---|---|
| Role | Designer — AI-assisted concept |
| Platforms | Responsive web: 1440 · 768 · 390 |
| Tools | Figma (Variables, Auto Layout, components, prototyping) and AI assistants |
| Output | 9 high-fidelity screens · 8 components (22 variants) + 18 icons · 47 variables · 2 prototype flows |

## The problem (assumed, from desk research)
Shoppers can't easily tell whether a skincare product suits their skin, sizes are hard to compare, and shipping or tax often appears only at the last step. Forced accounts and long checkouts add friction.

## The concept
**Product page.** One buy box holds skin-type copy, per-ml pricing on each size, the quantity next to the main action, trust facts and a quiz entry. The same components re-flow from 1440 to 768 to 390, and on mobile the add-to-bag bar stays fixed.

![Product page](assets/02-product-page.png)
![Responsive](assets/03-responsive.png)

**Mobile flow.** Product → skin quiz (2 steps) → cart drawer → one-page checkout → confirmation.

![Mobile flow](assets/04-mobile-flow.png)

**Checkout.** Express wallets first, then contact, delivery and payment on one page. Guest checkout is the default, errors appear inline, and the total is tax-inclusive and matches the pay button.

![Checkout](assets/05-checkout-desktop.png)

## Design system
- **Variables:** primitive colours aliased into 19 semantic roles, plus spacing and radius tokens
- **Type:** 11 text styles (Fraunces display, Inter UI)
- **Components:** variant-based, with text, boolean and instance-swap properties
- **Binding:** fills, strokes and radii are bound to variables

![Design system](assets/06-design-system.png)

## UX audit → design decisions
| Friction (common pattern) | Design response |
|---|---|
| Unclear fit | Skin-type copy + 2-question quiz entry |
| Surprise costs | Free-shipping threshold, bag progress, tax-inclusive total |
| Size / value confusion | Price per ml on each size |
| Forced accounts | Guest by default; account offered after the order |
| Long checkout | One page, three numbered sections, express wallets |
| Vague errors | Inline, specific messages in text and colour |
| Buried mobile CTA | Sticky add-to-bag bar |
| Noisy upsells | One routine upsell with a stated saving |

## Accessibility
- **Targets:** 44 px or taller
- **Labels and errors:** persistent labels; errors written out, not shown by colour alone
- **Focus:** a 2 px focus ring
- **Contrast:** text colours checked against WCAG AA (tertiary grey darkened to about 5.2:1)

## Next step
Moderated usability testing with 5–6 online skincare shoppers. Nothing has been tested with users yet.

---
Designed by **Shravani Kadam** · personal concept project · 2026
