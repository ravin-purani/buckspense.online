# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

Static marketing/support site for **Buckspense**, an offline, privacy-first Android expense tracker. Served at https://buckspense.online via GitHub Pages from the repo root of `main` (the `CNAME` file holds the custom domain; don't delete it). Day-to-day work happens on `develop`.

Pure HTML/CSS/vanilla JS: no build step, package manager, linter, or test suite.

## Running locally

```bash
python -m http.server 8000   # then open http://localhost:8000/
```
(VS Code Live Server works too.) Check changes in a browser at desktop and mobile widths. The CSS breakpoints are 1024px, 768px, and 576px.

## Architecture

- **Two pages, duplicated chrome.** `index.html` (landing + feedback form) and `privacy.html` (policy with sidebar TOC) each contain their own copy of the header, nav, and footer. There is no templating, so a change to nav or footer has to be made in both files. On `privacy.html`, in-page links back to the landing page are written as `index.html#...`.
- **One shared script**, `assets/js/main.js`, is loaded by both pages. Each `setup*` function runs on `DOMContentLoaded` and returns early when its target elements are missing, so page-specific features (the chart-bar mockup, the feedback form) don't break the other page. Keep that guard pattern when adding features.
- **JS hooks depend on specific IDs and classes**: `.site-header`, `.site-nav`/`.mobile-nav-toggle` (the mobile drawer toggles the `open` class), `.nav-link` (`active` is set from the URL path), `.chart-bar`, `#current-year`, `#feedback-form`, `#feedback-submit-btn`, and `#success-overlay` (`show` class). Renaming any of these in the HTML breaks the matching behavior.
- **The feedback form** posts `FormData` to the Web3Forms API (`https://api.web3forms.com/submit`) using the hidden `access_key` input in `index.html`. Web3Forms access keys are meant to be public in client code. On success it shows the overlay for 5 seconds; on failure it uses `alert()`.
- **Styling** is one stylesheet, `assets/css/style.css`. Design tokens (colors, fonts, radii, shadows, transitions) are CSS custom properties in `:root`, so use them instead of hard-coded values. Fonts are Outfit (headings) and Inter (body) from Google Fonts. Horizontal overflow on mobile is prevented with `overflow-x: hidden` on both `html` and `body`. Keep that in mind when adding wide or absolutely positioned elements.
- **The Play Store listing** is `com.ravinpurani.buckspense`, linked from the hero section.

## Content constraints

The site's whole message is that the app is 100% offline, has no accounts, and does no cloud sync or tracking. `privacy.html` also discloses possible future AdMob ads. Copy changes must stay consistent with these claims, and with each other across both pages.

`SPECS.md` is the planning and spec document for the **Android app** (Kotlin/Compose/Room), not for this website. It is reference material only.
