# Nooklet fields

Made from the HereNook MCP server's own Nooklet list (scripts/build-herenook-plugin-reference.ts). Use these as `content` in `apply_changes` adds and updates. Text is plain text, never HTML. List entries get IDs automatically. At most 30 sections per Nook and 100 entries per Nooklet. Whether a plan allows a kind, and how many, is checked when you save: a `plan_required` error names the change that needs it.

## link (Link)

One button to a page elsewhere: an online shop, a form, a menu PDF, a map.

title (≤120, required), description (≤500), url (https, required to publish), imageAssetId + imageAlt (≤240), photoStyle: banner|side|background. Optional cardSize on a Spacious page: "main" (the whole row; on a card with a button, the button stands out: use it for the one thing visitors should do), "slim" (one slim row: title, one line and the button, no picture) or null (default: HereNook sizes the card to suit it and its neighbours).

## services (Services)

What the business does for people, each with a price or "ask for a quote" and an optional book/contact button.

title, currency (CAD, USD, GBP, EUR, INR, AUD, NZD or JPY), services[]: {name, priceType: "From"|"Fixed price"|"Free"|"Ask for a quote", price (≤16 chars, a number only, e.g. "45" or "45.50"), unit (optional: once|month|year|session|hour|person), introPrice + introCount (optional, e.g. "7.99" for the first "12" months; not for once), priceNote (with "From" only: up to 40 characters shows right after the price everywhere, e.g. "a square foot" or "plus travel"; a longer note shows under the price on a Spacious card and in the details elsewhere; with any other priceType it is not shown), summary (≤280), includes, duration (minutes as digits, e.g. "60"; a booking uses it as the visit length), variants (optional, 2 to 8 options of one service with their own price, e.g. sizes or hair lengths: [{label (≤60, e.g. "Small, under 20 lb"), price (a number only), duration (optional, minutes as digits)}]; with options, leave price empty and the list shows "From" the lowest), group (optional, ≤80, a heading that gathers services in long lists), popular (optional boolean), action: "none"|"booking"|"link"|"contact", bookingId (a Booking Nooklet's id when action is booking; "added:N" for one added in the same apply_changes call), url (when action is link), actionLabel, imageAssetId, imageAlt}.

## products (Products)

Things the business sells, with prices, availability and a buy or enquire button.

title, currency (CAD, USD, GBP, EUR, INR, AUD, NZD or JPY), spaciousDescription, items[]: {name, priceType: fixed|from|quote, price ("0" shows Free), unit, introPrice, introCount (as for services), options, note, availability: available|enquire|unavailable, action: none|buy|enquire|contact (none = just the price, no link), url (for buy or enquire), imageAssetId, imageAlt}. action "contact" needs a Contact Nooklet on the page. Optional cardSize on a Spacious page: "main" (the whole row to itself; on a card with a button, the button stands out: use it for the one thing visitors should do) or null (default: HereNook sizes the card to suit it and its neighbours).

## gallery (Gallery)

A set of the business’s own photos: work, space, products.

title (≤120, optional: leave it empty when the section heading already says it; the heading then names it), spaciousEyebrow, spaciousDescription, photos[]: {imageAssetId (from import_image), caption (≤500), alt (≤240)}.

## menu (Menu)

Food and drink with categories, prices and dietary notes.

title, currency (CAD, USD, GBP, EUR, INR, AUD, NZD or JPY), note, items[]: {name, category (≤80), price (≤16 chars), description, dietary (≤300)}. Optional cardSize on a Spacious page: "main" (the whole row to itself; on a card with a button, the button stands out: use it for the one thing visitors should do) or null (default: HereNook sizes the card to suit it and its neighbours).

## hours (Hours)

Opening hours, with holiday exceptions. One per Nook.

title, zone (IANA, e.g. America/Vancouver, America/Toronto, Europe/London), note, days[7]: {day: Monday..Sunday, closed, periods: [{open:"09:00", close:"17:00"}]}, exceptions[]: {date:"YYYY-MM-DD", closed, periods, note}. Pass all seven days when you set days. Optional cardSize on a Spacious page: "main" (the whole row to itself; on a card with a button, the button stands out: use it for the one thing visitors should do) or null (default: HereNook sizes the card to suit it and its neighbours).

## text (Text)

One piece of writing with an optional picture: the business’s story, about us, a welcome, a note from the owner, a mission, or one strong quote. Use it for anything that is only words to read; several short things together are a List.

title (≤120, optional: leave it empty when the section heading already says it, or for a lone quote), body (required to publish; ≤6000 characters of light Markdown: paragraphs, ## headings, - lists, 1. steps, > a quote, **bold**, *italic*, [links](https://…)). Write it in the owner’s voice from what they told you. Short writing shows whole on the card; longer writing shows its first paragraphs and “Read it all”. Optional picture: imageAssetId (from import_image) + imageAlt (≤240), photoStyle: banner (default) | side | background, photoFocus: top | center (default) | bottom (what stays in view when the card crops it). A tap opens all of it; keep the words in the fields too. Optional cardSize on a Spacious page: "main" (the whole row to itself; on a card with a button, the button stands out: use it for the one thing visitors should do) or null (default: HereNook sizes the card to suit it and its neighbours).

## info (List)

Several things shown together, one look for all of them: reasons to choose the business or short testimonials (cards), a few numbers (facts), partners and press (logos), sponsors in grades like Platinum and Gold (sponsors), a team or committee (people), how it works or a story by date (steps), FAQs (faq). Use it for anything that only shows words and pictures in a list; do not bend Recommendations or Gallery to it.

title (≤120, optional: leave it empty when the section heading already says it; the heading then names it), format: cards | facts | logos | people | steps | faq | sponsors (leave it out and HereNook picks one from the items), entries[]: {title (≤120, required: the name, number, question or step), text (≤2000; required for steps and faq, optional otherwise, not shown on logos), label (≤40, optional: a role for people, a date for steps, "Gold sponsor" for logos; not shown on sponsors), url (optional https link; cards, logos, people and sponsors), imageAssetId + imageAlt (optional picture from import_image: a card photo, a logo, a face, a sponsor’s poster or logo), grade (sponsors only: the name of one of the List’s grades, matched without case; null for no grade)}. sponsors puts sponsors in grades for clubs, events and non-profits: grades[] (up to 10, in order): {name (≤40, e.g. "Platinum"), look: poster | logo | name (how that grade’s sponsors show: their poster, their logo, or just their name), size: large | medium | small, icon (optional: crown | gem | trophy | medal | ribbon | star | heart | leaf), hideName (optional true: no heading for the grade)}. grades replaces the whole list; a grade keeps its sponsors when its name stays the same. Switching a List to sponsors with no grades starts Platinum (large posters), Gold (medium posters), Silver (large logos) and Bronze (medium logos), and puts each entry whose label starts with a grade’s name ("Gold partner") into that grade. A grade nobody is in is not shown; sponsors with no grade show last. Changing format never changes the entries. cards, facts, logos, people and sponsors always take the whole row. Optional cardSize on a Spacious page: "main" (the whole row to itself; on a card with a button, the button stands out: use it for the one thing visitors should do) or null (default: HereNook sizes the card to suit it and its neighbours).

## contact (Contact)

Phone, WhatsApp, email and an enquiry form in one card. One per Nook.

title, note, items[]: {type: email|phone|whatsapp|enquiry, value (the address or number), label, note}, spaciousDescription (optional, ≤300: the line under the heading on a Spacious card; left out, the card shows the note, else HereNook’s line “Questions, ideas, or something you’d like us to know? Let’s talk.”; "" shows no line; null in an update goes back to it). Optional cardSize on a Spacious page: "main" (the whole row to itself; on a card with a button, the button stands out: use it for the one thing visitors should do) or null (default: HereNook sizes the card to suit it and its neighbours).

## area (Location)

Where to find the shop, or the area a mobile business covers. One per Nook.

title, mode: shop|mobile, address (≤1000, the street address for a shop), places[] (towns served, for mobile), mapUrl (a Google Maps link). Optional cardSize on a Spacious page: "main" (the whole row to itself; on a card with a button, the button stands out: use it for the one thing visitors should do) or null (default: HereNook sizes the card to suit it and its neighbours).

## announcement (Announcement)

A dated notice: a sale, a closure, a new menu.

title (≤100), category (≤48), body (≤2000), startDate/endDate ("YYYY-MM-DD" or "": the days it is about; it stops showing after endDate), showFrom (optional "YYYY-MM-DD": hidden until that day; needs a plan with scheduling), time (optional, ≤60, e.g. "4:00 to 8:30 pm") and place (optional, ≤120, e.g. "Bell Performing Arts Centre, Surrey"): shown once beside the date, the button: actionUrl (optional, a web address the button opens, e.g. a registration form; leave actionId "") or actionId (another Nooklet’s id on this page, or ""), never both, and actionLabel (≤80, needed with either, e.g. "Register now"). Prefer actionUrl over adding a separate Link Nooklet for the same address: the button leaves with the Announcement after endDate. A starter’s example announcement has sample: true and shows visitors “Fictional example”: once its words are the owner’s, update it with sample: null. Optional picture: imageAssetId (from import_image) + imageAlt (≤240), photoStyle: banner (default) | side | background, photoFocus: top | center (default) | bottom (what stays in view when the card crops it). A tap opens all of it; keep the words in the fields too.

## booking (Booking)

Visitors book a time: on the Nook itself with HereNook’s own booking calendar (the Booking add-on), or through a Book button to the business’s booking page (Calendly, Square, Setmore and so on).

title, provider: HereNook|Calendly|Cal.com|Acuity|Square|Setmore|SimplyBook|Other, providerLabel (the name when Other), url (https; not for HereNook), note (≤2000). provider "HereNook" is HereNook’s own booking calendar (needs the Booking add-on): visitors pick a service, then a free time, and give their name and email. There is no approval step: the booking goes straight into the owner’s HereNook Calendar, and the visitor gets a reminder email. With it: durationMin (5 to 600, in steps of 5: the visit length when no service is linked), askPhoneAddress (true for businesses that go to the customer: visitors also give a phone number and address), reminders (up to 3 of 60|120|1440|2880|10080 minutes before; [] for none). To let visitors pick a service, give each Services entry action "booking" and bookingId this Booking Nooklet’s id (or "added:N"); its duration and options carry over. The times visitors can book start as Monday to Friday, 9 to 12 and 1 to 5 (Vancouver time). Once this Nooklet is saved, set the owner’s own days, hours, time zone, gap between bookings, notice and how far ahead with set_booking_hours, and each day’s last booking time as lastStart. Ask the owner which days they work, their hours and their last booking time first. Optional picture: imageAssetId (from import_image) + imageAlt (≤240), photoStyle: banner (default) | side | background, photoFocus: top | center (default) | bottom (what stays in view when the card crops it). A tap opens all of it; keep the words in the fields too. moreDetails (optional, ≤6000 characters of light Markdown: ## headings, - lists, 1. steps, **bold**, [links](https://…)): everything that does not fit on the card. Visitors open it with "See all the details". null removes it. Optional cardSize on a Spacious page: "main" (the whole row; on a card with a button, the button stands out: use it for the one thing visitors should do), "slim" (one slim row: title, one line and the button, no picture) or null (default: HereNook sizes the card to suit it and its neighbours).

## recommendations (Recommendations)

Products or places the owner recommends, with optional affiliate disclosure.

title, items[]: {name, why, url, label, affiliate (boolean), disclosure (required when affiliate), imageAssetId, imageAlt}. Optional cardSize on a Spacious page: "main" (the whole row to itself; on a card with a button, the button stands out: use it for the one thing visitors should do) or null (default: HereNook sizes the card to suit it and its neighbours).

## video (Video)

A YouTube or Vimeo video.

title, url (YouTube or Vimeo), caption, transcript. Uploading video files is done in Studio. Optional cardSize on a Spacious page: "main" (the whole row to itself; on a card with a button, the button stands out: use it for the one thing visitors should do) or null (default: HereNook sizes the card to suit it and its neighbours).

## audio (Audio)

A podcast episode or audio clip link.

title, url, caption, transcript. Optional cardSize on a Spacious page: "main" (the whole row to itself; on a card with a button, the button stands out: use it for the one thing visitors should do) or null (default: HereNook sizes the card to suit it and its neighbours).

## documents (Documents)

Short written guides or policies shown as readable text.

title, items[]: {name, format: "TXT", purpose, body (≤20000)} for a written guide, or {name, format: "PDF"|"DOCX", purpose, file: "<fileId>"} for a file sent with request_file_upload; spaciousDescription (optional, ≤300: the line under the heading on a Spacious card; left out, HereNook’s line “A useful starting point, ready to read before we meet.”; "" shows no line; null in an update goes back to it). Optional cardSize on a Spacious page: "main" (the whole row to itself; on a card with a button, the button stands out: use it for the one thing visitors should do) or null (default: HereNook sizes the card to suit it and its neighbours).

## enquiry (Enquiry form)

A form visitors send to the owner’s HereNook Inbox.

title, introduction (≤2000), buttonLabel (≤80), replyExpectation (≤300, e.g. "We reply within a day"). Optional picture: imageAssetId (from import_image) + imageAlt (≤240), photoStyle: banner (default) | side | background, photoFocus: top | center (default) | bottom (what stays in view when the card crops it). A tap opens all of it; keep the words in the fields too. Optional cardSize on a Spacious page: "main" (the whole row; on a card with a button, the button stands out: use it for the one thing visitors should do), "slim" (one slim row: title, one line and the button, no picture) or null (default: HereNook sizes the card to suit it and its neighbours).

## guided-chat (Guided chat)

A short question-and-answer chat that ends in a tailored suggestion and sends the answers to the Inbox.

Starts from a ready-made chat. Pass starter: "advisor"|"order"|"blank" and optionally persona (the name the chat speaks as); the fields below may come with the add too. update_nooklet changes title (≤120), description (≤300), buttonLabel (≤60), persona (≤60), greeting (1 to 3 short messages, ≤400 each, e.g. ["Hi, I’m Amarjit.", "A few quick questions…"]) and replyExpectation (≤200, e.g. "within a day"). When you rename the persona, rewrite the greeting too: it often says the old name. To write the owner’s own questions, send start, steps and outcomes together (they replace the starter’s). start: the first step’s id. steps[] (up to 24): {id, type: single|multiple|text, prompt (1 to 3 short messages, ≤400 each), label (≤60, how the answer is named in the Inbox, e.g. "Breed"), options (2 to 8 for single and multiple, [] for text): [{id, label (≤80), reply (optional, ≤300, a short reaction in the owner’s voice), next (optional)}], next (where the step goes; a single-choice step may send each option somewhere instead), why (optional, ≤400), max (optional, multiple only), optional (optional boolean, text only), placeholder (optional, text only)}. A next is a step id, an outcome id, or "@outcome" (the first outcome whose match fits the answers). Every path must end at an outcome. outcomes[] (1 to 6): {id, style: guide|summary, title (≤120), intro (≤400), points: [{id, text (≤200), when (optional {step, options: [option ids]})}], checklist: [{id, text (≤160)}], links (optional: Nooklet ids, up to 4; leave out for none), bookingId (optional, a Booking Nooklet’s id for a Book button), match: [{step, options: [option ids]}] ([] matches anyone), fine (≤300, small print), sendLabel (≤60, e.g. "Send my answers")}. After the outcome, visitors can send their answers to the Inbox with a verified email. Ids are letters, numbers, - and _, unique in the whole Nook: prefix them, e.g. "groom-breed", "groom-breed-poodle". Optional picture: imageAssetId (from import_image) + imageAlt (≤240), photoStyle: banner | side (default) | background, photoFocus: top | center (default) | bottom (what stays in view when the card crops it). A tap opens all of it; keep the words in the fields too. Optional cardSize on a Spacious page: "main" (the whole row; on a card with a button, the button stands out: use it for the one thing visitors should do), "slim" (one slim row: title, one line and the button, no picture) or null (default: HereNook sizes the card to suit it and its neighbours).

## articles (Articles)

The owner’s own posts (guides, news, stories), each on its own page that Google can find. This adds the section that lists them; write posts with save_article and make them live with publish_article.

title (≤120, the section heading, e.g. "Learn" or "Journal"), intro (≤300). One per Nook, paid plans. The posts are not Nooklet content: use list_articles, get_article, save_article and publish_article.

## signup (Sign-up)

Let people sign up for an event, class, volunteer shift or potluck: how many are coming (or which spot they take), with a verified email. The owner sees the list, marks people paid and checks them in, in HereNook Studio. HereNook never takes the money: prices are text and the owner says how to pay.

title (≤120, required), description (≤1000), date ("YYYY-MM-DD" or "" for no date), start and end ("HH:MM" or ""), zone (America/Vancouver, America/Toronto, America/New_York, Europe/London, Europe/Paris, Asia/Kolkata, Australia/Sydney or UTC), venue (≤160), address (≤240), style: counts ("how many of each": tickets, class seats) | spots ("pick a spot": volunteers, potluck dishes), currency (CAD, USD, GBP, EUR, INR, AUD, NZD or JPY), types[] (1 to 8): {label (≤60, e.g. "Adults", "Children 5 and up", or a spot like "Rice dish"), price (a number only, "0" for free, "" for none), cap (a whole number, or null for no limit; every spot needs one)}, cap (people or spots in all, or null), maxPerEntry (1 to 50, default 10), waitlist (true keeps a waitlist when full), showLeft (show "places left"), questions[] (up to 5): {label (≤120), type: text|choice|yesno, options (2 to 8 {label} for choice, [] otherwise), required}, askPhone: off|optional|required, payment: none|interac|cash|other, payTo (the email that takes Interac e-transfers), payNote (≤300; for other, how to pay), closes: start (needs date and start) | at (with closesAt "YYYY-MM-DDTHH:MM") | never, closed (true closes sign-ups now), reminder (an email the day before), buttonLabel (≤40, e.g. "Get tickets"), confirmNote (≤500), moreDetails (optional, ≤6000 characters of light Markdown: ## headings, - lists, 1. steps, **bold**, [links](https://…)): everything that does not fit on the card. Visitors open it with "See all the details". null removes it. It also shows on the sign-up page; keep description to one or two sentences when you use it. imageAssetId (optional, from import_image: an event poster or photo; the card shows it and a tap opens all of it) + imageAlt (≤240), photoStyle: banner (default) | side | background, photoFocus: top | center (default) | bottom (what stays in view when the card crops it; top keeps a tall poster’s name in view). Put the day, place and prices in the fields too: people read those, not the picture. Priced types need a payment way. Who signed up is private: it is never readable through these tools, only in Studio. A type people hold can’t be removed, and a limit can’t go below the people already signed up. Optional cardSize on a Spacious page: "main" (the whole row; on a card with a button, the button stands out: use it for the one thing visitors should do), "slim" (one slim row: title, one line and the button, no picture) or null (default: HereNook sizes the card to suit it and its neighbours).

## youtube (YouTube feed)

The channel’s latest videos.

title, intro, channel (a YouTube channel link).

