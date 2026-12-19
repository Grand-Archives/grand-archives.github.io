# CLAUDE.md

Shared GrandArchives rules (layout, i18n core, how a page works, adding a language) live in the org-level `../CLAUDE.md` and the `add-language` skill.

## What this repo is

The GrandArchives organization hub: a static landing page published on GitHub Pages at the organization root, `https://grand-archives.github.io/` (pt-BR) and `https://grand-archives.github.io/en/` (English). It presents the organization and links to each guide site (siblings in the same org): `stephen-king`, `middle-earth`, `harry-potter` and `mcu`, each published at `https://grand-archives.github.io/<repo>/`.

The repo is named `grand-archives.github.io`. The GitHub org login is `Grand-Archives` and the Pages domain follows the login, so the repo name must keep the hyphen: it is the special `<login>.github.io` repository that Pages serves at the domain root.

Specific files: `site/robots.txt` (allow all + the sitemap of the hub and of each guide); `site/i18n/<code>/data.js` holds the guide cards (`export default { cards: [...] }`).
The cards have no images; the only picture is the org mark (`assets/icons/favicon.svg`) in the header.

## Cards

`js/app.js` renders one card per entry of `data.cards`.

- `ui.json` must also contain `card.aria` (aria-label of each card, with a `{title}` placeholder).
- Each card is `{ id, title, description, url, accent?, accentDark?, accent2?, accent2Dark? }`. `url` is the absolute URL of the guide in that language (pt-BR: `.../<repo>/`, en: `.../<repo>/en/`) because the guides are separate sites. `id` is the guide's repo name and is identical in every language. The accent colors come from each guide's own palette (optional; they are handed to CSS as custom properties).

## How to add a guide card

When a new guide site joins the org, add one entry to `cards` in **every** `site/i18n/<code>/data.js` (translated `title`/`description`, `url` pointing to that language's page of the new guide, accent colors from the guide's palette). Also add the guide's `sitemap.xml` to `site/robots.txt`. `app.js` and the HTML pages need no edit.

## Rules

- The credits statement ("every source consulted is credited on each site") is mandatory in every language. Footer copyright reads `© 2026 GrandArchives.`
- Design follows the org logo: petrol `#12414A` and cream `#F1EBDD` (see the logo files in the org assets). Keep contrast accessible and the layout free of horizontal scroll from 360 px up.
- Branch `main`.
