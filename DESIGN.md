---
name: Gamenna
description: A marketing agency site read as a bound investment dossier — ledgered, indexed, roman-numeraled — not a templated SaaS landing page.
colors:
  vinho: "#571a1e"
  vinho-luz: "#6e2529"
  vinho-fundo: "#4a1519"
  cacau: "#1e0b07"
  cacau-2: "#150705"
  azul: "#91b2dd"
  azul-fundo: "rgba(145,178,221,.1)"
  creme: "#fdf6ee"
  creme-78: "rgba(253,246,238,.78)"
  creme-52: "rgba(253,246,238,.52)"
  linha: "rgba(253,246,238,.14)"
  linha-forte: "rgba(253,246,238,.24)"
  linha-escura: "rgba(87,26,30,.18)"
typography:
  display:
    fontFamily: "'Cormorant Garamond', Georgia, 'Times New Roman', serif"
    fontSize: "clamp(2.6rem, 6.6vw, 6rem)"
    fontWeight: 300
    lineHeight: 1.02
    letterSpacing: "-.005em"
  headline:
    fontFamily: "'Cormorant Garamond', Georgia, 'Times New Roman', serif"
    fontSize: "clamp(2.1rem, 4.6vw, 3.7rem)"
    fontWeight: 400
    lineHeight: 1.06
  title:
    fontFamily: "'Cormorant Garamond', Georgia, 'Times New Roman', serif"
    fontSize: "1.3rem to 1.9rem"
    fontWeight: 400
    lineHeight: 1.1
  body:
    fontFamily: "'Helvetica Neue', Helvetica, Arial, sans-serif"
    fontSize: "16.5px"
    fontWeight: 400
    lineHeight: 1.7
  label:
    fontFamily: "'IBM Plex Mono', 'SFMono-Regular', Consolas, monospace"
    fontSize: "0.66rem to 0.85rem"
    fontWeight: 400
    letterSpacing: "0.02em to 0.06em"
  signature:
    fontFamily: "'Symphony', 'Pinyon Script', cursive"
    fontSize: "clamp(1.7rem, 3vw, 2.35rem)"
    fontWeight: 400
    lineHeight: 1
rounded:
  hairline: "1px"
  chip: "1px"
  circle: "50%"
spacing:
  pad: "clamp(22px, 5.2vw, 64px)"
  section: "clamp(88px, 11vw, 148px)"
  rail-width: "64px"
  container-max: "1360px"
components:
  button-primary:
    backgroundColor: "{colors.creme}"
    textColor: "{colors.vinho}"
    typography: "{typography.label}"
    rounded: "{rounded.hairline}"
    padding: "1rem 1.8rem"
  button-primary-hover:
    backgroundColor: "{colors.azul}"
    textColor: "{colors.vinho}"
    rounded: "{rounded.hairline}"
    padding: "1rem 1.8rem"
  button-ghost:
    backgroundColor: "transparent"
    textColor: "{colors.creme-78}"
    typography: "{typography.label}"
    rounded: "{rounded.hairline}"
    padding: "1rem 1.8rem"
  button-ghost-hover:
    backgroundColor: "transparent"
    textColor: "{colors.creme}"
    rounded: "{rounded.hairline}"
    padding: "1rem 1.8rem"
  fab-whatsapp:
    backgroundColor: "{colors.vinho}"
    textColor: "{colors.azul}"
    rounded: "{rounded.circle}"
    size: "54px"
---

# Design System: Gamenna

## Overview

**Creative North Star: "The Bound Dossier"**

Gamenna's site is built as a document a client would be handed and read cover to cover, not a scrolling brochure of same-size cards. Every section is a numbered exhibit (roman numeral folio, mono-numeral ledger row) inside a single running index, tracked in real time by a fixed rail at the left edge of the viewport. The palette is close and material — vinho (wine), cacau (near-black cocoa ground), creme (paper) — with a single cool azul-aço accent that behaves like a rubber stamp or a highlighter pulled across a printed page: it marks the active index item, the italic word in the headline, the price figure, and nothing else at rest.

