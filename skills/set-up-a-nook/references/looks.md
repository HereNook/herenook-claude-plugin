# Give each Nook its own look

Every business deserves a page that looks like it and nobody else. The same blocks can look like a van livery, a private office or a paper bag; what changes is the look. This file has what you need to choose one: the method, the ready-made looks, the typefaces, and what the strongest sites in each trade do.

## Start from the business

- **Never start from the last look you used.** Start from this business: its logo, its photos, its shop front, its trade, the customers it wants.
- **Two Nooks for different businesses must not come out alike.** If you set a look for another business in this conversation, at least two of these must differ: page base, heading face, action colour.
- **A ready-made look is a starting point, never the answer.** Its action colour always gives way to the business's own colour, when it has one.

## Where the colours come from

In this order:

1. **The business's own colours.** The logo, the sign, the shop front, the uniform, the van, the packaging, the existing website. Look at the logo and their photos with `view_images`. If they have a website, read its stylesheet for the colours its buttons and headings use. Write down two or three colours: a dark one, a light one, a loud one.
2. **Their photos.** When there is no logo colour, take the colours the photos already have: the flowers, the bread crust, the green of the gardens, the wood of the room. The look should sit well beside the cover photo.
3. **What they shared:** a website, a theme, a brand guide, a Canva Brand Kit, an Instagram or Pinterest they like. A brand guide's colours and fonts are theirs: use the colours exactly, and the nearest typeface in the library. A site or theme they admire gives the feel (light or dark, the kind of lettering, the button shape); their own colours still win.
4. **The trade and the competitors.** When the business has nothing of its own, start from the trade table below and the competitors you looked at in research. Aim to look better than the best of them and different from all of them: if every local competitor is navy and gold, this one shouldn't be.

Take patterns, never a site's whole look, and never name or point at another site anywhere on the owner's page.

Tell the builder in one line where the colours came from ("the green of your shop front and the marigold in your logo").

## The method, in this order

You choose surfaces only. HereNook works out the colour of every word on a button, card, band and highlight so it reads. The one pair you set yourself is the page colour and the page text colour.

**1. Page base: light, coloured or dark.** The biggest single difference between two looks.
- **Light** (white, stone, off-white) when the photos carry the colour: gardens, food, clinics, anything bright and practical.
- **Coloured** (a pale tint of their own colour: cream, butter, mint, blush) when one colour is the business: a bakery's paper bag, a brand everyone knows by its colour.
- **Dark** (near-black, deep green, navy, indigo) for calm, discretion or evening: advisers who want a private-office feel, an editorial salon, a wine bar, a florist whose flowers glow on dark.
- Set `pageColor` and `textColor` together. The text colour is their darkest colour on a light page, their lightest on a dark one, and must read at 4.5 to 1 or better.

**2. Heading face.** Typeface carries the trade more than colour does.
- Narrow capitals (`barlow-condensed`, `uppercase`, `bold`) for trades and call-outs.
- A newspaper or book serif (`newsreader`, `eb-garamond`), often `light`, for advisers, lawyers, planners.
- A high-contrast serif (`bodoni-moda`) for salons, boutiques, florists, events.
- A round, warm serif (`young-serif`) for bakeries, cafés, delis, makers.
- A tight modern sans (`geist`) for finance, mortgages, accountants, clinics, tech.
- Then the text face: `dm-sans` (automatic) suits most; `instrument-sans` beside a serif heading; `barlow` beside Barlow Condensed; `geist` beside Geist; `lora` or `eb-garamond` for a bookish page.

**3. One action colour.** `accentColor` paints every button a visitor can press. One loud colour that appears only where they act, never a muted one.
- It must stand out from the page: a deep colour on a light page, a bright one on a dark page.
- Take it from the business first (the loudest colour in the logo).
- `bandColor` is for the one or two sections set to `contrast`: usually their darkest colour on a light page, their lightest on a dark one.
- `highlightColor` is the Announcement card: a second colour of theirs, or the action colour again.
- `cardColor` is every card: white or one step lighter or darker than the page. On a dark page, a step lighter than the page.

**4. Corners and button shape.** Pick one feel per look.
- `square` for bakeries, trades, garden designers, editorial salons.
- `soft` for mortgages, clinics, friendly trades.
- `round` corners with `pill` buttons for boutiques, beauty, modern finance and planners.

