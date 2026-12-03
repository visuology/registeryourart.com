# registeryourart.com

Website of **RYA (Register Your Art)**: condition reports for artworks, on the iPhone. *Know how it arrived. Prove how it left.*

**Alpha.** RYA is in use and being tested at Kunstinstituut Melly, Rotterdam. It is not yet available to other museums; pilot places follow later. Contact: hello@registeryourart.com.

## This repository
One self-contained page, `index.html` (only external resource: the Archivo font from Google Fonts), published to GitHub Pages by `.github/workflows/pages.yml` on every push to `main`.

## Setup (once)
1. **Pages:** Settings → Pages → Source: **GitHub Actions**. Run *Publish website* once (Actions tab).
2. **Domain:** Settings → Pages → Custom domain: `registeryourart.com`; tick **Enforce HTTPS** when offered. `CNAME` holds the same name.
3. **DNS at the registrar:** `A` records for `registeryourart.com` → `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`; `CNAME` for `www` → `<account>.github.io`.
4. **Email:** forward `hello@registeryourart.com` to your inbox (most registrars offer this for free).

Designed and built by Jeroen, developed with Kunstinstituut Melly.
