# arjacobsen.com — Website Runbook

Owner: Anahita Jacobsen. This file is the plain-language record of how her portfolio website is set up, so she or any other tool can pick it up cold and run it. Nothing here is a proposal. It describes what is live now.

## Live status

- Live since: December 7, 2026.
- Address: https://arjacobsen.com (also http://arjacobsen.com while the secure certificate is being provisioned on GitHub's side).
- GitHub repo: https://github.com/arjacobsen1-create/arjacobsen-website (public, main branch).
- Hosting: GitHub Pages, serving from the main branch root of that repo, with the custom domain arjacobsen.com attached in the repo settings.
- Domain: arjacobsen.com, registered at Porkbun, with WHOIS privacy on.
- DNS: set at Porkbun on December 7, 2026, per GitHub's published Pages settings checked that day: four A records and four AAAA records for the apex domain, plus a www CNAME pointing to arjacobsen1-create.github.io. Before changing any DNS record, re-check the current values against GitHub's official Pages documentation. Do not rely on values remembered from this file.
- Footer: the "Private prototype for review" line was removed at publish time. It must not come back.

## What is in the repo

Four files, all on the main branch:

- `index.html` — the whole site in one self-contained file.
- `CNAME` — one line: `arjacobsen.com`.
- `.nojekyll` — empty file. It tells GitHub Pages to serve the site exactly as written.
- `README.md` — this runbook.

## How the site is built

`index.html` is a single file with the pictures baked into it. That has one practical consequence for editing:

- Changing words is easy in any editor.
- Swapping a picture means replacing the file inside the HTML, which is clumsier by hand. If updates become frequent, restructuring the site into separate text and image files is a later option, only if she wants it.

## How to update the site yourself

Any commit to the main branch redeploys the site on its own, usually within a minute or two. Pick one route:

### 1. Quick text change, right on GitHub (easiest, works from a phone)

1. Open https://github.com/arjacobsen1-create/arjacobsen-website in a browser and sign in.
2. Click `index.html`, then the pencil icon.
3. Change the words, then commit the change.
4. Wait a minute or two, then reload arjacobsen.com to check it.

### 2. github.dev (a proper editor, still in the browser)

1. Open the repo, then press the full-stop key, or go to https://github.dev/arjacobsen1-create/arjacobsen-website.
2. Edit, then commit from the Source Control panel.
3. Wait a minute or two, then reload arjacobsen.com to check it.

### 3. On a laptop (GitHub Desktop, no command line)

1. Install GitHub Desktop, sign in, and clone `arjacobsen-website`.
2. Open `index.html` in any text editor, make the change, save.
3. In GitHub Desktop, commit, then push.
4. Wait a minute or two, then reload arjacobsen.com to check it.

### Updating through Muse (the other route)

Tell Muse what changed, in the same way as any other message. Muse updates the page, shows the exact changed section, and on her go pushes it to the repo. GitHub redeploys on its own. The GitHub and DNS work was one time only. Updates never need to touch it again.

## Protected — must not change

These published addresses hang off her user site and other repos and must stay completely untouched:

- `arjacobsen1-create.github.io/token-estimator/` — the Token Estimator app and its privacy policy, which Google Play and the Android asset-links verification depend on.
- `arjacobsen1-create.github.io/mro-control-tower/dashboard_v3.html` — the MRO Control Tower dashboard.

The custom domain `arjacobsen.com` must be attached only to the `arjacobsen-website` repo, never to the user site. Attaching it to the user site would move or break the addresses above.

## Standing content rules for this site

- Portrait: her black-and-white headshot, with the halftone dot effect. She has said the portrait stays exactly as it is. Do not swap it.
- Contact: LinkedIn and GitHub buttons, plus the "Say hi!" button, which is an email link to arjacobsen1@gmail.com. That email address is fine to show. Her mobile number and street address never go on the site, anywhere.
- "Say hi!" button: frozen as a mailto link to arjacobsen1@gmail.com, exactly as built. No further change unless a real Safari test on the live site shows an actual defect. The iOS file preview and the Muse app viewer show their own link menu for it. That is the viewer, not the button.
- Credentials list what she has earned, not what she is studying or aiming at.
- Creative Studio shows Moon Blanket Tales only. Nothing unpublished goes on the page.
- Design phase is closed. Keep the visual identity, colour palette, typography, and structure. Remaining work is content updates and functional checks, not redesigns.
- Nothing goes public from this site, and no new page or project is added, without her explicit go-ahead in her own words.

## If something looks wrong after an update

- Wait two minutes and reload. Pages redeploys take a short while.
- Hard-reload the page in the browser, in case it is showing a cached copy.
- Check the repo's Actions or Pages settings to confirm the latest commit deployed.
- If the secure (padlock) version is still missing after a day, provisioning is automatic but not guaranteed: check that the DNS records still match GitHub's current published Pages values and that the custom domain is still set in the repo's Pages settings.
