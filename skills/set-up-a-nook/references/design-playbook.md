# Make it look finished

A Nook should look like a business you'd trust on first sight: photos first, a clear main button, and sections that each look different. Text-only cards stacked one after another look unfinished, even when the words are good. Use this every time you build or rework a Nook.

## The bar

Before you preview, check every point:

- [ ] A **cover photo** (`about.coverImageId`), wide, showing the place, the work or the product. Never a logo as the cover.
- [ ] An **opening headline and main button** (`page.openingHeadline`, `page.openingActionId`, `page.openingActionLabel`) pointing at the one thing visitors should do: book, order, call, visit.
- [ ] **Photos in at least half the sections**: a Gallery with 6 to 9 photos, section photos (`sections[].imageId`), Link cards with `imageAssetId` and `photoStyle: "banner"`, Services or Products entries with `imageAssetId`.
- [ ] **Each section dressed**: a short `overline` in capitals ("THE SUITE", "WHAT WE BAKE"), a one or two sentence `leadIn`, and backgrounds that alternate (`soft` on every second section, `contrast` at most once, for the main call to action). On a dark page, skip `soft`: see [looks.md](looks.md).
- [ ] **No wall of FAQs.** At most one List in `faq` format with 3 to 6 questions. Turn the rest into Services, Hours, Location or a Gallery caption, where the visitor expects them.
- [ ] **Spacious layout** for anything where photos sell: hospitality, food, beauty, trades with visible work, real estate, makers, florists. Compact for quick-action businesses: a clinic, a takeaway, a single service.
- [ ] Section navigation on (`page.showSectionNavigation: true`) when there are 4 or more sections on a Spacious page.
- [ ] **A look of its own**, from the business's colours and trade, checked with `view_nook`. See [looks.md](looks.md).

## How a section is put together

The page arranges cards by itself: cards alike in size share a row, a card with a picture and a button leads, a plain link becomes one slim row, and nothing is stretched or left with a hole. Your job is to give it good sections to arrange.

- **One clear lead per section.** The thing a visitor does there (a Sign-up, a Booking) goes first, with a picture. Other cards support it.
- **Say each thing once.** A section called "Our story" with one card called "Our story" shows the heading once. Give a card its own title only when it adds something.
- **Keep cards short.** One or two sentences on a Sign-up, Offer, Coupon or Booking, and the rest in `moreDetails` (what to bring, the plan for the day, parking). Visitors open it with "See all the details".
- **Words and pictures that do no job go in Text or List**, never in a kind bent to fit:
  - `text`: one piece of writing. Their story, a welcome, a note from the owner, one strong quote.
  - `info` (List): several things together, with one `format` for all of them. `cards` for reasons to choose them or short testimonials, `facts` for a few numbers, `logos` for partners and press, `sponsors` for sponsors in grades (Platinum, Gold…: big posters for top grades, logos or just names for others), `people` for a team, `steps` for how it works or a story by date, `faq` for questions.
  - Sponsors and partners are a List, not Recommendations: `sponsors` when they come in grades or levels, `logos` when they are all alike.
- **Size and layout only when you mean it.** `cardSize: "main"` for the one card a section is about; `"slim"` for a Booking, Enquiry, Sign-up or Offer that is a side note. `spaciousColumns: "swipe"` on a section with five or more alike cards, so a phone visitor swipes sideways and the page stays short. Leave both alone otherwise.
- **Photos sized to their job.** A section photo on two or three sections, not all of them.

## Clear the Tidy list

`preview_nook` returns `tidy`: look problems in this draft, each with the call that fixes it (the main button missing at the top, a Sign-up below cards that only inform, a long list beside a short one, a card carrying all its text, a long scroll on a phone, example words nobody replaced). **Clear every one before you show the builder**, then preview again. It is the same list the owner sees at Publish in HereNook.

## Look at the page

The outline tells you what is on the page, not how it looks. `view_nook` gives you pictures of the draft at phone and desktop width: look before the builder does, phone first. The first screen, each section's lead, any card that looks empty, any word that is hard to read. Fix, then look again, at most three rounds. If `view_nook` can't take pictures, say so, clear the Tidy list, and ask the builder to look at the preview on their phone.

## Photos, in this order

1. **The business's own photos.** `find_page_photos` on their website, booking or listing pages (Airbnb, a menu site, an agency profile), then `import_images` the ones you choose. Plus anything the owner uploads.
2. **The owner's phone**, through `request_photo_upload`, when you have too few.
3. **Free stock photos for atmosphere only**: the town, the season, the ingredients, the kind of work. Use `search_stock_photos` when Pixabay is connected. Otherwise search the web for free-licence photos on Pexels or Unsplash, and import the direct image link (`images.pexels.com/…` or `images.unsplash.com/…`). Never present stock as their place, their team, their products or their customers.

Always `view_images` before you place anything. Choose by what the photo shows: wide and bright for the cover, details and people at work for the Gallery, a calm wide shot behind a section. Never photos of children. Never photos from a Google listing.

## Shapes that work

**Stay or venue (suite, B&B, event space)**
Cover: the best room. Opening button: book (Link to Airbnb or the booking page). Sections: THE PLACE (Gallery, 6 to 9), WHAT YOU GET (a List as `steps` or `cards`, or Services with photos), FIND US (Location with the area), GOOD TO KNOW (one short FAQ), WHAT GUESTS SAY (two or three short guest quotes in a List as `cards`, with where they came from in each `label`; the Reviews Nooklet is set up in Studio), BOOK (Booking or Link, `contrast`).

**Food (bakery, café, food truck, farm stand)**
Cover: the food, close. Opening button: order or visit. Sections: WHAT WE MAKE (Menu or Products with photos), THIS WEEK (Announcement), VISIT (Hours + Location), THE KITCHEN (Gallery), SAY HELLO (Contact).

**Appointments (salon, clinic, coach, tutor)**
Cover: the space or the work. Opening button: book. Sections: SERVICES (with prices, photos and `action: "booking"`), HOW IT WORKS (a List as `steps`), MEET (a `text` in their own words, or a List as `people` for a team), BOOK (Booking, `contrast`), FIND US.

**Advice (insurance, finance, legal, real estate)**
Cover: the advisor or a calm local scene (stock is fine here, as atmosphere). Opening button: book a first call. Sections: HOW I HELP (Services, "Ask for a quote"), HOW WE WORK TOGETHER (steps), A QUICK QUESTION (Guided chat, starter `advisor`), FIRST CALL (Booking, `contrast`), GET IN TOUCH.

**Trades**
Cover: finished work. Opening button: get a quote. Sections: WHAT WE DO (Services with photos), RECENT WORK (Gallery), WHERE WE WORK (Location, mobile), QUESTIONS (short FAQ), QUOTE (Enquiry, `contrast`).

## One call does it

Put the content in one `apply_changes`: `design` (layout), `page` (headline and main button; use `"added:N"` for a Nooklet you're adding in that call), the Nooklets, then `sections` (match them by their titles). Then `preview_nook`: check the bar above against its outline and clear its `tidy` list. Then give it its look with one `set_design` ([looks.md](looks.md)) and look at it with `view_nook`, all before you show the builder.
