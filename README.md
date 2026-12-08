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

Replace the placeholders listed at the end of this file. In particular, put the real registered office in `_config.yml` only if you are happy for that address to be public, and replace the AdMob publisher ID in `app-ads.txt`.

### Testing checklist

- Home, Apps, Support, Ovella, Ovella privacy, and Ovella support all load over HTTPS.
- A bad address shows the 404 page.
- `https://all45.com/app-ads.txt` loads as plain text and is a single line.
- `https://all45.com/robots.txt` allows crawling and points at the sitemap.
- `https://all45.com/sitemap.xml` lists the pages above.
- Header, footer, product, privacy, and support links work.
- On a phone-width window the nav wraps, text stays on screen, and the app cards stack.
- Keyboard: the skip link appears on Tab, focus outlines stay visible, and you can reach every link.
- One `h1` on each page, product icons have alt text, and contrast stays readable.
- The browser network panel shows no analytics, fonts, or other third-party requests, and the site sets no cookies.

## How to add a new app or game

You do not edit the home page. Adding a product file is enough for the card to appear.

1. Copy `_templates/new-app.md` to `_apps/<slug>.md`. Example: `_apps/harbor.md` for the URL `/harbor/`.
2. The filename (without `.md`) must match the `slug` field. Use lowercase letters, numbers, and hyphens.
3. Fill in the front matter:
   - `name`, `slug`, `title`, `tagline`, `short_description`
   - `status`: `live` or `coming-soon`
   - `google_play` and `app_store`: leave them empty until you have the real store URLs, then paste the URLs and set `status` to `live`
   - `accent` and `accent_soft`: quoted hex colours. The accent is used for links and buttons on that product's pages. Choose one that stays readable on white.
   - `icon`: a path such as `/assets/icons/harbor.svg`
   - `description`: the search and link-preview summary
   - `disclaimer`: optional. Leave it as `""` if there is nothing to say.
4. Replace the body with what the product actually does. Do not invent awards, user numbers, reviews, or features.
5. Add the icon file under `assets/icons/`. Keep images in this repository. Do not load them from another site.
6. Copy `_templates/privacy.md` to `<slug>/privacy/index.md`. Set `title`, `description`, `permalink: /<slug>/privacy/`, and `app_slug: <slug>`. Write that product's privacy policy, then delete the `published: false` line.
7. Copy `_templates/support.md` to `<slug>/support/index.md`. Set the same kind of front matter with `permalink: /<slug>/support/`. Write that product's answers, then delete `published: false`.
8. In `_apps/<slug>.md`, delete `published: false`.
9. Commit and push. GitHub Pages rebuilds the site. The new URLs are `/<slug>/`, `/<slug>/privacy/`, and `/<slug>/support/`.
10. If the product uses AdMob and Google gives you another `app-ads.txt` line, add that line. The publisher ID still has to be your real AdMob ID, not the placeholder.

Do not rename Ovella's files or change its slug after those URLs are registered in the stores.

## Each product needs its own privacy policy

A privacy policy describes that product: what it stores, where the data lives, what leaves the phone, and how to delete it. Ovella's policy only describes Ovella. Copy `_templates/privacy.md` for the next app and write a new policy. Do not point a new app at `/ovella/privacy/`.

If that product reads Google user data, its policy has to include the Google API Services User Data Policy wording Google requires, including Limited Use. Ovella's policy already includes the sentence Google asks for:

> Ovella's use and transfer of information received from Google APIs adheres to the Google API Services User Data Policy, including the Limited Use requirements.

Only reuse that sentence when it is true for the new product, and change the product name if you do.

## Placeholders to replace

- `app-ads.txt`: `pub-XXXXXXXXXXXXXXXX` is not a real AdMob publisher ID.
- Ovella `google_play` and `app_store` are empty. The Google Play and App Store badges are text placeholders until those links exist. This site does not include Google's or Apple's badge images.
- Registered office in `_config.yml` is `[ADDRESS TO CONFIRM]`.
- In the steps above, `<my-github-username>` stands in for the account that owns the repository.
- The copy-templates use `your-slug`, `App name`, and `[EFFECTIVE DATE]` until you replace them. Those template files are not published.

Confirm the ACN `678 811 179` against ABN Lookup before you treat it as final. The Ovella privacy policy uses the effective date 9 December 2026. Change that date in `ovella/privacy/index.md` if you want a different one.

`privacy-policy.md` in the root is the original draft. It is excluded from the site. The page that is published is `ovella/privacy/index.md`.
