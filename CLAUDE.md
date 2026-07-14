# Carousel Routine — Rules

Rules for the @strategicselfgrowth carousel-design routine, captured from Laura's
feedback. Follow these on every run, in addition to the routine's trigger prompt
and the voice rules in the Google Sheet's "Reference" tab.

## Delivery — review gallery, never straight to Canva

- **Never send designs straight to Canva.** Present options in the review gallery
  ("Carousel Studio") for Laura to review first.
- The gallery is a Claude Artifact:
  **https://claude.ai/code/artifact/a5b5a42d-3ef3-49c0-a071-b5201368db5c**
  Update this SAME artifact each run (republish the same file path so the URL is
  stable). Newest request goes at the top.
- The gallery is a self-contained HTML page: brand fonts embedded as base64
  `@font-face` data URIs (Artifacts block external font CDNs); each version is a
  horizontally-swipeable row of true 1080×1350 slides scaled down.

## Versions

- **Always produce 3 versions** of each carousel so Laura can pick the best.
  (One is never enough.)
- **Identical copy across all 3 versions** — use the exact copy from the sheet
  (hook, key message, step text, CTA, citation) verbatim. Only the *visual
  treatment* differs between versions, never the wording.
- **At least 1–2 of the 3 versions must use images** (photo-based layouts), not
  only text versions.
- **Every version ends with the branded end slide**: the circular photo bubble +
  "You built the life. Now find *yourself* in it." + underline +
  "Science-backed, not platitudes → @strategicselfgrowth".

## Cover slide

- The first/cover slide must **always be either yellow (butter ground) or a
  full-slide image** — never a plain cream or split cover.

## Palette (brand book)

- **Cream `#FBF9F4`** — main ground (~70%).
- **Butter / yellow `#F7F6BE`** — emphasis grounds (statement / practice slides).
- **Peach `#ffdcb3`** — **key words only** (see rule below).
- **Charcoal `#2A2A28`** — type, headlines, marks.
- **Pine ink `#213016` is retired — do not use it.**

## Peach — key words only

- Peach is **only ever used to write key words**, **never as a slide background /
  ground**.
- Peach is always **peach-coloured TEXT** (the "V2" style) — **never a peach
  highlight box** behind the word.
- Because peach text only reads on dark backgrounds, use peach **only on image
  slides** (light-on-dark) and **only where butter is not visible** on that slide.
- **Never peach on the cover.** The cover key word is **yellow** (on a full-image
  cover) or **charcoal** (on a yellow-ground cover).
- On cream / butter / yellow slides the key word stays charcoal (no peach).

## Images

- All carousel images get a colour filter overlay: **`#2A2A28` at 33% opacity**
  (baked into every photo slot in the gallery, and added as a semi-transparent
  rectangle over images when transferred to Canva).
- Photo slots render as grey drop-zones in the gallery (that's where Laura's
  photos go).

## Templates, fonts, references

- Base designs on the account's carousel templates (Canva brand template
  `EAHPN6gXyw8` "MAIN - Instagram carousel templates", and the template families
  in Laura's `Carousel Templates.dc.html` / `Carousel Gallery.html`).
- Fonts: **Jost** (display), **DM Sans** (body), **Caveat** (one handwritten word
  max per slide). Jost stands in for Aileron/Glacial Indifference — swap back
  inside Canva if needed.
- Slides are **1080×1350**.

## Transfer to Canva

- **Never auto-create Canva designs.** Iterate on designs in the gallery; create
  in Canva **only when Laura approves** ("transfer all to Canva").
- When approved, build **ONE combined Canva design containing all 3 versions**
  (not 3 separate designs). Laura trims the slides she doesn't want inside Canva.
- The gallery has a "Transfer all 3 to one Canva design" button; once the combined
  design is created, wire the button to open it.

## Source of truth

- The Google Sheet (`1JsxUyfP4maNoZLS5_VVpspIfV1R7J4--tZ2kFQ6ykCI`) is the source
  of truth for each carousel's copy: use the row's Hook as slide 1, its Key
  message as the core idea, its CTA on the final content slide, its Science·Source
  for the citation (cited once, by name + university), and its Visual/B-roll notes
  to guide imagery.
