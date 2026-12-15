# Root user site package: fomoreferralcode.github.io

Prepared locally 16 December 2026. Not pushed. No repo created yet.
Purpose: fix the discovery gap found in the 16 Dec audit. The three
project sites (hub, family, app) have no root user site, so
`https://fomoreferralcode.github.io/` and `/robots.txt` return 404 and
crawlers never see a root robots file or its Sitemap lines.

## Contents

- `index.html` — premium start-here map page, unique intent (chooser
  across the three guides, not a copy of hub or main site), doors to
  hub/family/app plus money pages Google has not discovered yet
  (code-not-working, app-download), invite link exactly once,
  disclosure including perps rewards.
- `robots.txt` — root robots with four Sitemap lines: root sitemap
  plus hub, family, and app sitemaps.
- `sitemap.xml` — root sitemap with the single root URL, honest
  lastmod. Update the date only when the root page really changes.
- `llms.txt` — machine-readable summary with the canonical facts.
- `404.html` — branded not-found page linking back to the guides.

## Steps for the user (in order)

1. Create the repository on GitHub, signed in as `fomoreferralcode`:
   - Repository name exactly: `fomoreferralcode.github.io`
   - Visibility: Public
   - Do not initialise with a README, .gitignore, or licence. The
     package files become the first commit, so an initialised repo
     only creates a merge step.
   - The name must match the username exactly. Any other name makes
     another project subpath, not the root user site.
2. Tell Muse the repo exists. Muse then asks for fresh approval to
   push this package, pushes it, and verifies live:
   - `https://fomoreferralcode.github.io/` returns 200
   - `/robots.txt` returns 200 with the four Sitemap lines
   - `/sitemap.xml` and `/llms.txt` return 200
   - hub, family, and app URLs still return 200 unchanged
3. Enable GitHub Pages if it is not already on: repo Settings, Pages,
   source branch `main`, folder `/ (root)`. A correctly named public
   user-site repo usually publishes automatically after the first push.
4. After the root is live, in Google Search Console signed in as the
   property owner account:
   - Add a URL-prefix property for `https://fomoreferralcode.github.io/`
   - Verify ownership (HTML file method: Muse prepares the file,
     user approves the push, then click Verify). Do not delete the
     verification file afterwards while the property is in use.
   - Submit `sitemap.xml` in the root property.
   - Keep the three existing subpath properties. They stay useful for
     per-guide reporting; the root property adds the missing
     discovery path.
5. Measure after 7 and 14 days: root property discovered URLs,
   whether the three project sitemaps move from Couldn't fetch to
   Success, and whether unknown money pages get discovered. Do not
   resubmit sitemaps daily; one submission plus the root robots
   lines is the mechanism.

## Guardrails

- Fresh user approval before the push, same as every push.
- This repo is separate from the three project repos. Pushing here
  must not touch hub, family, app, or referralcode.site.
- One P-number is assigned only after the root is verified live,
  then register first and both inventories the same day.
- No private referral counts or earnings anywhere in this package.
