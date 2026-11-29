# Changelog

All notable changes to PagerOne providers and repository configuration are documented in this file.

## [2026-11-29]
### Added
- `.agent/rules/cloudstream-provider-standards.md` defining CloudStream provider standards and documentation rules.
- `PROVIDERS.md` separating the full provider list from `README.md`.
- `docs/index.html` for GitHub Pages (`troublescope.github.io/PagerPlugin/`) CloudStream3 one-click install redirect.
- Telegram community link (`https://t.me/deltaDiscuss`) in `README.md`.

### Changed
- **PaheProvider**: Fixed `listNodes()` selector priority (`article.item-list` before `li.timeline-post`), fixed `getMainPage()` pagination, and extended `mainPage` to 12 categories.
- **NimegamiProvider**: Updated `mainPage` and `getMainPage()` to use working SSR endpoints (`/anime/`, `/`, `/category/action/`) and switched `search()` to `/api/anime-search/`.
- **CI (`build.yml`)**: Switched `builds` branch committer identity from `actions@github.com` to `Troublescope` and added public docs sync to `troublescope/PagerPlugin`.

### Removed
- **RebahinProvider**: Dropped due to unreachable upstream (`https://139.59.197.199` timed out).
