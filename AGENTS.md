# ApkNitro — AGENTS.md

Standing rules for any agent working on this site. These come from the
debated decisions in `apknitro-brand/BUILD-PLAN.md`; do not re-debate them
in a task, follow them.

## Redesign rule (user-stated 2026-11-25)
Before starting ANY redesign, research how to do it the better way
first — never ship generic AI-slop defaults. Research first, then
build. Applies to every redesign (header, hero, carousel, etc.).
The hero research in `research_notes/apknitro-hero-design.md` is the
example of the right order.

## Stack
- Static HTML generated from data. No framework, no build step on the host.
- `src/data/apps.json` is the single source of truth. Edit it, run
  `node src/generate.js`, redeploy `dist/`. That is the whole update process.
- Vanilla CSS with design tokens. Vanilla JS, own code under 15 KB.
- Page budget ≤1 MB. Total JS ≤50 KB gzipped. No render-blocking JS
  except the tiny theme snippet in `<head>`.
- Download is a plain `<a>` link that works with JS off. No countdown,
  no interstitial, no pop-up, no ad-gate, no account wall.

## Palette and type
- Nitro Red #E10600 (dark-mode red text #FF3B46), Midnight Navy #0B1B30,
  off-white #F7F8FA, near-black #0E1116, Verified Green #16A34A (icon/dot
  only; badge text #15803D), Amber #D97706 (icons/large text only),
  error body text #92400E, metadata #475569, dark metadata #9AA7BD.
- Display: Montserrat ExtraBold Italic. Body/UI: Inter. Google Fonts
  only (`display=swap`, needed weights). No local font files in the site.
- ALL colours live in `src/css/tokens.css` (primitive → semantic →
  component). No hex colour anywhere else. Dark theme is one
  `[data-theme="dark"]` block overriding the same tokens — a second
  palette, not an inversion.

## Layout (full-width, 2026-11-25 — user instruction)
- The site is FULL-WIDTH: no centred max-width container anywhere.
  `.wrap` is `width: 100%`; every section (header, hero, catalogue,
  carousel, app pages, footer) spans the viewport. The 16px side padding
  on the sections is the gutter — nothing touches the screen edge. Do not
  reintroduce a max-width column.
- The carousel track runs from the left gutter to the right viewport edge
  (only its heading/arrows keep the side gutter).

