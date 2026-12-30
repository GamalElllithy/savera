# QA — Savera Demo (2026-12-30)

## Built
- New English-first interface: English hero ("Your scent, your signature."),
  subcopy, CTAs, nav, notes, collection, offers, story; Arabic brand accents.
- Savera burgundy/cream/gold identity; real brand photos primary
  (hero gold bottle, Miss Arrogate Diva, ribbon edition, logo).
- Notes journey tabs (Top/Heart/Base), collection with sizes, working cart
  drawer (add/qty/total/Esc/focus return), offers section labeled with
  verify-before-publish note, story section.
- `BRAND_DATA` single-object data swap with Arabic/English comments.
- Previous NOCTURNE version preserved as `index-nocturne-rejected.html`.
- Uploaded 2026-12-30 to the private GitHub repo GamalElllithy/savera on Gamal's approval (private repo only, not published).

## Tested headless (Playwright Chromium, 3 rounds)
- Overflow 0 at 1440 / 390 / 360; zero JS/console errors.
- Notes tab switches (Heart → "The Heart of the Story").
- Cart: Diva 30 ML = 200 EGP; + Gold 50 ML = 550 EGP total, count 2.
- Esc closes cart drawer; reduced-motion stops hero animation (animation: none).
- Screenshots viewed: desktop hero reads in 5 seconds, notes, collection,
  cart, mobile 390 — brand photos clean, no third-party labels visible.

## Limits
- Facebook crop resolution; production needs original client photos.
- Offers dated Dec 2026 — client must confirm before publishing.
- 50 ML price 350 EGP is a labeled demo placeholder (not page-verified).
- Checkout not connected; real-device performance not measured.

## Color worlds + light/dark QA (2026-12-30)
- Rebuilt: dark cinematic color worlds restored around real Savera photos;
  English opening kept; light cream/burgundy/gold mode added with header
  toggle, system-preference first visit, localStorage persistence.
- Visual review fixes before delivery: hero background swapped from a
  third-party labeled bottle (Dior) to unlabeled oud/resin; Ice Navy world
  (Chanel label) replaced with Desert Amber; Burgundy world to scarlet rose;
  scroll-margin so sticky header never clips section titles; mobile arch
  caption contrast/position fixed; Arabic hero mark no longer clipped.
- Headless Chromium, 3 rounds ×2 runs: overflow 0 at 1440/390/360 dark and
  1440/390 light; zero JS/console errors; notes Heart switch; cart
  Diva 200 + Gold 50 ML = 550 EGP, count 2; Esc closes drawer;
  toggle dark→light (label/aria update, stored), persisted after reload
  against system dark; system-light first visit = light; keyboard
  Enter on toggle switches back to dark; reduced-motion animation: none.
- Screenshots viewed both modes: desktop dark/light hero, worlds, notes,
  collection dark/light, cart, mobile 390 dark/light, mobile 360.
- Limits unchanged: Facebook crop resolution, Dec 2026 offers need client
  confirmation, 50 ML 350 EGP labeled demo placeholder, checkout demo,
  world imagery is mood reference (some third-party labels visible on
  reference cards only, labeled as such), uploaded 2026-12-30 to private repo GamalElllithy/savera.

## Final polish — logo + cinematic motion + no DEMO labels (2026-12-30, Gamal's request)
- New inline-SVG SAVERA logo (arch-A frame + scent-trail S + perfume drop +
  gold crossbar) in header, finale, footer, and favicon; replaces the cropped
  Facebook logo image. Gold gradient S in dark mode, burgundy S in light mode.
- Cinematic motion, no new libraries: staggered hero entrance (line-mask h1,
  rise+blur copy, arch clip reveal, light sweep, drifting gold dust, outline
  word tracking-in), gentle rAF parallax (hero bg/word, story image),
  scroll reveals with blur + staggered worlds/cards/offers, note-tab switch
  animation, nav underline sweep, button shine, world caption rise, offer
  lift, cart count pop + "Added ✓" feedback, header shadow on scroll,
  marquee pauses on hover. Transform/opacity only.
- All visible "DEMO/demo" text removed (top banner, footer note, checkout
  label/alert, 50 ML price note, offers verify note, mood-reference note).
  Reservations stay documented here/README only: offers dated Dec 2026 need
  client confirmation; 50 ML 350 EGP is not page-verified; checkout not
  connected (button now says "Checkout", alert says it opens soon).
