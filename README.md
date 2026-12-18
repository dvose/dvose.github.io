# dvose.github.io

Personal website for Dustin Vose, built with [Gatsby](https://www.gatsbyjs.com/).

Design based on [v4 by Brittany Chiang](https://github.com/bchiang7/v4) (MIT), with credit in the footer as the author requests.

## Edit content

| What | Where |
| --- | --- |
| Email, social links, nav | `src/config.js` |
| Hero intro | `src/components/sections/hero.js` |
| About text, skills list, photo | `src/components/sections/about.js`, `src/images/me.jpg` |
| Jobs (Fivebox, Amazon, Zimdot) | `content/jobs/*/index.md` |
| Projects | `content/projects/*.md` |
| Contact blurb | `src/components/sections/contact.js` |
| Résumé PDF (Resume button) | `static/resume.pdf` |
| Site title, description, URL | `gatsby-config.js` |

## Run locally

This is Gatsby 3, which wants **Node 16** (`.nvmrc`). With nvm:

```sh
nvm install 16
nvm use
npx yarn@1 install
npx yarn@1 develop     # http://localhost:8000
```

On a newer Node (18+), the build needs the legacy OpenSSL flag:

```sh
NODE_OPTIONS=--openssl-legacy-provider npx yarn@1 build
```

A ready-built copy of the site is in `public/` (run `npx serve public` to view it).

## Deploy to GitHub Pages

0. Move `deploy.yml` to `.github/workflows/deploy.yml` (`mkdir -p .github/workflows && mv deploy.yml .github/workflows/`).
1. Create a public repo named `dvose.github.io` and push this folder to its `main` branch.
2. In the repo, go to **Settings → Pages** and set **Source** to **GitHub Actions**.
3. Every push to `main` runs `.github/workflows/deploy.yml`, which builds the site and publishes it at https://dvose.github.io.
