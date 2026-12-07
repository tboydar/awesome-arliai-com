# Arli AI — Pricing

> Research date: 2026-12-07
> Source: https://www.arliai.com/pricing (fetched via web reader and raw HTML), https://www.arliai.com/terms, https://www.arliai.com/

## Plan Overview

The pricing page (`/pricing`, title "AI API Pricing & Unlimited Plans") offers a Monthly/Annually toggle with the banner: "Get 10% off when you pay annually." Plans are grouped into two categories: **Personal** (Core, Plus) and **Power Users** (Pro, Max).

The page's own meta description states the range: "Compare Arli AI plans from $15 to $160/month: unlimited requests, up to 512K context, image generation and zero-log privacy."

## Plan Comparison Table

All four plans include: "Unlimited Tokens!", "Unlimited Requests!", and "Image Generation".

| | Core | Plus | Pro | Max |
|---|---|---|---|---|
| Category | Personal | Personal | Power Users | Power Users |
| Price (monthly billing) | **$15/month** | **$20/month** | **$30/month** | **$160/month** |
| Parallel requests | 1 request at a time | 1 request at a time | 2 parallel requests | 6 parallel requests |
| Priority | Standard Priority | Standard Priority | High Priority | High Priority |
| Model access | Access Up to 552B Models | Access Up to 552B Models | Access Up to 552B Models | Access Up to 552B Models |
| Max context tokens | 32K (32768) | 128K (131072) | 256K (262144) | 512K (524288) |
| Image generation | Yes | Yes | Yes | Yes |
| Max resolution per generation | Max 3 Mega-Pixels per gen | Max 3 Mega-Pixels per gen | Max 6 Mega-Pixels per gen | Max 6 Mega-Pixels per gen |

Notes:

- Prices above are the monthly-billing figures rendered in the page HTML (`$15`, `$20`, `$30`, `$160`, each followed by "/month"). No other plan prices appear in the static HTML.
- **Annual billing**: the page advertises "Get 10% off when you pay annually" with a Monthly/Annually toggle. The per-plan annual dollar amounts are computed client-side and were **not present in the fetched HTML**, so exact annual figures are [UNAVAILABLE on 2026-12-07]. Do not derive them by arithmetic; verify on the live page.
- There is no per-token charge on any plan — the unlimited-token/unlimited-request bullets are stated on every card.

## What Is Not on the Current Pricing Page

- **No "Starter" plan listed.** The homepage FAQ still references "Our regular plans (Starter, Core, Plus, Pro, Max)", but the pricing page itself contains only Core, Plus, Pro, Max (the string "Starter" appears 0 times in the pricing page HTML). A r/ArliAI post from late 2024 ("What's the difference in response time for free/paid tiers?") also mentions a then-existing free tier and "starter plan". This suggests Starter/free tiers existed historically; their current status is not stated on the fetched pages.
- **No free trial advertised** on the current pricing page or homepage (searches for "trial"/"free" text in the pricing HTML return nothing). The founder's August 2024 launch post said "You can use the free tier to test out the API first", but no current fetched page advertises a free tier.

## Billing, Refunds and Price Changes (from Terms and Conditions)

- **Billing basis**: monthly or annual subscription, or one-time payment; fees are billed in advance for each billing cycle/payment period.
- **Upgrades**: take effect immediately for the remainder of the current cycle; "You may request a refund of the prorated remainder of your previous plan for that billing cycle or payment period; such refunds are not issued automatically."
- **Refunds**: "You may request a refund at any time during the current billing cycle of your subscription, or the current payment period of your one-time payment, and we will refund the prorated portion corresponding to the remainder of that billing cycle or payment period."
- **30-day satisfaction guarantee**: "if you are not satisfied with the Services, you may request a refund within 30 days of the start of your subscription or one-time payment, and we will refund the prorated remainder of the current billing cycle or payment period." Refunds go to the original payment method; processing time depends on the payment provider.
- **Price changes**: fees may change at any time, but a change "will take effect only at the start of your next billing cycle following notice of the change, and will not affect the current billing cycle you have already paid for."
- **General**: "All payments are non-transferable and non-refundable except as expressly provided in these Terms." Taxes are the user's responsibility unless stated otherwise. Payment card data is never collected or stored by Arli AI — all processing is by third-party payment processors.
- **Multi-account abuse**: creating multiple accounts to circumvent limits leads to suspension/termination "without notice and without refund".

## Page Metadata and Footer

- Pricing page footer tagline: "Unlimited. Zero-Log. Monthly Pricing."
- Copyright line: "© 2025-2026 Arli AI All Rights Reserved."
- The page offers localized versions at `/ja/pricing`, `/zh/pricing`, `/ko/pricing`, `/id/pricing`.

**Source:** https://www.arliai.com/pricing | https://www.arliai.com/terms | https://www.arliai.com/
