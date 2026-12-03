# registeryourart.com

Website of **RYA (Register Your Art)**: condition reports for artworks, on the iPhone. *Know how it arrived. Prove how it left.*

**Alpha.** RYA is in daily use and testing at Kunstinstituut Melly, Rotterdam. Beta testing spots for other museums open soon. Contact: hello@registeryourart.com.

## This repository
One self-contained page, `index.html` (only external resource: the Archivo font from Google Fonts), published to GitHub Pages by `.github/workflows/pages.yml` on every push to `main`.

## Setup (once)
1. **Pages:** Settings → Pages → Source: **GitHub Actions**. Run *Publish website* once (Actions tab).
2. **Domain:** Settings → Pages → Custom domain: `registeryourart.com`; tick **Enforce HTTPS** when offered. `CNAME` holds the same name.
3. **DNS at the registrar:** `A` records for `registeryourart.com` → `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`; `CNAME` for `www` → `<account>.github.io`.
4. **Email:** `hello@registeryourart.com` forwards to an inbox through ImprovMX (MX and SPF records at the registrar).

Designed and built by [Jeroen Lavèn](https://visuology.nl), developed with Kunstinstituut Melly.

## Visitor statistics
GoatCounter (no cookies, no personal data, so no cookie banner needed): https://registeryourart.goatcounter.com. Clicks on the main buttons are counted as events (`mail-hero`, `mail-demo`, `mail-float`, `mail-footer`, `nav-beta-list`, `copy-email`, `see-the-app`, `visuology`).
