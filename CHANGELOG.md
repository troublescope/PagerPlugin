# Changelog

All notable changes to PagerOne providers and repository configuration are documented in this file.

## [2026-12-29]
### Fixed
- ArrowTV v5 checks Cinezo’s HLS stream before opening a WebView. If the player tries an unavailable stream, ArrowTV keeps looking for a valid playlist. Subtitle lookup still runs in parallel.

## [2026-12-27]
### Fixed
- GfyMultimedx, LK21, Nimegami and Sokuja count emitted video links when reporting playback success. Nimegami and Sokuja share an episode data parser for saved links. Optional requests propagate cancellation, and Cinejoy limits simultaneous season requests to four.
- Search and catalog pagination now match the requested filters. Donghub and Kuramanime stop on repeated episode pages. MovieBox skips ranking requests when a search returns no matches.
- Animasu uses category, country and episode information to distinguish films, series and animation. AnimeIndo and Donghub retain recent movie labels on detail pages. Provider metadata now reflects the types each provider emits.
- The installer displays clean type badges and labels its counter as install clicks. Hanime is listed in English.

### Changed
- All 33 provider versions increased by one for shared changes. CA3D and Hanime paginate cached searches, Sokuja encodes special characters, and YunshanID reuses its homepage catalog for five minutes.
- Builds use a checksum-pinned CloudStream API and an explicit edition list. Pull requests run tests and metadata checks. Releases validate both manifests and their files, record the source revision and then sync documentation.

## [2026-12-26]
### Changed
- Anichin v9 and AnimeXin v7 recognize direct media links and movie search badges. Oploverz v3 uses Android-compatible Base64 decoding and preserves movie types across listings, search and details.
- ArrowTV v3 releases its WebView on cancellation and reports the playlist while subtitle lookup finishes. CA3D v3 and YunshanID v3 share their host resolvers.
- GfyMultimedx v3 preserves numbers in titles. BlurayUFR v3 recognizes Episode, Ep and Eps labels.
- Animasu v3, BlurayUFR v3, Donghub v5, Oploverz v3, Pahe v5, LK21 v2 and Nekopoi v2 support paginated search. MovieBox v6 serializes search terms as JSON and requests a single page per search call.
- AnimeIndo v4, Kuronime v4, Otakudesu v5 and MissAV v3 encode special characters in search terms.
- The CloudStream Gradle plugin is pinned to revision `32895aedb6`. CI runs unit tests before packaging. Documentation updates use a separate workflow.

## [2026-12-25]
### Changed
- **KuramanimeProvider** (`v4`) now uses `v21.kuramanime.bet` for saved links and reads both JSON and plain-text stream tokens. Home and paginated search share the desktop catalog layout and its movie badges.
- **LayarAsiaProvider** (`v4`) moves saved links to `server-2.layar.asia` and uses CloudStream's Cloudflare interceptor for site pages.
- **MovieBoxProvider** (`v2`) expands the home screen from 3 to 17 rows using rankings and category filters. Pagination follows the API pager. The Anime genre and subject type distinguish anime films, anime series, and live-action titles.

