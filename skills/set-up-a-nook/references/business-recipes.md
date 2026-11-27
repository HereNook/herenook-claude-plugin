# Which Nooklets suit which business

Starting points, not rules. Put what the visitor came for first, then how to act on it. Kinds are the `kind` values in [nooklets.md](nooklets.md).

## Design

- `layout`: `compact` (one tidy column, best on phones) suits almost everyone. `spacious` (magazine-style) suits places with strong photos, such as restaurants, florists and studios.
- `palette`: `oat` and `clay` are warm (food, home, beauty), `moss` is natural (gardens, wellness, outdoor), `ink` is bold (trades, fitness, professional), `baseline` is neutral.
- `type`: `warm-serif` (food, craft, hospitality), `character-serif` (boutique, creative), `clean-sans` (trades, professional, fitness).

## Recipes

**Bakery, café, food truck, farm stand**
`menu` (or `products` for packaged goods), `hours`, `area` (mode `shop`), `gallery`, `contact`. Add `announcement` for seasonal specials, closures or an event (its own `actionUrl` button for a form or tickets, plus `time` and `place`), `link` for online ordering.

**Restaurant**
`menu`, `hours`, `booking` (their reservation page) or `contact`, `area`, `gallery`, `info` (FAQ: parking, groups, allergies).

**Salon, barber, spa, beauty**
`services` with prices and `action: "booking"`, `booking`, `gallery`, `hours`, `area`, `contact`.

**Trades: plumber, electrician, landscaper, cleaner, painter**
`services` (priceType "Ask for a quote" unless prices are known), `area` (mode `mobile`, towns in `places`), `info` (FAQ: call-out areas, guarantees, how quotes work), `gallery` of their work, `contact`, `enquiry`.

**Insurance or financial advisor, mortgage broker**
`services` (the kinds of cover or planning, "Ask for a quote"), `info` with format `steps` ("How working together goes"), `guided-chat` with starter `advisor` (it ends in a tailored suggestion and sends the answers to the Inbox), `booking` for a first call, `area` (mode `mobile`), `contact`. Licence and designations only when confirmed. No promised returns or "best rates".

**Realtor**
`services` (buying, selling, valuations), `guided-chat` (starter `advisor`), `info` (steps for buyers or sellers), `recommendations` (local trades, movers), `booking`, `contact`.

**Clinic: dental, physio, chiropractor, massage therapy**
`services`, `booking`, `hours`, `area`, `info` (FAQ: new patients, direct billing, what to bring), `contact`. Check research for "accepting new patients" and say what is true today.

**Fitness, coach, tutor, music teacher**
`services` with `unit` (session, month), `booking`, `info` (steps: how a first lesson works), `gallery` or `video`, `contact`. A `guided-chat` (starter `advisor`) helps people pick a programme.

**Shop or maker: florist, boutique, bike shop, gifts**
`products`, `hours`, `area`, `gallery`, `contact`. `link` for an online shop. `services` for repairs or workshops.

**Professional services: accountant, lawyer, consultant**
`services`, `info` (steps), `booking` for a first call, `documents` (short guides), `contact`, `enquiry`.

**Club, community group, event, non-profit**
`announcement` for the next event (its own `actionUrl` button, `time` and `place`), `signup`, `info` (people) for the committee, `gallery`, `contact`. Thank sponsors with an `info` List in `format` `sponsors`: `grades` like Platinum and Gold (each with a `look` of poster, logo or name, and a `size`), and each sponsor's `grade`, picture and website.

## Section headings

Short and plain, in the owner's voice: "What we bake", "Book a visit", "Find us", "How it works", "Get in touch". Every Nook ends with a clear way to act: `contact`, `booking` or `enquiry`.
