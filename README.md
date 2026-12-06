# PaintPalace

Responsive paint dealer website, hosted with GitHub Pages at https://paint.zedqhub.com.

## Run locally

`python3 -m http.server 4173`

Open http://localhost:4173. No build tools or dependencies required.

## Publishing

GitHub Pages serves the main branch from the repository root. CNAME contains the custom domain. Cloudflare DNS: CNAME `paint` to `anoopvalsan.github.io`, DNS only.

## Enquiries

The form posts to FormSubmit for delivery to anoopvalsan@gmail.com. FormSubmit may require a one-time recipient activation on first use. Complete that activation before relying on delivery. Successful submissions return to `/thank-you/`. Browser required-field/email validation and a honeypot are included. No contact details are displayed on the website.

## Design

Reference-inspired yellow, cyan and orange, floating glass header, paint-stroke navigation hover, responsive layouts, interactive colour preview and reduced-motion support.

Hero created with the built-in imagegen tool. Prompt: “Premium photorealistic PaintPalace hero; friendly Indian painter in denim overalls and yellow hard hat with orange roller; white negative space on the left, cyan/yellow/orange paint splashes on the right; no text, logos, stars or UI.” Asset: `assets/hero.jpg`. Room, products and icons use HTML/CSS/SVG.
