# Ziggle Legal & Safety Pages (GitHub Pages)

Ready-to-upload static HTML pages for Google Play Store compliance (operator: **Codewise Solutions**).

## Included Files (All 5 Complete)
- `index.html` — Ziggle Legal, Safety & Account Center hub
- `privacy-policy.html` — Full global Privacy Policy (GDPR, UK GDPR, India DPDP, CCPA/CPRA, LGPD)
- `terms.html` — Terms of Service, Community Guidelines, Ziggle Plus subscription terms & Refund Policy
- `child-safety.html` — Mandatory Google Play Child Safety (CSAE/CSAM) standards
- `delete-account.html` — Mandatory Google Play web-based Account Deletion page
- `styles.css` — Shared Ziggle-branded responsive stylesheet

## Before Publishing — Replace These 2 Placeholders
Search across the HTML files and replace:
1. `support.ziggle@gmail.com` → your **public** support email (do **not** use your private Admin login email!)
2. `India` (in `terms.html`) → e.g. `the laws of India (courts of Ahmedabad, Gujarat)` or your registered business jurisdiction.

## How to Publish Free on GitHub Pages (3 Minutes)
1. Create a **new public** GitHub repository (e.g., `ziggle-legal`) so your main app source stays private.
2. Upload all 6 files (`index.html`, `privacy-policy.html`, `terms.html`, `child-safety.html`, `delete-account.html`, `styles.css`) to the root of that repository.
3. Open **Settings → Pages → Source: Deploy from a branch → `main` / `/ (root)` → Save**.
4. Wait ~1 minute. Your live HTTPS URLs will be:
   - `https://<your-username>.github.io/ziggle-legal/`
   - `https://<your-username>.github.io/ziggle-legal/privacy-policy.html`
   - `https://<your-username>.github.io/ziggle-legal/terms.html`
   - `https://<your-username>.github.io/ziggle-legal/child-safety.html`
   - `https://<your-username>.github.io/ziggle-legal/delete-account.html`
5. Paste those URLs into Google Play Console (*App Content → Privacy Policy, Child Safety Standards, Data Safety Account Deletion URL*) and share the base URL here so we can wire them into Ziggle's Account Settings!
