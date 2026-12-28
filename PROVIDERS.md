# PagerOne Providers

Total active providers: **33** (25 regular and 8 NSFW)

## Anime & Donghua

| Provider | Language | Types |
| :--- | :--- | :--- |
| **AnichinProvider** | `id` | `Anime`, `AnimeMovie` |
| **AnimasuProvider** | `id` | `Anime`, `AnimeMovie`, `Cartoon`, `Movie`, `TvSeries`, `Others` |
| **AnimeIndoProvider** | `id` | `AnimeMovie`, `Anime` |
| **AnimeXinProvider** | `id` | `Anime`, `AnimeMovie` |
| **CA3DProvider** | `id` | `Anime`, `AnimeMovie` |
| **DonghubProvider** | `id` | `Anime`, `AnimeMovie` |
| **KuramanimeProvider** | `id` | `AnimeMovie`, `Anime`² |
| **KuronimeProvider** | `id` | `Anime` |
| **NimegamiProvider** | `id` | `AnimeMovie`, `Anime` |
| **OploverzProvider** | `id` | `AnimeMovie`, `Anime` |
| **OtakudesuProvider** | `id` | `Anime` |
| **SokujaProvider** | `id` | `AnimeMovie`, `Anime` |
| **YunshanIDProvider** | `id` | `Anime`, `AnimeMovie` |

## Movies, Series & Asian Drama

| Provider | Language | Types |
| :--- | :--- | :--- |
| **ArrowTVProvider** | `en` | `Movie`, `TvSeries`⁴ |
| **BlurayUFRProvider** | `id` | `Movie`, `TvSeries` |
| **CinejoyProvider** | `en` | `Movie`, `TvSeries` |
| **DramaIdProvider** | `id` | `AsianDrama`, `Movie` |
| **GfyMultimedxProvider** | `id` | `Movie`, `TvSeries`, `Anime` |
| **IdlixProvider** | `id` | `Movie`, `TvSeries` |
| **LK21Provider** | `id` | `TvSeries`, `Movie` |
| **LayarAsiaProvider** | `id` | `Movie`, `AsianDrama`² |
| **MovieBoxProvider** | `id` | `Anime`, `AnimeMovie`, `Movie`, `TvSeries`³ |
| **NartoDramaProvider** | `id` | `TvSeries`, `Movie`, `Others`¹ |
| **PaheProvider** | `id` | `Movie`, `TvSeries` |
| **PusatFilmProvider** | `id` | `Movie`, `TvSeries` |

¹ Narto Drama includes the AnyReel catalog. Episodes play in-app via the site's HLS streams (local CDN for starshort titles, AnyReel VOD master playlists for imported ones); **Buka di Browser (Narto Drama)** remains available as a fallback for titles that require the site's own consent flow. Search items without a format from the site are marked `Others` until the detail page identifies the format.

² Kuramanime and LayarAsia open saved titles and episodes on their current domains. LayarAsia redirects to `server-2.layar.asia`, where the Cloudflare challenge still needs in-app verification.

³ MovieBox has 10 rankings and 7 category rows. These include recent Korean, Chinese, Indonesian and Western releases, anime, popular films this year, Indonesian films, Thai and Japanese drama, Indonesian dubs and horror. The API's `Anime` genre identifies anime. For both anime and live-action titles, `subjectType` 1 indicates a film and 2 indicates a series.

⁴ ArrowTV v5 checks Cinezo’s HLS playlist directly for movies and episodes. If that fails, the watch page can supply another playlist. ArrowTV skips failed requests and empty playlists.

## NSFW

| Provider | Language | Types |
| :--- | :--- | :--- |
| **HanimeProvider** | `en` | `NSFW` |
| **HotLeakProvider** | `en` | `NSFW` |
| **JavtifulProvider** | `en` | `NSFW` |
| **KissJAVProvider** | `id` | `NSFW` |
| **MissAVProvider** | `id` | `NSFW` |
| **NekopoiProvider** | `id` | `NSFW` |
| **SexTBProvider** | `en` | `NSFW` |
| **SpankBangProvider** | `en` | `NSFW` |

## Catalog and playback fixes (2026-12-27)

All 33 providers received a version bump for shared code changes. The home sections are unchanged.

- Animasu uses the Animation category and country links on each card or detail page. Japan maps to `Anime` or `AnimeMovie`, another listed country to `Cartoon`, and missing country data to `Others` for animation. Other titles use `Movie` or `TvSeries`. The TV path, episode badge or episode list identifies series.
- AnimeIndo remembers entries from its anime movie archive. Donghub remembers cards marked Movie. Both can reuse the last 256 movie URLs on detail pages. A saved URL opened without this context can still default to `Anime`. Donghub returned HTTP 403 during verification.
- CA3D and Hanime paginate cached search results. YunshanID shares a five-minute home catalog across rows and reuses the site's format for matching search IDs when available.
- GfyMultimedx, LK21, Nimegami and Sokuja report playback success only when a video link reaches the callback. MovieBox stops after a valid empty search result. Donghub and Kuramanime stop following repeated episode pages.

## Search and playback updates (2026-12-26)

Animasu, BlurayUFR, Donghub, Oploverz, Pahe, MovieBox, LK21 and Nekopoi now request search results one page at a time. MovieBox follows the API pager. LK21 requests another page while the API returns results; its live pagination still needs verification.

Anichin, AnimeXin and Oploverz use the Movie badge in search and on the home screen. Anichin and AnimeXin also accept direct HLS, MP4 and WebM sources from CDNs. ArrowTV submits playlists independently of subtitle completion.

## Home-screen refresh

The refresh updated **18 of the 32 providers available at the time**. Rows use public catalog listings, site filters, or the site's own homepage panels.

| Providers | Home-screen changes |
| :--- | :--- |
| Anichin, AnimeXin, Donghub, Oploverz | Recently added titles, popularity, status and movie filters, and genre rows. Donghub keeps its native Popular Today panel. |
| AnimeIndo, Otakudesu | Genre archives alongside the existing episode, movie, or status listings. |
| Kuramanime, Nimegami, Sokuja | Latest updates, recent releases, and genres. Popularity comes from site sorting or Sokuja's weekly panel. |
| Kuronime | Updated episode and anime archive cards for the current site layout. Episode links use the site's numbered episode list. Playback for the new layout is not verified. |
| CA3D, YunshanID | Next pages from the catalog data already returned by the site. Short rows stop after the last item. |
| DramaId, LayarAsia | Film, genre, and regional browsing. LayarAsia also has release, popularity, and status filters. |
| BlurayUFR, Pahe | Genre archives and pagination from the site's catalog links. |
| PusatFilm, Idlix | PusatFilm uses the site's recent episodes, new additions, and trending panels, plus movie, series, and genre archives. Idlix paginates its movie and series API lists independently. |

Movie badges distinguish movie entries in Anichin, AnimeXin, Oploverz, and Kuramanime. DramaId uses its `FILM` badge; PusatFilm and Idlix use the site's movie and series paths or API lists. Provider type declarations are unchanged.

### Verification still pending

- GfyMultimedx, HotLeak, Javtiful, KissJAV, LK21, MissAV, SexTB, and SpankBang did not return a verifiable homepage catalog from the verification environment. Their home screens are unchanged.
- Animasu's playback and search entries with incomplete metadata still need device checks. ArrowTV and Cinejoy keep their TMDB-based rows. Hanime and Nekopoi keep their existing rows because new listings or pagination could not be verified.