These changes adapt the December 20 updates from [nonton-indo](https://github.com/ExtremeBoyGG/nonton-indo/commits/main/) (#28, #29, #30).

## [2026-12-06]
### Changed
- **NartoDramaProvider** (`v2`): Implemented in-app playback. `loadLinks` now reads the watch page's embedded `episodeItemsRaw` payload and emits the site's HLS streams — local CDN media playlists for starshort titles (verified 720x1280 H.264 `-sd` renditions) and AnyReel VOD master playlists split into labelled 480/720/1080 variants. Dead playlists are skipped by preflight; **Buka di Browser (Narto Drama)** stays as a fallback action.
- **Codebase audit (see `ANALYSIS.md`)**: `loadLinks` in Animasu (`v2`), AnimeIndo (`v3`), Donghub (`v4`), Kuramanime (`v3`), Kuronime (`v3`), LayarAsia (`v3`), Otakudesu (`v4`), Pahe (`v4`), and `:common` `BaseDooPlay` now return whether any link was actually emitted instead of unconditional `true`, so CloudStream can fall back to other servers. Removed NPE-prone `!!` in ArrowTV (`v2`) and Cinejoy (`v6`).
- **`:common` & CinejoyProvider** (`v6`): TMDB API key consolidated into the single `TmdbHelper.API_KEY`; Cinejoy no longer carries its own key (the retired key remains in git history/old artifacts — revoke at TMDB if desired). Verified with unit tests + `compileDebugKotlin` locally.
## [2026-12-05]
### Added
- **NartoDramaProvider** (`v1`): Added the Indonesian Narto Drama catalog, AnyReel rows, paginated search, and numbered episodes. The **Buka di Browser (Narto Drama)** action opens the official watch page so viewers can complete the site's playback consent there.

### Changed
- Expanded website-backed home rows across 18 providers, including release and popularity filters, genres, regional archives, and curated homepage panels. See [PROVIDERS.md](PROVIDERS.md#home-screen-refresh) for coverage and verification gaps.
- Added shared home pagination helpers. Catalog rows follow the site's pager or API metadata; CA3D and YunshanID page through the catalog returned by the site. Fixed panels stop without repeating page one.
- Updated home card selectors for Kuronime and Otakudesu, and restored Kuronime's episode list from the current detail layout. Movie formats use verified card badges where available.
- Bumped Anichin to `8`, AnimeXin to `6`, Donghub, DramaId, Otakudesu, Pahe, PusatFilm, and Sokuja to `3`, and AnimeIndo, BlurayUFR, CA3D, Idlix, Kuramanime, Kuronime, LayarAsia, Nimegami, Oploverz, and YunshanID to `2`.

## [2026-11-30]
### Added
- Separated **Regular** (`repo.json` → `plugins.json`) and **NSFW** (`repo-nsfw.json` → `plugins-nsfw.json`) builds via `-PbuildFlavor=all|regular|nsfw` in `settings.gradle.kts` and `.github/workflows/build.yml`.

### Changed
- **CinejoyProvider**: Added HLS master playlist audio track detection & language badges (`EN Dub`, `JA Orig`, etc.), normalized subtitle language labels, relaxed embed check, and bumped version to `5`.
- **GfyMultimedxProvider**: Fixed `getMainPage()` selector (`a.web-media-link`) to exclude hero CTA buttons, added `a.result-card` parsing in `search()`, deduplicated/sorted episodes, and bumped version to `2`.
- **`:common` & Providers**: Populated `Episode.episode` (and `season` where applicable) and sorted episodes in `BaseAnimeStream`, `BaseDooPlay`, `AnichinProvider` (v7), `AnimeXinProvider` (v4), and `HotLeakProvider` (v2) so CloudStream3's **Next Episode** button works.
- **`BaseAnimeStream` & `AnimeXinProvider`**: Prioritized `<option>` server labels, canonicalized Dailymotion URLs before candidate deduplication, and deduplicated emitted links by `(source, name, quality)` to prevent duplicate stream servers (`AnimeXinProvider` v5).
- **Install Page (`docs/index.html`)**: Redesigned mobile-friendly layout with seamless `#050507` background matching the PagerOne logo, Regular/NSFW edition toggle, removed auto-redirect, and added collapsible **Providers** & **Changelog** sections.

### Removed
- **SemiRebahinProvider**: Dropped from repository.

## [2026-11-29]
### Added
- **`:common`**: Added `Odysee` extractor (`odysee.com` / `player.odycdn.com`) and VidHide mirror extractors (`vidhidepro.com`, `vidhidevip.com`, `vidhidepre.com`, `dhtpre.com`, `peytonepre.com`, `smoothpre.com`, `movearnpre.com`) in `registerAnimeExtractors()`, plus `Playmogo` registration.
- **CinejoyProvider**: Added `https://cinejoy.pk` movie and TV series provider with TMDB catalog/search/metadata, `lumen-gate-v2` (`api2.wing.st`) encrypted stream resolution, multi-server playback, and WebVTT subtitles.
- **AnimeXinProvider**: Added `https://animexin.dev` donghua/anime provider extending `BaseAnimeStream` from `:common`.
- **SpankBangProvider**: Ported from `Kraptor123/Cs-GizliKeyif` (`SpankBang`), configured for `https://spankbang.com` with curated `mainPage` sections, fixed search pagination, MP4/M3U8 extraction, and `SubtitleCat` lookup.
- **HotLeakProvider**: Ported from `Kraptor123/Cs-GizliKeyif` (`HotLeak`), configured for `https://hotleak.vip` with English creator `mainPage` tabs, batched episode loading, and `TvSeries` playback.
- **SexTBProvider**: Ported from `Kraptor123/Cs-GizliKeyif` (`SexTB`), configured for `https://sextb.net` with expanded `mainPage` sections (Latest Updates, New Releases, Most Viewed, Most Liked, English Subtitle, Uncensored, Uncensored Leaked, Amateur, Reducing Mosaic), fixed query-param pagination, `F4Stream` extraction, and `SubtitleCat` lookup.
- **JavtifulProvider**: Ported from `Kraptor123/Cs-GizliKeyif` (`Javtiful`), configured for `https://javtiful.com` with curated `mainPage` sections, ticket-based playback API, and `SubtitleCat` lookup.
- **`:common`**: Added shared `SubtitleCatHelper`, `CommonUtils.DESKTOP_USER_AGENT`, `CommonUtils.browserHeaders()`, and `Element.firstImageUrl()`.
- **KissJAVProvider**: Added `https://kissjav.li` provider with paginated categories, search, `flashvars` base64 MP4 extraction, and `SubtitleCat` subtitle lookup.
- **MissAVProvider**: Ported from `Kraptor123/Cs-GizliKeyif` (`MissAV`), configured for `https://missav.ws` with Indonesian (`/id/`) endpoints, `surrit.com` M3U8 extraction, and `SubtitleCat` subtitle lookup.
- `.agent/rules/cloudstream-provider-standards.md` defining CloudStream provider standards and documentation rules.
- `PROVIDERS.md` separating the full provider list from `README.md`.
- `docs/index.html` for GitHub Pages (`troublescope.github.io/PagerPlugin/`) CloudStream3 one-click install redirect.
- Telegram community link (`https://t.me/deltaDiscuss`) in `README.md`.

### Changed
- **AnichinProvider & AnimeXinProvider**: Fixed Odysee, VidHide mirror, and Playmogo unpacking in `BaseAnimeStream` (`isPrimaryPlaybackHost` now preserves server labels) and `VideoCandidateUtils`; registered `registerAnimeExtractors()` in `AnimeXinPlugin`; bumped versions (`AnichinProvider` v5, `AnimeXinProvider` v2).
- **`:common` & Anime Providers**: Added `CommonUtils.labeledCallback` and wired it into `BaseAnimeStream`, `DonghubProvider`, `SokujaProvider`, and `OtakudesuProvider` so `loadExtractor` links preserve server/subtitle labels (e.g. EN Sub vs ID Sub) without duplicate or placeholder names; bumped versions (`AnichinProvider` v6, `AnimeXinProvider` v3, `DonghubProvider` v2, `SokujaProvider` v2, `OtakudesuProvider` v2).
- **`:common` & CinejoyProvider**: Added `OpenSubtitlesHelper` (`opensubtitles-v3.strem.io`) for external multi-language subtitles (prioritizing Indonesian & English) in `CinejoyProvider`, formatted caption language names, and bumped version to `4`.
- **CinejoyProvider**: Added `Origin: https://cinejoy.pk` stream headers (fixing `Nebula`), added HLS master/variant preflight check to skip dead upstream links (e.g. `Sirius` `404`/timeout), and bumped version to `3`.
- **MissAVProvider & KissJAVProvider**: Refactored to reuse `SubtitleCatHelper` from `:common`, bumped versions to `2`.
- **PaheProvider**: Fixed `listNodes()` selector priority (`article.item-list` before `li.timeline-post`), fixed `getMainPage()` pagination, switched `TV Shows` to `/category/tv-drama`, removed `TV Pack`, and bumped version to `2`.
- **PusatFilmProvider**: Fixed `getMainPage()` pagination format (`/page/$page` instead of `&page=$page`) so scrolling loads next pages instead of looping page 1, and bumped version to `2`.
- **NimegamiProvider**: Updated `mainPage` and `getMainPage()` to use working SSR endpoints (`/anime/`, `/`, `/category/action/`) and switched `search()` to `/api/anime-search/`.
- **CI (`build.yml`)**: Switched `builds` branch committer identity from `actions@github.com` to `Troublescope` and added public docs sync to `troublescope/PagerPlugin`.

### Removed
- **RebahinProvider**: Dropped due to unreachable upstream (`https://139.59.197.199` timed out).
