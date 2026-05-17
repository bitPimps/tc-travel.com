# tc-travel.com

Static website for **A Travel Concierge**, a full-service travel and meeting planning company operated by [The Upledger Institute International, Inc.](https://www.upledger.com/)

Live site: [https://tc-travel.com](https://tc-travel.com)

## Overview

Single-page static HTML site providing contact information and service details for A Travel Concierge — a company specializing in site selection, hotel, airline, and car rental reservations for associations and corporations worldwide.

## Structure

```
tc-travel.com/
├── index.html          # Main (and only) page
├── styles.css          # Site styles
├── robots.txt          # Crawler directives
├── CNAME               # GitHub Pages custom domain
├── favicon.ico
├── apple-touch-icon.png
└── img/
    ├── polaroids.jpg   # Hero image
    └── logo-uii.png    # The Upledger Institute logo
```

## Technology

- Plain HTML/CSS — no build step, no framework, no dependencies
- Hosted via GitHub Pages (custom domain via `CNAME`)
- Google Tag Manager (`GTM-574B842`) for analytics
- Schema.org JSON-LD structured data (`TravelAgency`, `WebSite`, `WebPage`)

## Structured Data

Three JSON-LD blocks are embedded in `<head>`:

| Type | `@id` | Purpose |
|---|---|---|
| `TravelAgency` | `https://tc-travel.com/#organization` | Primary business entity |
| `WebSite` | `https://tc-travel.com/#website` | Canonical site declaration |
| `WebPage` | `https://tc-travel.com/` | Homepage document |

Validate at [schema.org/validator](https://validator.schema.org/) or [Google Rich Results Test](https://search.google.com/test/rich-results).

## Deployment

Pushes to the default branch deploy automatically via GitHub Pages. No build process required.

## Contact

- Phone: [561.625.5951](tel:+15616255951)
- Email: [travel@tc-travel.com](mailto:travel@tc-travel.com)
