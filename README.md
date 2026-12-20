# Fankrits Adblock

Adblock filter list and userscripts for removing banner, floating, popup, gambling, and tracking ads on Thai manga, manhwa, doujin, anime, and movie sites.

## Files

| File | Description |
| --- | --- |
| [`adblock-list.txt`](./adblock-list.txt) | uBlock Origin / AdGuard filter list (cosmetic + network rules). **Recommended.** |
| [`adblock-from-list.user.js`](./adblock-from-list.user.js) | Auto-generated userscript containing all cosmetic rules from `adblock-list.txt`. |
| [`manga-ad-remover.user.js`](./manga-ad-remover.user.js) | Extra DOM/popup/cloaked-link remover for `speed-manga.com`, `god-manga.com`, and `go-manga.com`. |

## How to Use

### Option 1: Filter List (Recommended)

Blocks both **page elements (cosmetic)** and **ad/tracker domains (network)**.

Raw filter list URL:

```text
https://raw.githubusercontent.com/Fankrits/adblock/main/adblock-list.txt
```

- **uBlock Origin**
  1. Open uBlock Origin **Dashboard** → **Filter lists**.
  2. Scroll to **Custom** → check **Import...**.
  3. Paste the raw URL above and click **Apply changes**.
- **AdGuard**
  1. Open **Settings** → **Filters** → **Custom filters** (or **User rules** → **Add filter**).
  2. Add the raw URL above and enable auto-update.
- **Brave Shields**
  1. Go to `brave://settings/shields/filters`.
  2. Under **Add custom filter lists**, paste the raw URL above and click **Add**.

### Option 2: Userscripts

Use this if you don't run a filter-list adblocker (cosmetic rules only, except extra popup/DOM cleanup in `manga-ad-remover.user.js`).

