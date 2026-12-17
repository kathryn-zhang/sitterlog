# SitterLog

The public pages for the SitterLog iOS app, served by GitHub Pages:

- Privacy policy — https://kathryn-zhang.github.io/sitterlog/privacy/
- Support — https://kathryn-zhang.github.io/sitterlog/support/
- Home and About — https://kathryn-zhang.github.io/sitterlog/ and `/about/`

The app links to the privacy policy from Settings, so keep that path stable.
The app's source lives in a separate, private repository.

## The home page

The App Store badge links to
`https://apps.apple.com/us/app/sitterlog-pet-sitting-helper/id6788179868`, and the Smart App
Banner uses `app-id=6788179868` (filled 2026-12-03, when 1.0 went live). Both come from
`https://itunes.apple.com/lookup?id=6788179868&country=us`.

- The badge is Apple's official artwork (`images/app-store-badge.svg`, from Apple's marketing
  toolbox). Don't recolor or redraw it.
- Screenshots in `images/` are the App Store captures (fictional records), resized to 660 px.
  Re-export them when the app's screens change visibly.
- Don't name booking platforms beyond what a feature factually does, and no platform logos.

## Guides and search

- `guides/` holds articles for sitters. Each has a canonical URL, Open Graph tags and `Article`
  structured data, and is listed in `sitemap.xml` with its `lastmod`. Add new guides to
  `guides/index.html`, the sitemap, and the home page where it fits.
- Tax wording follows the app's rules: general information only, a "not tax advice" note at
  the top, and never "your deduction", "tax-ready", "ready to file", "IRS-compliant",
  "audit-proof" or "guaranteed accurate" as claims.
- Re-check rates and thresholds every December (IRS mileage notices, Form 1099-K guidance) and
  update the page's "Updated" date, `dateModified` and the sitemap `lastmod`.

## Visitor counter

Every page loads Cloudflare Web Analytics (cookie-free) just before `</body>`, with the
site's beacon token. A new page needs the same script tag, or its visits go uncounted.
It is disclosed on the privacy page under "This website"; if the provider or what it
records changes, update that section and the policy's effective date.