**5. Card edge.** The strongest sites use flat colour, not soft shadows.
- `none` for calm and editorial (advisers, salons, galleries).
- `line` for a quiet outline (clinics, florists, a rate table).
- `dashed` for paper and homemade (bakeries, markets).
- `bold` or `stamped` for trades, gyms and anything loud.
- `lifted` only when the business's own site uses soft shadows.

**6. Page width** (`width`, Spacious pages). `column` is automatic: the page keeps to a column on a wide screen. `full` makes the page as wide as the window: the words stay in the same column, and backgrounds, bands and (with a look sheet) photographs reach the edges. Choose `full` whenever the Nook gets a look sheet; a column is the surest sign of a template on a large screen.

Labels (`labelFace`): `text` is automatic; `ibm-plex-mono` gives job tickets and workshops; `geist-mono` suits numbers and finance; `barlow-condensed` suits trades.

### Watch for

- **A dark page and `soft` sections.** A `soft` section takes the palette's near-white with the page's own text colour, so on a dark page its words disappear. On a dark page, set sections to `inherit`, one `contrast` band, or a section `color` a step lighter than the page.
- **A section's own `color`** keeps the page's text colour unless you give the section a `textColor`. Pick one the words read on.

### One section or one card in its own colour

The look colours the whole page. These give one place its own colour, in `apply_changes`. Use one or two on a page, where they help a visitor act; a page where every section has its own colours looks like a template.
- **A section's words:** `sections[].textColor`, for example a yellow heading over a dark reviews section. `""` gives back the page's text colour.
- **A section's buttons:** `sections[].buttonColor` in place of the action colour, for example dark buttons in a pale price list on a dark page. HereNook makes the words on the buttons read.
- **A photo behind a whole section:** `sections[].imageId` with `photoStyle: "background"`. A dark wash keeps the words readable. Good for the first section and the contact section; `"banner"` gives back the photo under the heading.
- **One card's own colour:** `cardColor` in a Nooklet's `content`, for example the chat card in the action colour so it is the first thing a visitor sees. `null` gives back the look's `cardColor`. `get_nook` shows each card's `cardColor`.
- **A photo behind a Services, Menu, Hours, Contact or Documents card:** `imageAssetId` and `imageAlt` on the Nooklet itself.
- **An arch-shaped cover** (`coverShape: "arch"`, some starters have one) cuts off the corner of the cover's caption on a wide screen. If the desktop picture shows that, set `coverShape` to `soft` or `square`.
- **A custom design** (the Nook's outline shows one) shows the look only when the layout is Compact. Don't change the layout to get a look without asking.
- **The palette** still sets `soft` sections and the automatic colours. Leave it as it is unless a `soft` section clashes with the look; then pick the palette closest to the page.

## Ready-made looks

The `looks` that `list_designs` returns, copied here so you don't need to call it. Send a look's `design` to `set_design` as it is, then change the action colour and anything else the business needs. Call `list_designs` only when a face or look you want is not here.

**Standard look** (`standard`): HereNook's own look: the palette's colours, forest-green buttons, cream cards. Use it to go back, never to start a new business.
```json
{ "pageColor": "", "textColor": "", "look": null }
```

**Van livery** (`van-livery`): trades and call-outs: heating, plumbing, electricians, movers. Loud, square and sure of itself.
```json
{ "pageColor": "#f3f1ea", "textColor": "#111315", "look": { "accentColor": "#ff5a1f", "cardColor": "#ffffff", "bandColor": "#111315", "highlightColor": "#ff5a1f", "corners": "square", "buttonShape": "square", "cardEdge": "stamped", "displayFace": "barlow-condensed", "textFace": "barlow", "headingWeight": "bold", "headingCase": "uppercase", "labelFace": "ibm-plex-mono" } }
```

**Private office** (`private-office`): advisers, planners, lawyers, anyone whose clients want calm and discretion.
```json
{ "pageColor": "#10221b", "textColor": "#efe6d2", "look": { "accentColor": "#c9a961", "cardColor": "#152a21", "bandColor": "#efe6d2", "highlightColor": "#efe6d2", "corners": "square", "buttonShape": "square", "cardEdge": "none", "displayFace": "newsreader", "textFace": "instrument-sans", "headingWeight": "light" } }
```

**Clear numbers** (`clear-numbers`): mortgages, finance, clinics and tech: crisp, bright and easy to scan.
```json
{ "pageColor": "#ffffff", "textColor": "#0b1b3a", "look": { "accentColor": "#2447f9", "cardColor": "#f1f5ff", "bandColor": "#0b1b3a", "highlightColor": "#0b1b3a", "corners": "round", "buttonShape": "pill", "cardEdge": "none", "displayFace": "geist", "textFace": "geist", "headingWeight": "bold", "labelFace": "geist-mono" } }
```

**Paper bag** (`paper-bag`): bakeries, cafés, delis and makers: warm, printed, a little homemade.
```json
{ "pageColor": "#f6ecd9", "textColor": "#3b1f12", "look": { "accentColor": "#c8421e", "cardColor": "#fffaf0", "bandColor": "#3b1f12", "highlightColor": "#f2d39a", "corners": "square", "buttonShape": "soft", "cardEdge": "dashed", "displayFace": "young-serif" } }
```

**Monograph** (`monograph`): builders, architects and studios: one photograph across the page, the name set on it, no boxes. Its page runs the full width of the window.
```json
{ "pageColor": "#f4f1ea", "textColor": "#15171a", "look": { "accentColor": "#b4410f", "cardColor": "#f4f1ea", "bandColor": "#15171a", "highlightColor": "#15171a", "corners": "square", "buttonShape": "square", "cardEdge": "none", "displayFace": "newsreader", "textFace": "instrument-sans", "headingWeight": "light", "labelFace": "geist-mono", "width": "full" } }
```

## Typefaces

Each face id, what it can set (display is headings, text is body, label is the small capitals), and what it suits.

| Face id | Can set | Suits |
|---|---|---|
| `lora` | display, text | Warm and bookish. Bakeries, cafés, makers, tutors. |
| `dm-sans` | display, text, label | Plain and clear. Trades, clinics, services where the facts matter most. |
| `geist` | display, text, label | Tight and modern. Finance, mortgages, accountants, tech, studios. |
| `bodoni-moda` | display | High contrast and fashionable, headings only. Salons, boutiques, florists, events. |
| `eb-garamond` | display, text | Quiet and established. Advisers, lawyers, planners. |
| `newsreader` | display, text | A newspaper serif, light at size. Advisers, writers, galleries. |
| `young-serif` | display | Round, warm, a little homemade, headings only. Bakeries, cafés, delis, makers. |
| `barlow-condensed` | display, label | Narrow signage letters, best in capitals. Trades, garages, gyms, movers. |
| `barlow` | display, text | Sturdy and plain. Trades and services, beside Barlow Condensed. |
| `instrument-sans` | display, text | Quiet and precise. Planners, studios, clinics, beside a serif heading. |
| `ibm-plex-mono` | label | Typewriter labels with a workshop feel. |
| `geist-mono` | label | Clean modern labels, beside Geist. Finance and tech. |

Shapes: `corners` square, soft, round. `buttonShape` square, soft, pill. `cardEdge` none, line, dashed, bold, lifted, stamped. `headingWeight` light, regular, bold. `headingCase` as-written, uppercase.

## What the strongest sites in each trade do

From HereNook's own study of the best sites in six trades (November 2026). Starting points when the business has no colours of its own; the business's colours always win.

| Trade | Page | Heading | Action colour | Corners and edge |
|---|---|---|---|---|
| Heating, plumbing, trades | Cream or white, navy bands | Narrow capitals | Orange, red or teal, loud | Square or soft, flat, no shadows |
| Advisers, planners | Deep indigo or green, or warm stone with deep teal bands | Light serif, large | Brass, amber or lavender, used once | Square or pill, no boxes |
| Mortgages, finance | White, mint or pale sage, one dark band | Soft serif or tight sans | One bright blue or green, or butter | Soft (8 to 10px), flat |
| Bakeries, cafés | Cream or butter paper, a dark crust band (oxblood, chocolate, bottle green) | Round serif or Bodoni capitals | The crust colour | Square, no shadows |
| Salons, beauty | Near-black, or soft cream with forest green | High-contrast or newspaper serif | Cream pill on black, or an outline | Pill or hard square, hairline outlines |
| Gardens, landscaping | Stone or off-white, olive bands | Book serif, or a very large plain sans | Terracotta or deep olive | Square outline or pill |

Trades not in the table: take the nearest. A florist sits between salons and gardens; an accountant between advisers and mortgages; a clinic beside mortgages; a gym beside trades.

## Look at it

After every look change, look at the pictures (`view_nook`) before you show anyone. See the skill's look-check steps.