1. Install [Tampermonkey](https://www.tampermonkey.net/) or [Violentmonkey](https://violentmonkey.github.io/).
2. Open either raw link and click **Install**:
   - All cosmetic rules: https://raw.githubusercontent.com/Fankrits/adblock/main/adblock-from-list.user.js
   - Extra cleanup for `speed-manga.com`, `god-manga.com`, `go-manga.com`: https://raw.githubusercontent.com/Fankrits/adblock/main/manga-ad-remover.user.js

## Supported Websites (68 cosmetic domains + network protection)

### Verified Manga & Manhwa Sites (Audited Dec 2026)

| Website | What is removed |
| --- | --- |
| `dark-manga.com` | Top gambling banner grid, floating bottom/side banners |
| `flash-manga.net` | Header gambling banners and redirect links |
| `manga-lc.net` | Gambling/adult/site-sale sidebar widget, `images-delivery.com` banners, `comicgo.to` reader promos |
| `mangablackcat.com` | Bottom sticky ad strip, inline gambling grid, sponsored links, `/akjsoa/` ad images |
| `manghaha.com` | Gambling banner header slot, fixed ad slot, `miku-doujin.com/pic/` banners |
| `mgeko.cc` | Pubadx, Onclicka, A-Ads banners/overlays, popunder/push/tracker scripts & pixels |
| `nano-manga.com` | Top gambling banner grid, bottom/side sticky overlays |
| `niceoppai.net` | Top & sidebar gambling banners, chapter top ads, inline reader ad links |
| `speed-manga.com` | Floating sticky ads (`.tt_bfx`), base64-cloaked ad links, `.kln`, `.dessert-frame`, trackers (chapter links preserved) |
| `tanuki-manga.net` | Gambling banner block (`.ads`) |
| `toon-y.com` | A-Ads iframes and partner referral banners (chapter CDN preserved) |
| `up-manga.com` | Top gambling banner grid, floating bottom/side banners |

> `go-manga.com`, `slow-manga.net`, `asurascans.com`, `1668manga.com`, and `mangadex.org` could not be audited live (ISP block or anti-bot challenge). `nekopost.net`, `bkkmanga.com`, and `mangathailand.com` had no rendered ads when checked.

### Verified Anime Streaming Sites (Audited Dec 2026)

| Website | What is removed |
| --- | --- |
| `ahdzero.com` | Gambling banner grid, player-area banner stack, floating overlay, gambling redirects (`img-cdn.shirokami.me/ads/` path-scoped; video player preserved) |
| `anifume.com` | PopAds & Adscore popunder/fingerprinting scripts (`displayvertising.com`, `adsco.re`; video CDN preserved) |
| `anime-masterx.com` | 34 gambling banners, 3 fixed `.banner-close` overlays, inline promo links (social icons & player preserved) |
| `anime-seven.com` | Top/player gambling banners and `/pic/webp/` ad images (video player & FB widget preserved) |
| `anime-th.com` | Gambling pre-roll MP4 host (`googles.video/...`), `whos.amung.us` tracker, player ad overlay/badge on `streaming.tonytonychopper.com` (`.skip-btn` kept visible) |
| `anime108z.com` | Banner grid (`aside.ad`), sidebar/below-player ad slots, sponsored links (3-column grid & `main.108player.com` player preserved) |
| `anime5d.com` | `.kln` banners, floating side/bottom bars, in-player overlay, `/banner/` ad CDN (video stream & posters preserved) |
| `animemomo.com` | `.promo-zone` / `.site-promo` gambling banners and sponsored links (player preserved) |
| `animeruka.com` | Gambling banner grids, sticky bottom/side floating overlays (incl. inline `!important`), `manage.player24k.com` ad API (player & server tabs preserved) |
| `fairyanime.net` | `#kosana` banners, floating side/catfish bars, PopAds/Adscore scripts, `streaming.tonytonychopper.com/ads/` (video `/playback/` preserved) |
| `hit-anime.com` | `#head_ads` gambling banners, `#ads_bottom` sticky overlay, `.adsend`, gambling redirects (`#navbar` & `#fb-share` preserved) |

> `anime-sugoi.com`, `animeyuzu.com`, `animewaku.com`, `anime108.com`, and `animeseven.com` were ISP-blocked on this network; `animekimi.com` and `anichin.cafe` did not resolve; `anime-waku.com` and `anime-zuzu.com` (`suba-anime.com`) were gated by anti-bot verification.

### Other Covered Manga, Manhwa & Doujin Sites

`108read.com`, `cat300.com`, `cats-translator.com`, `catzaa.com`, `doujin69.com`, `expmanga.com`, `flash-manga.com`, `go-manga.com`, `god-doujin.com`, `god-manga.com`, `haremmanga.net`, `inu-manga.com`, `kapimanga.com`, `lami-manga.com`, `makimaaaaa.com`, `manga-sugoi.com`, `manga-titans.com`, `manga-uptocats.com`, `mangafin.me`, `mangauptocats.com`, `mangauptocats.net`, `manhuakey.com`, `manhwathailand.com`, `mawtoload.com`, `meerkat-doujin.net`, `moodtoon.com`, `murim-manga.com`, `nabee-manga.com`, `ntr-manga.com`, `oredoujin.com`, `oremanga.net`, `ped-manga.com`, `popsmanga.com`, `rose-manga.com`, `sixmanga.com`, `slow-manga.com`, `spy-manga.com`, `tanuki-manga.com`, `thaimanga.net`, `toomtam-manga.com`, `toonhunter.com`, `wasabith.com`

### Anime, Series & Movie Sites

`anime-sugoi.com`, `animeyuzu.com`, `baan-series.co`, `moviethai.com`, `streaming.tonytonychopper.com` (embed player ad overlay/badge)

### Network Rules

`adblock-list.txt` also blocks known ad networks, popunder/push trackers, link shorteners, gambling redirect domains, and path-scoped ad image CDNs (without blocking legitimate manga image hosts).
