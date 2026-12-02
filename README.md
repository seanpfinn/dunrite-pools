# Dunrite Pools — redesign proposal

[![Dunrite social preview: the Dunrite arch springs up with a golden-hour pool inside, "It's going to be Dunrite." rises, the Since 1968 seal stamps in and counts the years, a ticker runs the services, and the mobile tab bar rises last](og/og-preview.gif)](og/og-video.mp4)

<sub>Social preview video, 1200×630 at 60 fps. Click for the full-quality mp4.</sub>

A single-file concept homepage for **dunritepools.com**, the website of Dunrite Pools, a family-owned Long Island pool builder, service company and pool store at 3510 Veterans Memorial Highway, Bohemia, NY 11716 (since 1968; (631) 585-1618, dunritepools@gmail.com). Replaces the current Squarespace site.

## Concept

**Look for the arch.** Dunrite's storefront on Veterans Highway has one unmistakable feature: a big dark-teal arch over the door, the same teal as the live site's header. The redesign makes that arch the frame for everything: the hero pool, every gallery photo, the renovation steps and the store itself ("Look for the arch.").

- **Hero:** the client's own golden-hour photo of a 16x36 rectangle sits inside the arch, with slow water-caustic light drifting across the pool. Headline in their own voice ("assurance that the job is going to be DUNRITE"): **It's going to be *Dunrite.*** A gold "Since 1968" seal stamps in and counts the years (computed from the date).
- **Liner studio (set piece, near the end):** every gallery photo on the live site is captioned by its Loop-Loc liner, so the studio lets visitors pick a shape (Rectangle 16×36, Roman end 16×34, Kidney 15×27, Freeform 21×34, all sizes from their builds) and one of six liners their customers chose, then watch the pool **fill with water** from the deep end, caustics and all. Each liner lists the towns where Dunrite built with it (aggregated, no customer names) and links a real Dunrite photo. It plays when scrolled into view; colors are labeled approximate.

**Carried over from the live brand:** the logo (electric blue serif "DUNRITE" with a white offset and gold script "Pools", rebuilt as vector paths), the header/arch teal `#222E2E`, logo blue `#0808F5` (tuned to `#1C2BE8`/`#2F3CF0`) and gold `#F2BC0F`, and the storefront arch.

