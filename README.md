# Clayton Professional Forced Air: landing page

A static, mobile-first landing page for paid ads. No build step: it's plain HTML, CSS and JavaScript.

## Put it on GitHub Pages
1. Create a new GitHub repository (for example `clayton-forced-air`).
2. Upload everything in this folder to the repo root: `index.html`, `assets/`, `.nojekyll`, `README.md`.
3. In the repo go to **Settings → Pages**, set **Source** to "Deploy from a branch", choose `main` and `/ (root)`, then click Save.
4. The site goes live at `https://<your-username>.github.io/<repo-name>/` within a minute or two.

## Point your domain at it
1. In **Settings → Pages → Custom domain**, enter your domain (for example `heaters.claytonprofessional.com`) and save. GitHub adds a `CNAME` file for you.
2. At your DNS provider:
   - **Subdomain** (recommended for ads, e.g. `heaters.yourdomain.com`): add a `CNAME` record pointing to `<your-username>.github.io`
   - **Root domain** (`yourdomain.com`): add `A` records to 185.199.108.153, 185.199.109.153, 185.199.110.153 and 185.199.111.153
3. Once DNS resolves, tick **Enforce HTTPS** in Settings → Pages.
4. Update the `<link rel="canonical">` URL in the `<head>` of `index.html` to your final domain.

## Things to fill in before launch (all in the CONFIG block near the bottom of index.html)
- `shopUrl`: every "Where to Buy" and "Buy" button goes here (currently https://www.usstove.com/). Swap in a collection or product page later
- `stores`: the Where to Buy section only shows buttons that have a real URL. Add Amazon, Home Depot or dealer-locator links to show those buttons
- `buyLinks`: optional direct product URLs per model (otherwise "Buy" goes to `shopUrl`)
- `photos`: product cutouts for all six models are in place. To swap one, replace the transparent WebP named after the model
  (`assets/img/models/c75k.webp`, `c190k.webp`, and so on). Remove a model ID from this list to show a line drawing instead
- `reviews`: paste real customer or creator reviews only. The section stays hidden until you add one
- `promo`: the top promo bar is off. Set `enabled: true` and edit the text and dates to turn it on. It shows "upcoming" text before the start date, "live" text during, and hides itself after the end date

## Lifestyle photos
The four "Built For" cards load free photos from Unsplash (Unsplash License: free for commercial use, no attribution required):
- Jobsites: Aleksi Partanen, https://unsplash.com/photos/uBgWBlJ7EMQ
- Farms & Barns: Roger Starnes Sr, https://unsplash.com/photos/KDsypVfppV8
- Garages & Shops: Daniel Khilchenko, https://unsplash.com/photos/XfpcUoV49MY
- Storm Backup: Steffen Lemmerzahl, https://unsplash.com/photos/zn_Kt49unEs

To use your own photos instead (recommended once you have real Clayton lifestyle shots), drop JPGs (about 1200 px wide) into
`assets/img/lifestyle/` named `jobsite.jpg`, `farm.jpg`, `garage.jpg` and `outage.jpg`. A local file always wins over the Unsplash photo.

## Ad links
- Link to a specific model: `https://yourdomain.com/?model=c190k` (or `/#c190k`)
- Open on propane: `https://yourdomain.com/?fuel=propane`
- UTM parameters (`utm_source`, `utm_campaign`, and so on), `gclid` and `fbclid` are passed through automatically to every outbound store link

## Analytics
Paste your GA4 / Google Tag Manager and Meta Pixel snippets where the `ANALYTICS` comment sits in the `<head>`.
Every button pushes an event to `dataLayer` (`clayton_hero_finder`, `clayton_store_click`, `clayton_model_view`,
`clayton_finder_sqft`, `clayton_faq_open`, and others), so you can build GTM triggers and conversions from them.