- Headless Chromium (Playwright): overflow 0 at 1440/390/360 in BOTH dark and
  light; zero console/page errors; no "demo" in visible text; 3 logo SVGs,
  header logo visible at all widths; notes Heart switch; cart Diva 30 ML =
  200 EGP, + Gold 50 ML = 550 EGP, count 2; Esc closes drawer; theme toggle
  dark→light with aria-pressed, persisted after reload, keyboard Enter back
  to dark; reduced-motion: hero animation none, content fully visible.
  (First QA run showed 2 false fails from the test's own init script
  re-seeding localStorage on reload; re-verified clean in a separate run.)
- Screenshots regenerated over the same names: shot-desktop-1440,
  shot-desktop-light-1440, shot-worlds-1440, shot-notes-1440,
  shot-collection-1440, shot-collection-light-1440, shot-cart-1440,
  shot-mobile-390, shot-mobile-light-390, shot-mobile-360. Viewed: dark/light
  hero (logo reads in both, arch caption no longer clipped), collection,
  mobile 390.
- Previous version preserved as `index-before-final.html`. Uploaded 2026-12-30 to the private GitHub repo GamalElllithy/savera on Gamal's approval (private repo only, not published).

## Fix round — Judy's independent review (2026-12-30, Pachat Brand seq 146/147)
- Theme toggle: thin ☀/☾ glyphs replaced with inline SVG sun (dark mode,
  action "Light") / moon (light mode, action "Dark"); text label now stays
  visible on mobile (header tightened at ≤520px so brand + toggle + cart fit
  360px); button is 44px tall minimum (measured 86×44 at 390, 108×44 at
  1440 dark; 83×44 / 104×44 light). aria-label/aria-pressed unchanged.
- Arabic hero line «ساڤيرا — عطرك… بصمتك»: now a deliberate pill (translucent
  dark chip + gold border in dark mode, cream chip + burgundy text in light,
  backdrop blur, bold), aligned with the copy column instead of drifting
  into the ghost wordmark; ghost word lowered (bottom -2.5vh). Measured at
  1440 dark: chip x-overlap with ghost word = 0. Viewed desktop dark/light
  and mobile 390 dark/light — readable in all four.
- Worlds crops (no cleaner same-spirit alternative in assets/ — burgundy.jpg
  is VÉLUNE, desert-sand is Givenchy, etc. — so directed crops, hover zoom
  preserved as base-zoom ×1.09): Burgundy Velvet zoomed below the poster's
  "INTOXICATING SCARLET ROSE / with sultry nectar" headline onto the rose
  bottle (extra zoom 521–640px where the card ratio would re-expose the
  headline; mobile crop keeps the cap); Emerald Geometry cropped onto the
  gold-on-emerald box geometry, VERT EMERAUDE labels out of frame; Desert
  Amber cropped to the sunset dunes, ISTABRAQ label out of frame (crop is
  softer than the other cards — a zoom of a 735px-wide source). Saffron Fire
  unchanged (no label). Viewed at 1440, 700, 560, and 390.
- Hero arch caption scrim: hard 55% stop replaced with a 5-stop gradient
  (.93 → .80 → .48 → .18 → transparent) and taller fade padding; no visible
  rectangle edge in desktop/mobile screenshots, caption text still on the
  darkest part.
- Headless Chromium via CDP (chrome-headless-shell), 20/20 checks pass:
  overflow 0 at 1440/390/360 in BOTH dark and light; zero console/page
  errors; no "demo" in visible text; notes Heart switch; cart Diva 30 ML =
  200 EGP, + Gold 50 ML = 550 EGP, count 2; Esc closes drawer; theme toggle
  by keyboard Enter at 1440 (dark→light, moon+Dark label, aria-pressed,
  stored, persisted after reload against system dark) and at 390
  (light→dark, sun+Light label); reduced-motion: hero animation none,
  content visible. (First CDP run's Enter key events did not activate the
  button — test-harness issue, fixed with rawKeyDown+char and re-run clean;
  the first worlds crop attempt still showed VERT EMERAUDE/ISTABRAQ and was
  re-cropped before delivery.)
- All ten shot-*.png regenerated under the same names and the fixed areas
  viewed: desktop dark/light hero, worlds, mobile 390 dark/light, mobile
  360, plus extra crop evidence at 700/560/390 (not saved in the folder).
- Untouched per brief: logo, animations, Miss Arrogate Diva imagery,
  numbers/prices. Uploaded 2026-12-30 to the private GitHub repo GamalElllithy/savera on Gamal's approval (private repo only, not published). Limits unchanged (Facebook crop
  resolution, Dec 2026 offers, 50 ML price, checkout; world imagery is mood
  reference — now without readable third-party labels in the crops viewed).
