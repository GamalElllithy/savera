# SAVERA — ساڤيرا · Perfume Brand Demo

English-first demo interface for the real brand **Savera / ساڤيرا**, built with the
brand's own Facebook photos. Uploaded 2026-12-30 to the private GitHub repo GamalElllithy/savera on Gamal's approval (private repo only, not published).

## Run
Open `index.html` in a browser (keep `assets-savera/` beside it).

## Swap client data / تبديل بيانات العميل
All brand data lives in ONE object: `BRAND_DATA` at the top of the `<script>`
in `index.html` (products, sizes, prices, notes, offers). Edit only that object
when final client data arrives — the whole site updates.
كل البيانات في كائن `BRAND_DATA` واحد — عدّله فقط عند وصول الداتا النهائية.

## Sources
- Brand photos/logo cropped from the brand's Facebook page screenshots
  (Miss Arrogate Diva, gold SAVERA bottle posters, New Year offers poster,
  SAVIRA burgundy logo, gold S monogram) into `assets-savera/`.
- Verified from page: Savera-ساڤيرا, 750 followers; taglines
  "Your scent, your signature" / "Your scent, your identity";
  Miss Arrogate Diva 30 ML = 200 EGP + 5 ML gift;
  offers 4×50 ML = 1,000 EGP, 50% off second large / buy 3 get 4th free,
  any 30 ML = 200 EGP + 5 ML gift (December 2026 page offers).
- The Facebook cover contains third-party bottles (Chanel/Dior/Tom Ford);
  those were deliberately NOT used — only Savera's own bottles/logo appear.

## Limits / حدود
- Facebook crops are presentation resolution; production needs original
  client photography.
- Offers are dated December 2026 — confirm validity with the client before publishing.
- 50 ML single price (350 EGP) is a placeholder (not labeled in the UI per
  Gamal 2026-12-30 — documented here only); only the 30 ML price and bundle
  offers are page-verified.
- Checkout is not connected (button reads "Checkout", alert says it opens
  soon) — connect payment / WhatsApp ordering with the client.

## Color worlds + light/dark (2026-12-30, Gamal's verdict «الوان اللي فاتت احسن»)
- Dark mode restores the previous cinematic color worlds: Amber Noir hero
  (oud/resin atmosphere), Saffron Fire notes, Burgundy Velvet offers,
  Emerald story, Desert Amber / scarlet-rose / emerald-geometry world cards,
  ice-navy-into-burgundy finale. Savera burgundy+gold accents inside them;
  Savera's own Facebook photos remain the primary imagery (hero arch,
  notes, collection, story). World-card imagery is labeled mood reference.
- Light mode is the elegant cream/burgundy/gold Savera identity, designed
  per-section (not inverted). Header toggle (SVG sun/moon + Light/Dark label,
  44px touch target, label visible on mobile), respects
  prefers-color-scheme on first visit, persists in localStorage
  (`savera-theme`), keyboard accessible with aria-pressed/label.
- Previous versions preserved: `index-savera-cream.html` (flat cream),
  `index-nocturne-rejected.html` (NOCTURNE color-worlds original).

## Final polish (2026-12-30, Gamal's request)
- New designed inline-SVG logo: an arch frame (the A of SAVERA + the hero
  arch + Arabic arch) holding an S drawn as a rising scent trail with a
  thinner echo trail, a perfume drop at its top terminal, and a gold
  crossbar (A crossbar / bottle label line). Header, finale, footer, favicon.
  Gold gradient in dark mode, burgundy in light mode.
- Cinematic motion raised with zero new libraries (staggered hero entrance,
  light sweep, gold dust, parallax, staggered scroll reveals, richer hovers,
  cart feedback); `prefers-reduced-motion` stops it all.
- All visible DEMO/demo wording removed from the interface; reservations
  (offers validity, 50 ML price, checkout) documented in this README + QA.md.
- Previous version preserved as `index-before-final.html`.
