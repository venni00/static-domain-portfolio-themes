# Static Domain Portfolio — themes

Two original portfolio themes inspired by Anemone and Risotto, and seven original reusable parking themes. These are independent HTML/CSS designs, not copies or ports of the original Hugo/Zola source. Inspired by https://github.com/Speyll/anemone and https://github.com/joeroe/risotto.

## Install / publish (iOS / Working Copy)

Publish the core `v1.0.0` release first. Import the themes files into the sibling repository, commit and push to `main`. Run **Initialize or publish release** in GitHub Actions. It generates and commits the lockfile, tests the theme contracts, renders all themes against the pinned core and publishes `v1.0.0`. For later releases, edit the package version first. The optional repository variable `SDP_CORE_REF` selects a compatible core release tag; default is `v1.0.0`. Pull the bot's lockfile commit into Working Copy.

## Add a theme

Copy an existing directory under `parking/` or `portfolio/`. Change its directory name and `theme.yml` id to match (lowercase letters/numbers/hyphens). Edit `index.ejs` and `style.css`. Optional `assets/` files in the theme are published under `./assets/theme/assets/`; reference from CSS with `url(assets/...)` or from HTML with `./assets/theme/assets/...`. Use only static include paths. Avoid third-party scripts/fonts unless you intentionally adjust the Worker CSP. All content inserted via `<%= ... %>` is escaped. Reserve `<%- ... %>` for trusted static includes.

Each `theme.yml` must include `id`, `name`, `type` (`portfolio` or `parking`) and `api_version: 1`.

### Template contract

All templates receive `view` containing `title`, `language`, `canonical`, `description`, `siteTitle`, `portfolioHref`, `appearance`, `palette`, `appearanceToggle`, `showPortfolioLink`, `contact`, `preview`, `isPortfolio`, `logo`, `favicon` and `priceText`. Parking also receives `name`, `status`, `statusText`, `tagline`, `tags`; portfolio receives sanitized `domains`, `tags`, `tlds`, `filters`.

Use `_shared/head.ejs` and `_shared/footer.ejs` (footer closes body/html). Parking templates must include `_shared/parking-details.ejs`, which includes `_shared/price.ejs` and `_shared/contact.ejs`. Portfolio templates must include `_shared/domain-list.ejs`, `_shared/filters.ejs` and `_shared/contact.ejs`. If you design a different layout, preserve these functional contracts and data attributes. Shared components live in `shared/` and are copied into each staged root by the core. Keep all assets local. Check licenses before importing any new template.

## Preview

From the deployment repository, with this repository checked out next to it:

```sh
npm run themes -- --themes ../static-domain-portfolio-themes
```

Open http://127.0.0.1:4173/. The gallery is local only and uses example prices; no live contact is performed. To publish a new theme from iOS, update the package version, push, run Initialize or publish release, then run Initialize or update dependencies in the deployment repository with the new themes tag.
