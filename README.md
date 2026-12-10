# ALL45 website

Company site for ALL45 PTY LTD, published with GitHub Pages at [https://all45.com](https://all45.com).

GitHub Pages runs Jekyll for you. There is no local build step and no `.nojekyll` file. Do not add one: GitHub would then publish the templates as-is and the pages would not be built.

The home page and the apps list read every product in `_apps`. Ovella stays at these addresses, which are the ones to register in the stores:

- https://all45.com/ovella/
- https://all45.com/ovella/privacy/
- https://all45.com/ovella/support/

`sitemap.xml` is not in this repository. The allowlisted `jekyll-sitemap` plugin writes it when GitHub Pages builds the site. Leave `url: https://all45.com` and `baseurl` empty in `_config.yml` so canonical links and the sitemap use the custom domain. Leave `theme: null` so the Primer theme is not applied.

## Publish on GitHub Pages

1. Create a public GitHub repository and push this project to the `main` branch. `_config.yml` must stay in the repository root.
2. Open **Settings → Pages → Build and deployment**. Set **Source** to **Deploy from a branch**, **Branch** to `main`, and the folder to **`/ (root)`**. Save.
3. On the same Pages screen, set the custom domain to `all45.com` and save. The `CNAME` file in the root should contain only `all45.com`.
4. At your DNS host, add four **A** records for the apex domain `all45.com`, all pointing at GitHub Pages:
   - `185.199.108.153`
   - `185.199.109.153`
   - `185.199.110.153`
   - `185.199.111.153`
5. Add a **CNAME** record for `www` pointing to `<my-github-username>.github.io`. Use the GitHub user or organisation that owns the repository.
6. Keep any existing **MX** records so email keeps working.
7. When GitHub shows the domain as verified, turn on **Enforce HTTPS**.

DNS and the certificate can take a while. Check the live site on `https://all45.com`, not only on a `github.io` project URL. Root links such as `/ovella/` are for the domain root.

### Before you announce the site

Replace the placeholders listed at the end of this file before you rely on those lines.

### Testing checklist

- Home, Apps, Support, Ovella, Ovella privacy, Ovella support, and Toolsbucket all load over HTTPS.
- A bad address shows the 404 page.
- `https://all45.com/app-ads.txt` loads as plain text and is a single line.
- `https://all45.com/robots.txt` allows crawling and points at the sitemap.
- `https://all45.com/sitemap.xml` lists the pages above.
- Header, footer, product, privacy, and support links work.
- On a phone-width window the nav wraps, text stays on screen, and the app cards stack.
- Keyboard: the skip link appears on Tab, focus outlines stay visible, and you can reach every link.
- One `h1` on each page, product icons have alt text, and contrast stays readable.
- The browser network panel shows no analytics, fonts, or other third-party requests, and the site sets no cookies.

## How to add a new app, game, or website

Adding a product file is enough for its card to appear on the home page and the apps page. If the introduction on the home page names products, update that text too.

1. Copy `_templates/new-app.md` to `_apps/<slug>.md`. Example: `_apps/harbor.md` for the URL `/harbor/`.
2. The filename (without `.md`) must match the `slug` field. Use lowercase letters, numbers, and hyphens.
3. Fill in the front matter:
   - `name`, `slug`, `title`, `tagline`, `short_description`
   - `status`: `live` or `coming-soon`
   - `type`: `mobile-app` (the default) or `website`
   - `website_url`: required for a website. The page shows an "Open {name}" button to that address, in a new tab. Store badges are hidden.
   - `tool_categories`: optional list of `name` and `count` for a website. Do not use the key `categories`. Jekyll overwrites it.
   - `google_play` and `app_store`: for a mobile app, leave them empty until you have the real store URLs, then paste the URLs and set `status` to `live`. Leave them empty for a website.
   - `accent` and `accent_soft`: quoted hex colours. The accent is used for links and buttons on that product's pages. Choose one that stays readable on white.
   - `icon`: a path such as `/assets/icons/harbor.svg`
   - `description`: the search and link-preview summary
   - `disclaimer`: optional. Leave it as `""` if there is nothing to say.
4. Replace the body with what the product actually does. Do not invent awards, user numbers, reviews, or features.
5. Add the icon file under `assets/icons/`. Keep images in this repository. Do not load them from another site.
6. For a mobile app, copy `_templates/privacy.md` to `<slug>/privacy/index.md`. Set `title`, `description`, `permalink: /<slug>/privacy/`, and `app_slug: <slug>`. Write that product's privacy policy, then delete the `published: false` line.
7. For a mobile app, copy `_templates/support.md` to `<slug>/support/index.md`. Set the same kind of front matter with `permalink: /<slug>/support/`. Write that product's answers, then delete `published: false`.
8. For a website, do not copy its privacy policy onto this site. Link to the policy on that product's own site. Do not add `/<slug>/privacy/` or `/<slug>/support/` unless the policy and support text are written for this site.
9. In `_apps/<slug>.md`, delete `published: false`.
10. Commit and push. GitHub Pages rebuilds the site. A mobile app is published at `/<slug>/`, `/<slug>/privacy/`, and `/<slug>/support/`. A website is published at `/<slug>/`.
11. If a mobile app uses AdMob and Google gives you another `app-ads.txt` line, add that line.

Do not rename Ovella's files or change its slug after those URLs are registered in the stores. Ovella stays at `/ovella/`, `/ovella/privacy/`, and `/ovella/support/`.

## Each product needs its own privacy policy

A privacy policy describes that product: what it stores, where the data lives, what leaves the phone, and how to delete it. Ovella's policy only describes Ovella. Copy `_templates/privacy.md` for the next app and write a new policy. Do not point a new app at `/ovella/privacy/`.

If that product reads Google user data, its policy has to include the Google API Services User Data Policy wording Google requires, including Limited Use. Ovella's policy already includes the sentence Google asks for:

> Ovella's use and transfer of information received from Google APIs adheres to the Google API Services User Data Policy, including the Limited Use requirements.

Only reuse that sentence when it is true for the new product, and change the product name if you do.

## Placeholders to replace

- Ovella `google_play` and `app_store` are empty. The Google Play and App Store badges are text placeholders until those links exist. This site does not include Google's or Apple's badge images.
- `assets/icons/toolsbucket.svg` is a monogram placeholder (a rounded square with the letter T). Replace it with the real Toolsbucket logo.
- On the Toolsbucket page, these addresses are marked `[CONFIRM URL]`: `https://toolsbucket.net/privacy`, `https://toolsbucket.net/terms`, and `https://toolsbucket.net/contact`.
- On the Toolsbucket page, these lines are marked `[PLACEHOLDER]` until they are checked on Toolsbucket: how files are processed, where data is stored, privacy, security, speed, ads, and tracking.
- In the publish steps above, `<my-github-username>` stands in for the account that owns the repository.
- The copy-templates use `your-slug`, `App name`, and `[EFFECTIVE DATE]` until you replace them. Those template files are not published.

Confirm the ACN `678 811 179` against ABN Lookup before you treat it as final. The Ovella privacy policy uses the effective date 9 December 2026. Change that date in `ovella/privacy/index.md` if you want a different one.

`privacy-policy.md` in the root is the original draft. It is excluded from the site and still contains `[EFFECTIVE DATE]` and `[YOUR EMAIL]`. The page that is published is `ovella/privacy/index.md`.
