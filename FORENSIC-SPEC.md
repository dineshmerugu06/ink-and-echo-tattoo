# FORENSIC SPEC — BESSINSKI – Immersive Music → Ink & Echo Tattoo Studio

Reference (verified 30 Nov 2026, 19:10 IST)
- Awwwards nominee page: https://www.awwwards.com/sites/bessinski-immersive-music
  (Nominee – Nov 30, 2026; listed 5th / first 32 on https://www.awwwards.com/websites/nominees/)
- Live site (link on the nominee page, hero image link): https://bessinski.netlify.app/
  (og:image points at bessinski.com; the live site served is the Netlify build. HTTP 200, 107,441 bytes HTML.)
- Tagline on nominee page: "Blending indie pop and alternative rock, discover Bessinski's world:
  melodic guitars, raw vocals, songs and music videos to explore."
- Awwwards Elements called out: Hero image · Artist Introduction · Interactive Fullscreen Menu ·
  Page Transition. Tags: music, artist portfolio, experimental, typography, interactive,
  creative direction, about, higgsfield, ai, visual identity, hover effects, transitions.
- Designer credit on site: A./CHEN STUDIO (achen.creation@gmail.com). Artist: Kévin Besse,
  based Strasbourg / Paris, guitarist of @naeko_off.

## Stack (read from fetched HTML/CSS/JS — own words, no copied code)
- Next.js (vite-rsc build, `/_next/static/...`) single-page app, lang="fr".
- GSAP + ScrollTrigger confirmed: chunk `gsap-COyFLXE0.js` (GSAP 3.x, 12× `scrollTrigger`
  references). Chunks: `BessHomeHero`, `BessMenu`, `BessPageMotion`, `BessFrameByFrame`,
  `hero-motion`, `cover-handoff`, `Icon`.
- NO Lenis, NO ScrollSmoother, NO SmoothScroll lib found in any fetched chunk
  (grep "lenis" across all chunks = 0 hits). Smoothness comes from native scroll +
  GSAP ScrollTrigger + rAF (`scrollY`, `requestAnimationFrame` in hero chunk).
- Reveal system: `IntersectionObserver` (`BessPageMotion`, threshold + rootMargin,
  `prefers-reduced-motion` respected) toggling `[data-reveal]` → `.is-revealed`.
- Hero: WebGL canvas (`data-renderer=webgl`, `.bess-hero-canvas`, opacity 0→1) layered over
  the featured image, plus a frame-by-frame video (`/bess/framebyframe.mp4`) and a
  "cover handoff" — the song cover image hands off into the hero on navigation.
- Page transition: full-screen wipe/cover handoff between routes (chunk `cover-handoff`).

## Design system (values read from `bess.BXiUn_Xn.css`, 66,160 bytes)
- Tokens on `.bess-site`: `--red: red` (pure #ff0000), `--ink: #080808`,
  `--display: "Bess Anton", Impact, sans-serif`, `--body: "Bess Roboto", "Arial Narrow", sans-serif`,
  `--gutter: 4.16667%` (20px / 16px at small breakpoints). Site bg = red, text = ink,
  `overflow-x: clip`.
- Palette (all colours seen in CSS): pure red #ff0000 as the brand field; near-black
  #080808 / #000; hero bg deep navy #060a12; about bg #111322; song-hero bg #091322;
  warm off-white #f2f0eb / #d7d5ce / #8f8d85 (index.css neutrals); white at 61–85% alpha
  for hairlines; red at 45–70% alpha for glows. Hero photo itself is near-black navy
  with dark-red accents (sampled avg pixels e.g. (47,9,14), (4,8,11)).
- Fonts: custom `@font-face` "Bess Condenso" (`/fonts/condenso.woff2`, woff2 only) for the
  giant song titles; "Bess Anton" (= Anton / Impact fallback) for display; "Bess Roboto"
  for body. Wordmark 48px (72px ≥wide, 24–38px mobile) display font + small symbol glyph.
- Type scale (desktop → mobile): hero/song titles 450–600px condensed; about bio h2
  310px (440px ≥wide); section h2 80px (120px ≥wide); song rows 54px (80px ≥wide),
  weight 300, uppercase, line-height 1.15; about top strong 84px (120px ≥wide);
  footer nav 68px (100px ≥wide); footer bottom 16px (24px ≥wide); meta/action 21–22px;
  new-release callout 28px (40px ≥wide). All display text uppercase, letter-spacing 0,
  line-height ~1.0–1.15. Body copy uppercase, justified, 28–40px, bottom hairline.
- Spacing: header absolute, top 30px (47px ≥wide), left/right = gutter; hero
  `aspect-ratio: 16/9; min-height: 560px; max-height: calc(100svh - 48px)`; featured image
  82–85% of hero height, `border-radius: 5px`, overflow hidden; footer padding
  `88px gutter 44px`; footer-bottom `margin: 175px 0 0 26.4%`, grid `1.3fr 1fr .48fr`,
  column-gap 70px; about `aspect-ratio: 1920/2535; min-height: 1100px`.

## Sections in order (home, as served)
1. Header (absolute over hero, red text): wordmark "BESSINSKI" + symbol left;
   "MENU" trigger right (display font, 28px, underline on hover).
2. Hero (dark navy #060a12): full-bleed background photo (Laisse Aller artwork,
   responsive 960/1920/2560w webp) + WebGL canvas + featured image card (82% height,
   radius 5px). Caption absolute bottom, left/right 9.8%: giant condensed song title
   split into letter spans — hidden state `opacity:0; filter: blur(10px);
   transform: translateY(.75em)` until `data-title=ready`, then letters rise/unblur;
   meta row under title (display font, `min(28px,4cqw)`, e.g. "Laisse Aller — 21 JUIN 2024").
   "New release" callout absolute bottom 6.2%, left 55%: square play button + strong title.
3. About (`#about`, bg #111322, full-bleed photo): top 3-column grid (4% from top) —
   left: big display word + line; centre: short line (padding-top 60px); right: line
   (padding-top 112px). Bio absolute bottom 11.8%, left 5.73%, width 44.5%: giant h2
   (single word, 310–440px) + uppercase justified paragraph with bottom hairline
   (padding-bottom 80px). Includes Japanese characters 未來界 (decorative).
4. Songs list ("MES SONS"): h2 display 80–120px; rows: huge uppercase title left,
   "Play" action + arrow right (21px), hairline bottom border (25% currentColor).
   Rows (home order): Laisse Aller · Rêver tue · Le ciel pleure de l'or · sormoi2moi.
   Each row links to a per-song page `/son/<slug>`.
5. Footer (red bg, ink text): giant vertical nav (ACCUEIL / À PROPOS / MES SONS / CONTACT,
   68–100px display, gap 40–64px); bottom grid: contact block (email, "Guitariste de
   @naeko_off", listen links YouTube/Instagram/Spotify/Apple/Tidal/Deezer), social names,
   creator credit "CREATED BY A./CHEN STUDIO"; back-to-top.
6. Fullscreen menu (`<dialog>`, red bg, black text): desktop 75% width, max 1440px,
   right-aligned, `border-bottom-left-radius: 40px`, backdrop `rgba(0,0,0,.4)`;
   mobile 100%. Menu bar (wordmark + close), then footer-style nav (links stagger in,
   `.8s cubic-bezier(.22,.61,.36,1)`, .12s/.22s delays), song rows in condensed size
   (`clamp(22px,3.7cqw,52px)`), footer-bottom grid. Menu open locks page scroll
   (`height:100dvh`, overscroll contain). Links: ACCUEIL / À PROPOS / MES SONS / CONTACT.
7. Song page (`/son/<slug>`, e.g. Laisse Aller): square hero (`aspect-ratio: 1`,
   bg #091322), cover image full-bleed (canvas or img), centred title 450–600px
   condensed nowrap, credits centred bottom 8% (display 72px line, date 44px, note 21px),
   content column 86.46% wide. Same header/menu/footer shell; cover handoff on entry.

## Motion language
- Load: hero title letters blur(10px) → blur(0), translateY(.75em) → 0, staggered;
  brand/menu hidden until `data-brand=ready`; hero backgrounds crossfade .55s on
  `data-pair=ready`. Easing for menu content: `cubic-bezier(.22,.61,.36,1)`.
- Scroll: hero image parallax/scale via rAF + scrollY; `[data-reveal]` elements fade/slide
  in via IntersectionObserver; song rows + footer content reveal on entry.
- Interaction: menu open/close with staggered nav; song-row hover (action underline/
  arrow shift); release-square play button hover (bg/color .4s, icon .55s same easing);
  cover handoff wipe between pages (red cover).
- Reduced motion: `prefers-reduced-motion` checked in page-motion code.

## Asset stack (reference)
- Images: webp covers `*-cover-oct28.webp`, hero background webp (960/1920/2560),
  share png `bessinski-share.png`; video `framebyframe.mp4`; fonts: condenso.woff2
  (+ Anton/Roboto as "Bess" faces); favicon.svg. No external image CDN.

## Mapping to Ink & Echo Tattoo Studio (this build)
- Same shell: red (#ff0000) field + ink (#080808) + deep navy hero (#060a12) +
  about navy (#111322); gutter 4.16667%; Anton (display) + Oswald (condensed +
  body, 300–600) vendored locally as the stand-ins for Bess Anton / Bess Condenso /
  Bess Roboto. No reference files, assets, or code copied.
- Hero title "INK & ECHO" (condensed, letter-split blur/rise) over generated dark
  studio photo; "NOW BOOKING" callout replaces "new release"; CSS ember field
  (compositor-animated rising dots) replaces the WebGL canvas (own code, same role:
  living texture over the hero). NOTE: first build used a rAF canvas loop for the
  embers — it crashed the software-rendered probe renderer at random points while
  the no-canvas variant passed the full probe twice, so the canvas was replaced
  with pure CSS animation on 2026-11-30.
- About → studio intro, same 3-col top grid + giant h2 + justified uppercase bio.
- Songs list → Flash list (4 designs: Snake Coil / Death Moth / Dagger & Rose /
  Night Moon), same row scale + hairlines + "View" action; rows open a flash
  lightbox instead of a `/son/` page (single-page build; noted as adaptation).
- Menu, footer, page-transition wipe, reveal system: kept 1:1 in structure.
- Added (task-required, not in reference): Lenis smooth scroll (reference used native
  scroll + GSAP only — recorded here as a deliberate upgrade, not a reference fact);
  thin marquee ticker between hero and about ("music-like rhythm" for the tattoo brand);
  Ritual (consult → design → session) and Studio sections; booking form with local
  confirmation (no backend, no real contact details).
- Brand facts are invented and consistent only: Ink & Echo Tattoo Studio, Hyderabad,
  India; imaginary; no real prices, address, phone, email, or artist names (artists
  shown as style chairs: Blackwork / Fine Line / Neo-Traditional, no personal names).

## Could not verify
- Exact WebGL shader / canvas behaviour (minified chunk; canvas renders over the hero
  but its fragment content is not observable from fetched source).
- Exact frame-by-frame video content (`framebyframe.mp4` not downloaded/played).
- Awwwards "built with" stack list (the nominee page section was empty in the fetch).
- Per-song page copy beyond titles/dates/credits visible in home HTML.
- Mobile menu breakpoint values beyond the two media-query steps observed in CSS.
- Whether the live site's hero auto-plays audio (no audio element in home HTML).
