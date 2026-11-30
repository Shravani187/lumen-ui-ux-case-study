# Lumen Skin — product page & checkout redesign (UI/UX case study)

**Designer:** Shravani Kadam · **Type:** personal, AI-assisted concept · **Brand:** fictional · **Tool:** Figma

> **Transparency.** Lumen Skin is a fictional brand. This is a self-initiated concept made with AI assistance (research synthesis, copy drafts and parts of the Figma build); design direction and decisions are mine. Research is simulated, and every product name, price, rating and order detail is sample data. No results or metrics are claimed.

## Overview
A responsive redesign of a direct-to-consumer skincare product page, a two-step skin quiz, a cart drawer and a one-page guest checkout.

**Goal:** help shoppers decide whether a product suits their skin, show the full cost early, and get to a paid order without surprises.

**Scope:** product page at 1440 / 768 / 390 px, a two-step skin quiz, cart drawer, mobile and desktop checkout, order confirmation, and a design system and clickable prototype.

## 01 · UX audit (desk research)
This is a heuristic review of patterns seen across public beauty storefronts and published e-commerce UX guidance. It is not an audit of one real website, and no frequencies are claimed.

| # | Friction | Design response |
|---|---|---|
| 1 | Unclear fit: shoppers can't tell if a product suits their skin | Skin-type copy in the hero and a quiz entry on the page |
| 2 | Surprise costs: shipping and tax appear at the last step | Free-shipping threshold in the top bar, progress in the bag, a tax-inclusive total |
| 3 | Size and value confusion: no price per ml | Each size shows its price per ml, with the better value marked |
| 4 | Forced accounts | Guest checkout by default; an optional account is offered after the order |
| 5 | Long, multi-page checkout | One page, three numbered sections, express wallets first |
| 6 | Vague errors | Inline, specific errors, shown in text as well as colour |
| 7 | Mobile add-to-bag scrolls out of reach | A sticky add bar with the price |
| 8 | Noisy upsells | One relevant routine upsell with a stated saving |

## 02 · Simulated research — proto-personas (assumptions, not findings)
These personas come from desk research only. No interviews were conducted.

**The cautious switcher** has dry, reactive skin and has been burned by products that stung. They shop on a phone in short sessions.
- *Needs:* to know a product suits their skin before paying, and an easy return if it doesn't.
- *Hypothesis:* skin-type guidance and a short quiz reduce leaving to research elsewhere.

**The routine re-orderer** knows what works and wants to restock a full routine quickly, often on a laptop.
- *Needs:* the full cost upfront, no forced account, and a fast checkout.
- *Hypothesis:* tax-inclusive totals, guest checkout and express wallets reduce drop-off at payment.

## 03 · Key design decisions
- **Product page.** One clear buy box holds:
  - skin-type copy and per-ml pricing on each size
  - the quantity control next to the main action
  - trust facts (free shipping over $50, fragrance-free, 30-day returns)
  - a quiz entry for unsure shoppers

  On mobile, the add-to-bag bar stays fixed at the bottom. Tablet and desktop re-flow the same components.
- **Skin quiz.** Two questions, one per screen, with full-width option cards, a progress bar and a skip option.
- **Cart drawer.** Opens over the page and shows free-shipping progress, editable quantities, and one routine upsell (the 3-product set at 15% off, $79.90).
- **Checkout.** A single page:
  - express wallets first
  - then contact, delivery and payment in three numbered sections
  - guest checkout by default, with inline validation (the ZIP error example)
  - delivery speed shown as large radio cards
  - a tax-inclusive total that matches the pay button
- **Confirmation.** Restates delivery time and the order, and offers an optional account, never a required one.

## 04 · Design system
- **Variables:** 47 in total (16 primitives, 19 semantic colour roles, 12 spacing and radius tokens)
- **Text styles:** 11, with Fraunces for display and Inter for UI
- **Effect styles:** 2 elevation styles
- **Components:** 8 with 22 variants (Button, Product Art, Rating, Chip, Qty Stepper, Quiz Option, Input, Product Card), plus 18 icons and original vector product art
- **Screens:** 9, plus a full-length mobile view; every screen uses these components and tokens

## 05 · Accessibility choices
- Tap targets of 44 px or more for buttons, steppers and options
- Labels above every field that stay visible while typing
- Errors described in words, not by colour alone
- A 2 px dark focus ring on inputs and selected options
- Body copy at 14–17 px. Text colours were checked against WCAG AA: the tertiary grey was darkened from #8A7F72 to #736759, about 5.2:1 on cream.
- No dark patterns: no pre-ticked upsells, no forced account, no countdown timers

## 06 · Prototype
- **Mobile flow:** product → quiz (2 steps) → product → cart drawer → checkout → confirmation, with back and close links.
- **Desktop flow:** product → checkout.

## 07 · How I'd validate it (not yet tested)
- **Method:** moderated usability sessions with 5–6 people who buy skincare online, using the prototype on a phone and a laptop.
- **Tasks:** decide whether the serum suits you, take the quiz, add the routine, then check out as a guest and fix a wrong ZIP code.
- **Measures:** task success, time to a purchase decision, checkout errors and confidence ratings, compared with a conventional flow.
- **Next to explore:** a quiz results page, subscriptions for re-orders, and dark mode using the existing variables.

## What I practised
Designing one buy box that re-flows across three breakpoints, and a checkout where every number on screen agrees with every other number.
