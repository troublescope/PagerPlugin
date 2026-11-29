# Changelog

All notable changes to PagerOne providers and repository configuration are documented in this file.

## [2026-11-29]
### Added
- **KissJAVProvider**: Added `https://kissjav.li` provider with paginated categories, search, `flashvars` base64 MP4 extraction, and `SubtitleCat` subtitle lookup.
- **MissAVProvider**: Ported from `Kraptor123/Cs-GizliKeyif` (`MissAV`), configured for `https://missav.ws` with Indonesian (`/id/`) endpoints, `surrit.com` M3U8 extraction, and `SubtitleCat` subtitle lookup.
- `.agent/rules/cloudstream-provider-standards.md` defining CloudStream provider standards and documentation rules.
- `PROVIDERS.md` separating the full provider list from `README.md`.
- `docs/index.html` for GitHub Pages (`troublescope.github.io/PagerPlugin/`) CloudStream3 one-click install redirect.
- Telegram community link (`https://t.me/deltaDiscuss`) in `README.md`.

### Changed
- **PaheProvider**: Fixed `listNodes()` selector priority (`article.item-list` before `li.timeline-post`), fixed `getMainPage()` pagination, switched `TV Shows` to `/category/tv-drama`, removed `TV Pack`, and bumped version to `2`.
- **PusatFilmProvider**: Fixed `getMainPage()` pagination format (`/page/$page` instead of `&page=$page`) so scrolling loads next pages instead of looping page 1, and bumped version to `2`.
- **NimegamiProvider**: Updated `mainPage` and `getMainPage()` to use working SSR endpoints (`/anime/`, `/`, `/category/action/`) and switched `search()` to `/api/anime-search/`.
- **CI (`build.yml`)**: Switched `builds` branch committer identity from `actions@github.com` to `Troublescope` and added public docs sync to `troublescope/PagerPlugin`.

### Removed
- **RebahinProvider**: Dropped due to unreachable upstream (`https://139.59.197.199` timed out).
