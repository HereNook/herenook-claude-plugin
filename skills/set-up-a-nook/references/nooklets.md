# Nooklet fields

Made from the HereNook MCP server's own Nooklet list (scripts/build-herenook-plugin-reference.ts). Use these as `content` in `apply_changes` adds and updates. Text is plain text, never HTML. List entries get IDs automatically. At most 30 sections per Nook and 100 entries per Nooklet. Whether a plan allows a kind, and how many, is checked when you save: a `plan_required` error names the change that needs it.

## link (Link)

One button to a page elsewhere: an online shop, a form, a menu PDF, a map.

title (≤120, required), description (≤500), url (https, required to publish), imageAssetId + imageAlt (≤240), photoStyle: banner|side|background.

## services (Services)

What the business does for people, each with a price or "ask for a quote" and an optional book/contact button.

title, currency (CAD, USD, GBP, EUR, INR, AUD, NZD or JPY), services[]: {name, priceType: "From"|"Fixed price"|"Free"|"Ask for a quote", price (≤16 chars, e.g. "45"), unit (optional: once|month|year|session|hour|person), introPrice + introCount (optional, e.g. "7.99" for the first "12" months; not for once), priceNote, summary (≤280), includes, duration, action: "none"|"booking"|"link"|"contact", bookingId (a Booking Nooklet's id when action is booking), url (when action is link), actionLabel, imageAssetId, imageAlt}.

## products (Products)

Things the business sells, with prices, availability and a buy or enquire button.

title, currency (CAD, USD, GBP, EUR, INR, AUD, NZD or JPY), spaciousDescription, items[]: {name, priceType: fixed|from|quote, price ("0" shows Free), unit, introPrice, introCount (as for services), options, note, availability: available|enquire|unavailable, action: none|buy|enquire|contact (none = just the price, no link), url (for buy or enquire), imageAssetId, imageAlt}. action "contact" needs a Contact Nooklet on the page.

## gallery (Gallery)

A set of the business’s own photos: work, space, products.

title, spaciousEyebrow, spaciousDescription, photos[]: {imageAssetId (from import_image), caption (≤500), alt (≤240)}.

## menu (Menu)

Food and drink with categories, prices and dietary notes.

title, currency (CAD, USD, GBP, EUR, INR, AUD, NZD or JPY), note, items[]: {name, category (≤80), price (≤16 chars), description, dietary (≤300)}.

## hours (Hours)

Opening hours, with holiday exceptions. One per Nook.

title, zone (IANA, e.g. America/Vancouver, America/Toronto, Europe/London), note, days[7]: {day: Monday..Sunday, closed, periods: [{open:"09:00", close:"17:00"}]}, exceptions[]: {date:"YYYY-MM-DD", closed, periods, note}. Pass all seven days when you set days.

## info (Information)

FAQs or numbered steps ("How it works", "What to expect").

title, format: faq|steps, entries[]: {title (≤120), text (≤2000)}.

## contact (Contact)

Phone, WhatsApp, email and an enquiry form in one card. One per Nook.

title, note, items[]: {type: email|phone|whatsapp|enquiry, value (the address or number), label, note}.

## area (Location)

Where to find the shop, or the area a mobile business covers. One per Nook.

title, mode: shop|mobile, address (≤1000, the street address for a shop), places[] (towns served, for mobile), mapUrl (a Google Maps link).

## announcement (Announcement)

A dated notice: a sale, a closure, a new menu.

title (≤100), category (≤48), body (≤2000), startDate/endDate ("YYYY-MM-DD" or "": the days it is about; it stops showing after endDate), showFrom (optional "YYYY-MM-DD": hidden until that day; needs a plan with scheduling), actionId (another Nooklet’s id for the button, or ""), actionLabel (≤80). A starter’s example announcement has sample: true and shows visitors “Fictional example”: once its words are the owner’s, update it with sample: null.

## booking (Booking)

A Book button to the business’s booking page (Calendly, Square, Setmore and so on).

title, provider: Calendly|Cal.com|Acuity|Square|Setmore|SimplyBook|Other, providerLabel (the name when Other), url (https), note. Native HereNook booking is set up in Studio.

## recommendations (Recommendations)

Products or places the owner recommends, with optional affiliate disclosure.

title, items[]: {name, why, url, label, affiliate (boolean), disclosure (required when affiliate), imageAssetId, imageAlt}.

## video (Video)

A YouTube or Vimeo video.

title, url (YouTube or Vimeo), caption, transcript. Uploading video files is done in Studio.

## audio (Audio)

A podcast episode or audio clip link.

title, url, caption, transcript.

## documents (Documents)

Short written guides or policies shown as readable text.

title, items[]: {name, format: "TXT", purpose, body (≤20000)} for a written guide, or {name, format: "PDF"|"DOCX", purpose, file: "<fileId>"} for a file sent with request_file_upload.

## enquiry (Enquiry form)

A form visitors send to the owner’s HereNook Inbox.

title, introduction (≤2000), buttonLabel (≤80), replyExpectation (≤300, e.g. "We reply within a day").

## guided-chat (Guided chat)

A short question-and-answer chat that ends in a tailored suggestion and sends the answers to the Inbox.

Starts from a ready-made chat. Pass starter: "advisor"|"order"|"blank" and optionally persona (the name the chat speaks as). update_nooklet changes title (≤120), description (≤300), buttonLabel (≤60), persona (≤60), greeting (1 to 3 short messages, ≤400 each, e.g. ["Hi, I’m Amarjit.", "A few quick questions…"]) and replyExpectation (≤300). When you rename the persona, rewrite the greeting too: it often says the old name. Edit the questions and answers in Studio.

## articles (Articles)

The owner’s own posts (guides, news, stories), each on its own page that Google can find. This adds the section that lists them; write posts with save_article and make them live with publish_article.

title (≤120, the section heading, e.g. "Learn" or "Journal"), intro (≤300). One per Nook, paid plans. The posts are not Nooklet content: use list_articles, get_article, save_article and publish_article.

## youtube (YouTube feed)

The channel’s latest videos.

title, intro, channel (a YouTube channel link).

