# arjacobsen.com — Deployment Package (Prepared, Not Deployed)

## Purpose

This folder is the prepared deployment package for Anahita's portfolio website, which will live at **arjacobsen.com**. It contains everything needed to publish the site on GitHub Pages when the time comes. Nothing in this folder has been deployed, and nothing will be until Anahita gives her explicit go.

## At publish time (only on Anahita's explicit go)

1. **Export the final site.** Export the final portfolio from the Muse Space `anahita-jacobsen-portfolio` and place the exported HTML in this folder as `index.html`, copying in any asset files the export references. (The `index.html` currently in this folder is a placeholder build and must be refreshed from the final edited export before publishing.)
2. **Create a NEW dedicated GitHub repository** under her account `arjacobsen1-create` (suggested name: `arjacobsen-website`). Never use her user-site repository for this.
3. **Push this folder's contents** to that repository's main branch.
4. **Enable GitHub Pages** in the repository settings: serve from the main branch root, and set the custom domain to `arjacobsen.com`.
5. **Point DNS at Porkbun** to GitHub Pages: A records for the apex domain (`arjacobsen.com`) to the GitHub Pages IP addresses, and a `www` CNAME record to `arjacobsen1-create.github.io`. **Verify the current GitHub Pages IP addresses against GitHub's official documentation at that time before entering them** — do not rely on memorised values.
6. **Verify after go-live** that https://arjacobsen.com loads the portfolio correctly.

## Protected — must NOT change

Her existing published URLs hang off her user site and other repositories and must remain completely untouched:

- `arjacobsen1-create.github.io/token-estimator/` — the Token Estimator app and its privacy policy, which Google Play and the Android asset-links verification depend on.
- `arjacobsen1-create.github.io/mro-control-tower/dashboard_v3.html` — the MRO Control Tower dashboard.

The custom domain `arjacobsen.com` must be attached **only** to the new dedicated repository — never to the user site. Attaching it to the user site would move or break the URLs above.

## Status

Prepared 2026-12-06. Not deployed. Publication requires Anahita's explicit approval.
