# Make it look finished

A Nook should look like a business you'd trust on first sight: photos first, a clear main button, and sections that each look different. Text-only cards stacked one after another look unfinished, even when the words are good. Use this every time you build or rework a Nook.

## The bar

Before you preview, check every point:

- [ ] A **cover photo** (`about.coverImageId`), wide, showing the place, the work or the product. Never a logo as the cover.
- [ ] An **opening headline and main button** (`page.openingHeadline`, `page.openingActionId`, `page.openingActionLabel`) pointing at the one thing visitors should do: book, order, call, visit.
- [ ] **Photos in at least half the sections**: a Gallery with 6 to 9 photos, section photos (`sections[].imageId`), Link cards with `imageAssetId` and `photoStyle: "banner"`, Services or Products entries with `imageAssetId`.
- [ ] **Each section dressed**: a short `overline` in capitals ("THE SUITE", "WHAT WE BAKE"), a one or two sentence `leadIn`, and backgrounds that alternate (`soft` on every second section, `contrast` at most once, for the main call to action).
- [ ] **No wall of FAQs.** At most one Information Nooklet in FAQ format with 3 to 6 questions. Turn the rest into Services, Hours, Location or a Gallery caption, where the visitor expects them.
- [ ] **Spacious layout** for anything where photos sell: hospitality, food, beauty, trades with visible work, real estate, makers, florists. Compact for quick-action businesses: a clinic, a takeaway, a single service.
- [ ] Section navigation on (`page.showSectionNavigation: true`) when there are 4 or more sections on a Spacious page.

## Photos, in this order

1. **The business's own photos.** `find_page_photos` on their website, booking or listing pages (Airbnb, a menu site, an agency profile), then `import_images` the ones you choose. Plus anything the owner uploads.
2. **The owner's phone**, through `request_photo_upload`, when you have too few.
3. **Free stock photos for atmosphere only**: the town, the season, the ingredients, the kind of work. Use `search_stock_photos` when Pixabay is connected. Otherwise search the web for free-licence photos on Pexels or Unsplash, and import the direct image link (`images.pexels.com/…` or `images.unsplash.com/…`). Never present stock as their place, their team, their products or their customers.

Always `view_images` before you place anything. Choose by what the photo shows: wide and bright for the cover, details and people at work for the Gallery, a calm wide shot behind a section. Never photos of children. Never photos from a Google listing.

## Shapes that work

**Stay or venue (suite, B&B, event space)**
Cover: the best room. Opening button: book (Link to Airbnb or the booking page). Sections: THE PLACE (Gallery, 6 to 9), WHAT YOU GET (Information as steps, or Services with photos), FIND US (Location with the area), GOOD TO KNOW (one short FAQ), WHAT GUESTS SAY (two or three short guest quotes in an Information Nooklet, with where they came from; the Reviews Nooklet is set up in Studio), BOOK (Booking or Link, `contrast`).

**Food (bakery, café, food truck, farm stand)**
Cover: the food, close. Opening button: order or visit. Sections: WHAT WE MAKE (Menu or Products with photos), THIS WEEK (Announcement), VISIT (Hours + Location), THE KITCHEN (Gallery), SAY HELLO (Contact).

**Appointments (salon, clinic, coach, tutor)**
Cover: the space or the work. Opening button: book. Sections: SERVICES (with prices, photos and `action: "booking"`), HOW IT WORKS (Information as steps), MEET (About text plus a portrait), BOOK (Booking, `contrast`), FIND US.

**Advice (insurance, finance, legal, real estate)**
Cover: the advisor or a calm local scene (stock is fine here, as atmosphere). Opening button: book a first call. Sections: HOW I HELP (Services, "Ask for a quote"), HOW WE WORK TOGETHER (steps), A QUICK QUESTION (Guided chat, starter `advisor`), FIRST CALL (Booking, `contrast`), GET IN TOUCH.

**Trades**
Cover: finished work. Opening button: get a quote. Sections: WHAT WE DO (Services with photos), RECENT WORK (Gallery), WHERE WE WORK (Location, mobile), QUESTIONS (short FAQ), QUOTE (Enquiry, `contrast`).

## One call does it

Put the whole look in the same `apply_changes` as the content: `design` (layout, palette, type), `page` (headline and main button; use `"added:N"` for a Nooklet you're adding in that call), the Nooklets, then `sections` (match them by their titles). Then `preview_nook`, and check the bar above against its outline before you show the builder.