**Type:** Roboto Serif (variable, wide 112–118 at 750–800 for display; a sturdy low-contrast serif that echoes the logo's Clarendon-style "DUNRITE"; italic 600 gold accents echo the script "Pools") + Hanken Grotesk for body and UI. The live site uses Typekit Calluna/Atrament/Europa.

**Page order:** hero → proof band → backyards gallery (13 real builds) → "What brings you in?" situation tabs → renovation, start to finish → the store → liner studio → financing → FAQ → visit (hours with today highlighted, store photo, consultation form) → footer.

## Audit summary (live site, December 2026)

1. **A main-menu page is password-locked.** "Inground Construction" (`/pool-renovations-1`) returns 401, so anyone clicking it from the nav hits a login wall. The slug also says "renovations".
2. **No meta descriptions and a logo-only share preview.** The homepage title is just "Dunrite Pools" with no description; inner pages have none either (the contact page's is "Contact Us"). The OG image is the 922×293 logo JPG over `http://`.
3. **The announcement bar is three weeks stale.** It still says the store will be closed Tuesday, November 10th.
4. **The coupons page is empty.** "Coupons & Promotions" has a heading and nothing else, but the homepage pushes "Click Here for Coupons".
5. **Broken link:** "Learn all the newest from Hayward by clicking here" goes to `/hayward` (404).
6. **"Since 1968" is buried.** The strongest trust fact (family owned since 1968, PHTA Certified Building Professionals) appears only on the Inground Pools page, not the homepage.
7. **Customer surnames in image filenames.** Dozens of gallery images are published as `[surname]+[town].jpg`; several captions are raw filenames ("semi pics 1.jpg", "IMG_5348 (2).jpg", "Fleming semi side view.jpg").
8. **Heading structure:** two empty `h1`s in the header plus an `h1` per store card; social icon links are labeled "Keith Beebe on Facebook" and "Keith".
9. **Typos:** "Sheer Decent" (descent) on several captions, "winter wonterland", "Visit our Christmas Stoppe", "Mosiac", "Portifino", "Carribean".
10. **Stale policy copy:** the delivery policy still cites COVID-19 contactless procedures; the privacy policy cites the California Electronic Communications Privacy Act.
11. **IA:** "Services" lives under "Our Store"; four financing partners are a nav dropdown with no explanation; equipment brands get six nav items. The Christmas Shoppe lives on a separate domain.
12. **Contact:** the contact page promises an "online inquiry" but has no visible form; the address and phone are only in the footer; a Gmail address is the business email; "Powered by Squarespace" in the footer.
13. **No structured data** (LocalBusiness, hours, FAQ).

## What's in the redesign

- Production `<title>`, description, robots, canonical, OG/Twitter with video, icons, manifest, and one JSON-LD `@graph` (WebSite, WebPage, ImageObject, VideoObject, LocalBusiness with hours, areaServed and service catalog, FAQPage matching the on-page FAQ). No review markup.
- Situation tabs (new pool / needs work / open-close-fix / the store), with hero chips that open the matching tab; arrow, Home and End keys; horizontal swipe row on phones.
- Gallery of 13 real builds (only images with neutral filenames), renovation in four of their own photos, store cards (water testing with the $6-off Liquid Shock rule as a 3-step line, cleaner and in-store repairs, installs, toys, Christmas Shoppe flagged in season), financing cards linking each lender's Dunrite page, 8-question FAQ from site facts, hours with today highlighted in New York time.
- Consultation form (demo handler) plus call buttons everywhere.
- **Mobile tab bar** (≤980px): D monogram · Pools · Liners · Call · **Free consult** pill ("Consult" under 430px), scroll-spy on Pools and Liners; rises after the hero settles and stays visible through the footer.

## Spacing, type, accessibility & performance

- Spacing tokens 8/12/16/24/32/48/64px, section padding `clamp(64px,9vw,112px)`; `--lh-body:1.65`, `--lh-tight:1.06`, `--track-label:.12em`.
- Gold `#F2BC0F` is a fill and dark-section accent only; on paper, gold text uses `#7A5800`. Blue text `#1A27C9` on paper.
- **axe-core (WCAG 2.2 AA + best practice): 0 violations at 1440 and 390.** Skip link, labeled utility `aside`, working mobile menu (Escape returns focus), 44px controls, focusable swipe regions, `fieldset`/`legend` chips, `aria-pressed` studio controls, `aria-live` readout, reduced motion respected (studio shows the filled pool).
- One `backdrop-filter` (header), one rAF scroll handler using `getBoundingClientRect()`, the studio's canvas loop runs only while on screen. Images hotlink the Squarespace CDN with `format=` sizes in `srcset`.
- Load sequence: header slides down → headline lines rise from padded masks → lede, CTAs, chips → arch springs up → seal stamps in → tab bar rises. Gated on `load` + fonts + 250ms with a 4s fallback.
- Verified at 1440, 390 and 360px: no horizontal overflow, no console errors.

## Notes before launch

- **Logo:** rebuilt as vector from the live logo (Roboto Serif Extra Bold Expanded + Great Vibes) — close but not the master file. Swap in Dunrite's original vector (one `<symbol id="brand-logo">`, reused everywhere) and regenerate the icons.
- **Images** are Dunrite's own, hotlinked from their Squarespace CDN. Move them to the new host at launch and rename files without customer surnames. `og/og-hero.jpg` is a copy of their hero photo.
- **No invented claims.** Every fact comes from the live site. Liner swatches are drawn approximations and say so.
- **Confirm before launch:** seasonal store hours, whether the Christmas Shoppe months are Nov–Dec (the "season" tag shows then), whether the password-locked construction page should exist, and current coupons.
- **Form:** demo submit handler; wire it to the store inbox (Formspree or a serverless function).

## Files

- `index.html` — the page (inline CSS/JS; Google Fonts is the only external dependency besides the client's image CDN)
- `logo.svg`, `favicon.svg`, `apple-touch-icon.png`, `icon-192.png`, `icon-512.png`, `site.webmanifest`
- `og/og-video.html` — 1200×630 composition driven by a deterministic `render(t)`; `og/og-video.mp4` (8 s, 60 fps H.264); `og/og-image.jpg` (final frame); `og/og-preview.gif`

## Social preview & metadata

Live preview: **https://dunrite-pools.vercel.app/**. `og:url` and the canonical point at the preview deploy so Facebook and LinkedIn scrape it rather than the old site. At launch, find-and-replace `https://dunrite-pools.vercel.app/` with `https://www.dunritepools.com/` across `index.html` and re-run the Facebook Sharing Debugger.
