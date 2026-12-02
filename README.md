# Portfolio — Kanishka Jain

Source for my engineering portfolio. **Live at [kanishkajain621ak.github.io](https://kanishkajain621ak.github.io)**

I'm a senior Shopify developer in Gurgaon, India, working remotely, and I specialise in high-converting landing
pages and upsells. I handle the Shopify storefront for Mellow Sleep, a fast-growing US D2C startup with 5M+
impressions a month: A/B tests in Intelligems, landing pages, upsells and checkout. At Divine Hindu, a Shopify
Plus brand with 3M+ impressions a month, I'm the sole engineer behind an 800-SKU storefront hand-coded in
Liquid, a headless Hydrogen storefront, in-house reviews and loyalty that saved US$333.24K+, a cross-platform
app on the Play Store, and an AI platform running 30+ domain-tuned agents. Freelancing for Marka Modern Retail,
I've shipped five public Shopify apps, two live on the App Store at a 5.0 rating and three in review.

The client work is proprietary, so the site presents each system as a case study — problem, constraints,
architecture, decisions, measured result — rather than as a repository. Every system is one I can demo live
on a call.

## What's in the portfolio

| System | What it is |
|---|---|
| Conversion-led Shopify storefront | Mellow Sleep — US D2C startup, 5M+ impressions a month; Intelligems A/B tests, landing pages, upsells, checkout extensions |
| 800-SKU D2C Shopify storefront | Divine Hindu — Shopify Plus, 3M+ impressions a month; hand-coded Liquid theme plus Hydrogen; Lighthouse 60 → 90+ |
| Product reviews app for the Shopify App Store | [ReviewMaster](https://apps.shopify.com/reviewmaster) — live, rated 5.0, Protected Customer Data Level 2 |
| Order operations & courier console | [Marg Ship](https://apps.shopify.com/marg-shipping) — live, rated 5.0; multi-country order console, India courier booking |
| Cart drawer with rewards & offers | Marka Cart Drawer — in review; two Shopify Functions, checkout UI extension, Flow triggers |
| Bundles & post-purchase upsells | Marka Bundles & Upsells — in review; discount Function, post-purchase and Thank You extensions |
| Store analytics with a web pixel | Marka Metrics — in review; orders, payouts, disputes and storefront events |
| In-house reviews & ratings system | Custom Shopify app — 10,065 reviews across 918 products, operated daily by non-technical staff |
| In-house loyalty program system | Points, cashback and redemption settled inside a third-party one-click checkout |
| Cross-platform mobile shopping app | React Native on the Play Store — commerce, on-device astrology, live consultations |
| AI report generation & delivery platform | 30+ domain-tuned agents turning storefront orders into delivered PDF reports |
| Devotional-goods storefront | Pujaghar — combo builder, stacked discounts, flash-deal unlocks, certificate traceability |
| D2C apparel storefront | Shapify — video-led product pages, BOGO logic, prepaid incentives |

## Built with

No framework, no build step, no dependencies. One self-contained `index.html`: hand-written HTML and CSS,
CSS custom properties for theming, inline SVG for the architecture diagrams, and a small block of vanilla
JavaScript for the theme toggle, screenshot lightbox, scroll-reveal animations, category filtering, scrollspy
and the reading-progress bar. Every animation runs on transform and opacity only (compositor-friendly) and
the whole motion layer disables itself under `prefers-reduced-motion`. Responsive down to 390px, light and
dark modes, no external requests.

## Structure

| Path | What it is |
|---|---|
| `index.html` | The entire site |
| `images/` | Screenshots, one folder per project |
| `Kanishka-Jain-Shopify-Developer.pdf` | Current résumé |
| `DEPLOY.md` | How this is deployed and updated |
| `SCREENSHOTS.md` | Shot list and redaction rules |

## Contact

[kanishkajain621@gmail.com](mailto:kanishkajain621@gmail.com) ·
[LinkedIn](https://www.linkedin.com/in/kanishka-jain-ak)