The aesthetic philosophy is restraint through structure, not through minimalism-for-its-own-sake: density comes from information architecture (ledger rows, indexed tiles, a persistent numeral rail) rather than from visual noise. Confirmed visual rejections carried from the build: no radial-gradient halos or glows anywhere (color transitions are hard-edged — linear or conic blocks with abrupt stops, or clip-path diagonals), no decorative "eyebrow" label sitting directly above a heading as a teaser device, no stock icon-font glyphs, and no fabricated client proof beyond what the client actually supplied (PRODUCT.md tracks what has and hasn't arrived). Real video work now anchors `III. Trabalhos` — muted looping reel clips in the tile index, plus two unedited behind-the-scenes clips — the one section where the system uses real footage instead of an abstract color-block stand-in.

**Key Characteristics:**
- A fixed roman-numeral index rail (desktop only) that tracks scroll position and mirrors the section order
- Hairline-ruled ledger rows replace card grids for problems, pricing tiers, and process steps
- An asymmetric 12-column "peça" tile index for services, each tile a hard-edged duotone/conic color-block standing in for a product photo
- A giant outline-only (stroke, no fill) roman numeral opens every numbered section
- A rotated script signature-stamp marks the hero and the closing CTA like a notary mark

## Colors

The palette reads as a physical dossier: dark leather/cocoa cover, wine ink, cream paper insert, and one cool steel-blue stamp of authority — never a bright SaaS accent.

### Primary
- **Vinho** (#571a1e): The agency's ink color — solid background for the asymmetric service tiles, the CTA section, and the primary/solid interactive fill on cream backgrounds. Also the default body text color on the one cream (paper) section.
- **Vinho Luz** (#6e2529): Lighter wine, used only as a hover/active state shift (destaque pricing row hover, one of the tile duotone blocks) — never as a resting fill.
- **Vinho Fundo** (#4a1519): A muted wine wash, used as a translucent diagonal clip-path panel behind the hero content and as a duotone block fill — never at full opacity as text or a large flat field.

### Secondary
- **Azul Aço** (#91b2dd): The single cool accent. Marks the active rail item, the italic emphasis word in headlines, mono-tag labels, ledger figures on hover states, the "Mais contratado" badge, and every button's resting border. It is a highlighter, not a background — it never fills a large surface at rest.

### Neutral
- **Cacau** (#1e0b07): The base page ground for dark sections (hero, diagnóstico, agência).
- **Cacau 2** (#150705): A second, slightly darker cocoa used to alternate section backgrounds (serviços, processo, faq) so consecutive sections read as distinct dossier pages without a border.
- **Creme** (#fdf6ee): The paper color — full-section background for "Investimento" (the one light page in the dossier) and the primary text color on all dark sections.
- **Creme 78 / Creme 52** (rgba(253,246,238,.78) / rgba(253,246,238,.52)): Secondary and tertiary body-copy tints on dark backgrounds, stepping text hierarchy down without introducing a second text hue.
- **Linha / Linha Forte / Linha Escura** (rgba(253,246,238,.14) / .24 / rgba(87,26,30,.18)): Hairline rule colors — the first two for dividers on dark/cacau backgrounds, the third for dividers on the cream "Investimento" page.

### Named Rules
**The One Stamp Rule.** Azul aço is the only cool color and the only color used to mean "active" or "emphasized" (active rail dot, italic hero word, hover states, price ledger figures). It never appears as a large fill — its rarity is what makes it read as a mark of authority rather than a UI accent.

**The No-Halo Rule.** No radial gradients anywhere in the system. Depth and color transition are built from hard-edged clip-path polygons and linear/conic gradients with abrupt (non-feathered) stops, matching the ledger/blueprint character of the world — a soft glow was found and removed in finish review because it read as generic AI-template polish.

## Typography

**Display Font:** Cormorant Garamond (with Georgia, Times New Roman fallback)
**Body Font:** Helvetica Neue (with Helvetica, Arial fallback)
**Label/Mono Font:** IBM Plex Mono (with SFMono-Regular, Consolas fallback)
**Signature Font:** Symphony (with Pinyon Script, self-hosted, as the honest fallback)

**Character:** A cool, light-weight serif for anything meant to be read as a heading or a numeral of record, paired with a plain, unstyled sans for body copy — the same pairing a printed proposal would use for its title page versus its clauses — with monospace reserved strictly for anything that functions as data: figures, numerals, index tags.

### Hierarchy
- **Display** (weight 300, `clamp(2.6rem,6.6vw,6rem)`, line-height 1.02): Hero h1 only. One italic azul word per instance for emphasis.
- **Headline** (weight 400, `clamp(2.1rem,4.6vw,3.7rem)`, line-height 1.06): The `.h2` section headline, paired beside the giant folio numeral at the top of every numbered section.
- **Title** (weight 400–500, 1.18rem–1.9rem): Ledger-row, tile, and step headings (`h3`).
- **Body** (weight 400, ~0.9rem–1.05rem, line-height 1.55–1.7): Paragraph copy; `.lede` intros cap at 62ch, ledger/tile body copy caps at ~58–70ch.
- **Label** (weight 400, 0.66rem–0.85rem, letter-spacing 0.02–0.06em, uppercase where used): Mono-tag category labels, ledger/index numerals (`.rn`, `.idx`, `.n`), footer heading labels, legal line.

### Named Rules
**The Ledger-Figure Rule.** Any number that represents data, sequence, or money (roman numerals, tile index numbers, prices, dates, FAQ numbering) is always set in IBM Plex Mono, never in the serif or sans. This is the one hard rule that makes the dossier read as ledgered rather than decorated.

**The Outline Numeral Rule.** The giant per-section folio numeral is never filled — it is set in italic Cormorant Garamond with `-webkit-text-stroke` only (color-transparent fill), so it reads as a watermark/pagination mark rather than a headline competing with the actual `.h2`.

## Layout

The page is a single fluid column bound by a `1360px` max-width container (`--max`) with fluid edge padding (`--pad: clamp(22px,5.2vw,64px)`). Section rhythm is generous and consistent: every numbered section uses `--sec: clamp(88px,11vw,148px)` top/bottom padding, so the dossier "pages" feel evenly paced regardless of content density.

On desktop (≥981px) an extra `64px` of left padding (`--rail-w`) is reserved so the fixed index rail never overlaps content; the rail is hidden entirely below 980px in favor of the standard hamburger nav. Component-level grids are asymmetric by design rather than uniform: the services index uses a 12-column grid with hand-set spans per tile (7/5/5/7/8/4) so no two tiles are the same size; ledger rows use a fixed-width numeral column plus two content columns of different flex ratios (e.g. `120px 1fr 1.35fr`), collapsing to a single column under 760px. Nothing in the system uses a symmetric 3-up or 4-up equal-card grid.

## Elevation & Depth

The system is flat by doctrine: sections are distinguished by alternating flat background tone (cacau → cacau-2 → creme → cacau-2...) and by hairline rules, not by shadow or lift. The only two real shadows in the whole build are structural exceptions, not a vocabulary: the fixed WhatsApp button (a genuine floating action control that needs to read as detached from the page) and the active-rail-dot halo (a small `box-shadow` ring, not a blur-glow). Depth on the service tiles comes from a dark linear-gradient scrim over the color-block field, not a shadow.

### Shadow Vocabulary
- **Floating action** (`box-shadow: 0 10px 30px rgba(0,0,0,.4)`): WhatsApp fixed button only.
- **Active-index ring** (`box-shadow: 0 0 0 4px var(--azul-fundo)`): Active rail dot only.

### Named Rules
**The Flat-Page Rule.** No card, tile, or row carries a resting shadow. If something needs to read as "raised," alternate the section's flat background tone or use a hairline border — never a blur.

## Shapes

Corners are almost square throughout — buttons and badges use a 1px radius (a visual "hairline," not a rounding), and the only true circles are decorative dots (rail markers, signature-stamp ring), the WhatsApp fab, and the scrollbar thumb. Diagonal hard-edged clip-path polygons (not rounded blobs) cut the hero and CTA background panels, and the same hard-edge logic drives the service-tile color fields, which are linear or conic gradients with abrupt color stops rather than soft blends — the tiles' silhouette work stands in for product photography without ever using a photograph or a soft gradient. Hairline 1px rules (solid, not dashed) are the primary structural device: they open every ledger, separate every row, and rule off every folio.

## Components

### Buttons
- **Shape:** Near-square, 1px radius; uppercase mono-weight label typography (Helvetica, not mono font) at 0.7–0.78rem with wide letter-spacing (0.14em).
- **Primary (`.btn-solid`):** Creme fill, vinho text at rest; azul fill, vinho text on hover; lifts 2px on hover.
- **Ghost (`.btn`, default):** Transparent fill, 1px azul border, azul text at rest; fills azul with vinho text on hover.
- **Secondary ghost (`.btn-ghost`):** Transparent fill, translucent `linha-forte` border, `creme-78` text — used for secondary actions beside a primary button; brightens to solid creme border/text on hover, never fills.

### Cards / Containers — Ledger Rows (signature pattern)
Ledger rows replace every card grid the category defaults to (problems, pricing tiers, process steps, values). Each row is a hairline-bordered horizontal grid: a mono or italic-serif numeral column, a serif heading, and sans body copy, with no background fill, no shadow, no icon. The pricing variant (`.invest-row`) adds a right-aligned mono price/valor column and a single highlighted ("destaque") row that inverts to a vinho fill with azul figures — the one row per ledger allowed to look like a "featured" state, achieved by color inversion, not by size or shadow.

### Tiles — Service Index (signature component)
An asymmetric 12-column grid of "peça" tiles standing in for a services card grid. Each tile is a full-bleed duotone or conic-gradient color block (hard-edged, no radial glow) with a faint tiled monogram watermark and a hairline grain texture, dark-scrimmed at the bottom for legibility. Content — a mono index tag ("01 / Aquisição"), a serif heading, and a mono tag list — sits over the scrim. On hover/focus, the color field parallax-follows the cursor slightly and a description paragraph reveals via a `grid-template-rows: 0fr → 1fr` transition (not `height: auto`, avoiding layout jank). On touch/mobile the reveal is always open.

### Tiles — Trabalhos Index (real-footage variant)
Same tile shell as the Service Index (dark scrim, mono index tag, hover-reveal caption, cursor parallax), but the field is a real `<video muted loop playsinline autoplay>` clip instead of a generated color block — the one place the abstract stand-in is replaced by actual delivered work. Asymmetric span (7/5/12) rather than the service grid's 7/5/5/7/8/4, since there are three pieces, not six. A separate `.bastidores` block below it breaks from the tile pattern on purpose: two plain bordered `<video controls>` elements, no autoplay, no scrim, no caption reveal — raw behind-the-scenes footage is presented as itself, not stylized like a finished case.

### Navigation
- **Header:** Fixed, transparent-to-solid on scroll (gradient at rest, blurred solid cacau past 40px scroll). Monogram + wordmark in wide-tracked serif caps; a single solid CTA button plus a hamburger below 980px.
- **Rail (signature component):** Fixed vertical index at the left edge (desktop only), one roman numeral per section, a small dot marker that fills and gets a ring halo when its section is active (via IntersectionObserver, not scroll-percentage math), and a label tooltip that slides in on hover.
- **Mobile menu:** Full-width dark panel sliding down under the header, each link prefixed with its roman numeral in mono type, matching the rail's numbering exactly.

### FAQ Accordion
Native `<details>/<summary>`, no icon library: a mono two-digit numeral precedes each question in serif type, and the only affordance is a small CSS-drawn corner chevron (two hairline borders rotated 45°/–135°) — never a glyph-font icon.

### Signature Stamp (signature component)
A script-font (Symphony/Pinyon Script) short phrase rotated –3° with a small solid dot beside it, in azul. Used exactly twice: beside the hero CTA and atop the closing CTA section — a notary-style mark, not a recurring decorative device.

## Do's and Don'ts

### Do:
- **Do** set every numeral that represents sequence, index, or money in IBM Plex Mono (The Ledger-Figure Rule).
- **Do** build section-to-section depth with alternating flat background tone (cacau/cacau-2/creme) and hairline rules, never with shadows.
- **Do** use hard-edged clip-path polygons or linear/conic gradients with abrupt stops for any decorative color field; treat a feathered or radial gradient as a defect to fix, not a style to reuse.
- **Do** keep azul aço rare — active/emphasis marker only, never a resting background fill.
- **Do** open a numbered section with the outline-only giant folio numeral beside the `.h2`, keeping the numeral itself unfilled.

### Don't:
- **Don't** introduce a same-size icon+heading+text card grid for services, pricing, problems, or process — use a ledger row or the asymmetric tile index instead; the whole thesis of this build is refusing that pattern.
- **Don't** place a short all-caps teaser label directly above a heading as a generic "eyebrow." The system's mono-tag/numeral labels (tile index tags, ledger `.rn` numerals, folio numerals) are index citations that are part of the dossier's own numbering scheme, confirmed in finish review — they are not a license to add a decorative eyebrow line to a new heading that isn't part of that indexing system.
- **Don't** use icon-font glyphs anywhere; all iconography (WhatsApp mark, FAQ chevron) is hand-drawn CSS or inline SVG.
- **Don't** add a client logo, testimonial card, or named-client claim beyond what PRODUCT.md confirms was actually supplied; the video work in `III. Trabalhos` is real, but its captions stay generic (by service, not by client) until a specific client/campaign is confirmed.
- **Don't** give a card, row, or tile a resting shadow; if elevation is needed, invert to a solid fill (as the pricing "destaque" row does) instead.
