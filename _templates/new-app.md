---
# Copy this file to _apps/<slug>.md.
# The filename, without .md, is the public URL: /<slug>/
# It must match slug below. Use lowercase letters, numbers, and hyphens.
# Delete the published line only after the page and icon are ready.
published: false
layout: app
name: App name
slug: your-slug
title: App name
tagline: One sentence about the product
short_description: Two short sentences used on the home page and the apps list.
status: coming-soon
# mobile-app (default) or website.
# A website hides the store badges and shows an "Open {name}" link to website_url.
type: mobile-app
website_url:
google_play:
app_store:
# Quote hex colours. An unquoted # starts a YAML comment.
# Pick a colour that stays readable as text on white (about 4.5:1 or darker).
accent: "#2c4a40"
accent_soft: "#e6eeea"
icon: /assets/icons/your-slug.svg
description: "One or two sentences for search results and link previews."
disclaimer: ""
# Optional categories for a website. Do not use the key "categories";
# Jekyll overwrites that key. Use tool_categories instead.
# tool_categories:
#   - name: Example
#     count: 1
---

Describe what this product does. Only state what it actually does.

<!--
Mobile app: also add your-slug/privacy/index.md and your-slug/support/index.md.
Each mobile app needs its own privacy policy on this site.
When the stores are live, set status to live and paste google_play and app_store.

Website: set type to website and website_url. Do not add store badges.
Do not copy the website's privacy policy onto this site. Link to the policy on that product's own site.
-->