## Header (redesigned 2026-11-25 — LiteAPKs-style bar, ApkNitro branding)
- White bar (near-black #0E1116 in dark), 1px bottom divider, flat — no
  shadow. Sticky at top. The navy hero band below it is unchanged.
- Logo lockup: red leaning-N icon + "APKNITRO" wordmark in Midnight Navy
  (off-white in dark). Never ".com", never a red wordmark.
- Nav: Home, Apps, Games, Top Charts, each with a small icon.
  Inactive nav is metadata #475569 (#9AA7BD dark); the ACTIVE page is
  Nitro Red #E10600 (#FF3B46 dark) — a deliberate exception to fix #2's
  one-red-element rule, which otherwise still holds. Do not "fix" the
  header back to navy or the active nav back to white.
- Right side: search magnifier icon opens an INLINE expanding field in
  the header with live results from the 6 apps (name/category match,
  dropdown updates as you type, debounced ~120ms; Escape / clicking
  outside closes; arrow keys + Enter navigate results; Enter with text
  goes to /search/?q=…). The /search/ link is only the no-JS fallback
  and the full-search page. A header search button that just redirects
  to the search page is bad UX — never go back to that. Theme icon
  button (moon in light mode, sun in dark mode; same System/Light/Dark
  cycle underneath), hamburger on mobile.
- Homepage carousel: "Indispensable on your phone" sits directly under
  the hero, above Trending now. Cards show each app's real banner art on
  top, with its real icon + name + category below (category is red, not
  green). The coloured initials tile stays behind each image as the
  fallback if the file is missing — never a fake screenshot. No ad card
  in the carousel (the "Your ad here" placeholder was removed 2026-11-25,
  user instruction).
- Carousel AUTO-SCROLLS (2026-11-25, user instruction — overrides any
  earlier no-autoplay note): one card every ~3s on a seamless loop via
  a duplicated card set. Pauses on hover, while dragging, while focus
  is inside, and while the tab is hidden; any manual swipe/arrow/drag
  pauses it for 4s, then it resumes. Never auto-scrolls with
  prefers-reduced-motion. No visible scrollbar under the carousel
  (scrollbar-width: none + ::-webkit-scrollbar hidden) — swipe and
  arrows still work.

## The 11 debate fixes (all must hold on every page)
1. Trust strip in the first viewport under the download button, honest
   variant only: Play-signed "Matches developer signature"; third-party
   "Not distributed on Google Play — scan result only". Never a bare "100% safe".
   Never invent a SHA-256 or scan date — placeholder until a real scan
   exists. Never use the word "verified" for an APK that has not been
   scanned. Never claim "Scanned with 70+ engines" without a real scan.
2. The red download button is the ONLY red element in the first viewport
   (apart from the logo). Row buttons are navy.
3. Rows 72px max, ≥8 rows visible per phone screen (390px).
4. Shadows only on the primary button and header. Rows: 1px dividers,
   no shadows.
5. Metadata #475569, stars navy, no gold.
6. Error body text #92400E on light (#FBBF24 on dark).
7. Hero ONLY on the homepage: wordmark + ONE factual line + search.
   No hero on app pages.
   Full-bleed background hero (2026-11-25, user-approved): the image
   (src/assets/hero-bg.webp, generated in the brand palette — navy/red/
   white, six realistic app icons, no letter, no text in the image)
   covers the whole hero, 100vh (100svh where supported), with a solid
   uniform navy overlay for readability — no gradient. Content is
   left-aligned and vertically centred: headline + one factual line +
   paragraph + search + red "Browse Apps" CTA (smooth-scrolls to
   #trending). MOBILE ONLY (2026-11-25, user instruction): on phones
   (≤640px) the hero is content-height, not 100vh — the full-screen
   version left ~295px of empty background under the Browse Apps button.
   Desktop keeps 100vh. The scroll hint ("Scroll for trending apps" + chevron) was
   removed 2026-11-25 at the user's request — do not re-add it. The hero search placeholder
   is the short "Search apps & games…" so it fits whole at 390px. The
   old side-photo hero (hero-phone.webp) is replaced — do not bring it
   back. The catalogue sits below the fold on phones by design. A compact
   search-first hero was tried and REJECTED by the user 2026-11-25
   ("old was good") — do not reintroduce it.
   Flat look: no gradients, no glass, no shadows except the button.
8. ApkNitro is an APK site, not a mod APK site (2026-12-01, owner
   decision): no mod apps, no Mods page/nav, no "mod" wording anywhere
   on the site. Official APKs only. Only apps available on the Google
   Play Store are listed (2026-12-01, owner decision) — Pikashow,
   MovieBox, Dooflix and Castle were removed for not being on the
   Play Store.
9. Sticky bottom download bar in the thumb zone — the SAME button
   relocated when the primary scrolls out of view, not a second CTA.
10. Page budget ≤1 MB, WebP icons, two fonts only.
11. Dark theme is a second palette, not an inversion.

## App artwork (2026-11-25)
- Real icons live in `src/assets/icons/<slug>.webp` (512×512 WebP),
  real carousel banners in `src/assets/banners/<slug>.webp` (2:1 WebP),
  wired via `icon` / `banner` in `src/data/apps.json`. The generator
  copies both folders into `dist/assets/`. All 6 icons are the apps'
  real store icons. 3 banners are real Play
  screenshots (Shadow Fight 2, CapCut, Netflix); the other 3 are
  generated. Generated assets are marked as such in the build report,
  never passed off as real.
- The coloured initials tile (`icon_colour` + `icon_initials`) stays
  behind every image as the fallback — if an image file is missing, the
  tile shows. Never remove the fallback.

## Ground rules
- No gradients, no glass, no purple, no mascot, no emoji in the UI.
- No fabricated stats, no fake testimonials, no invented figures.
  Unknown version/size/rating/review count/scan = `"tbd"` in apps.json.
- Ads: no ad placeholders on the site (removed 2026-11-25, user
  instruction). When real ads are added, they must be labelled
  "Advertisement", visually separated, never adjacent to the download
  button, never styled like a button. No real ad code yet.
- APK files live on Google Drive, never with the site. Download links
  point at `download_url` in apps.json; `"tbd"` means no link yet —
  never fabricate a Drive URL, never upload an APK file.
- JS: one module per feature, each `init()` in its own try/catch,
  `defer` or `type="module"`, no `innerHTML` with untrusted data,
  event delegation (no listener per row). CSS must not depend on JS.

## SEO
- Per-page title, description, canonical
  (`https://apknitro.com/apps/<slug>/`), OG tags, JSON-LD
  SoftwareApplication — all generated from apps.json, never hardcoded.
- `sitemap.xml` lists every generated page and nothing else. `robots.txt`
  allows crawling of pages.
- No duplicate titles. No invented figures in any meta tag.

## Workflow
- One task at a time. Rebuild with `node src/generate.js` after every
  change. Verify in the browser at 390px and 1280px, light and dark.
- Report honestly: what you checked, what you did NOT check, measured
  numbers (page weight, JS size), and every defect found — even small ones.
- Never buy anything, never enter payment details, never contact
  checkdomain.de (account banned 2026-11-18). Custom domain is deferred
  until the ICANN 60-day transfer block lifts (earliest 2027-01-15).
- Trademark clearance on "ApkNitro" is NOT done. Flag it before launch;
  never claim it is clear.
