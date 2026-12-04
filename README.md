# aicompliancepolicy.com

Static marketing site for the AI Compliance Policy Handbook (Gaines Vantage LLC).
Plain HTML, no build step. Hosted on Vercel from this GitHub repository.

## Files
- `index.html`: homepage
- `privacy.html`: privacy policy (served at /privacy)
- `404.html`: page shown for broken links
- `favicon.svg`: browser tab icon
- `robots.txt`, `sitemap.xml`: help search engines find the site
- `vercel.json`: clean URLs (no .html in addresses)

## Before going live, replace
- `[STRIPE_PAYMENT_LINK]` in index.html (the Buy Now button)
- All other `[BRACKETED]` placeholders in index.html and privacy.html

## Making changes
Edit a file on GitHub and commit. Vercel republishes the site automatically within a minute.
