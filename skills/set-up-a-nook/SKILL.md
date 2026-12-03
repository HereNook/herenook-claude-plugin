---
name: set-up-a-nook
description: Set up a new HereNook Nook (a business's web home) with the HereNook tools, for your own business or for a client. Interviews the person building, researches the business on the web, checks the findings with them, builds, gives the Nook a look of its own and checks it by looking at pictures, then previews and publishes. Use when someone wants a Nook, page, site or online presence for a business, or names a business to set up on HereNook.
---

# Set up a Nook

A Nook is a business's web home on HereNook, made of blocks called Nooklets: Services, Menu, Hours, Contact, Location, Booking, Gallery and more. A Nook is there to win customers. Every choice should make it easier for a visitor to understand the business and take the next step: call, book, order, visit.

The person you talk to is **the builder**. Often it is someone setting up a Nook for a client who is busy or not comfortable with technology. Sometimes it is the owner. Ask once, early: "Is this your own business, or are you setting it up for someone?"

## Keep it light

You have no browser and need none. Never use a browser, Chrome or computer control for HereNook: not to upload, not to edit, not to check. Everything goes through the HereNook tools. If a tool can't do something, say so and give the Studio link; don't find a way around it.

Tool results are short. Keep them that way:

- Build with `apply_changes`: About, design, socials and all the Nooklets in **one call**. Use the single tools only for one small fix.
- Read with `get_nook`'s outline. Pass `nookletIds` to read only the Nooklets you need. Never use `include: "full"`.
- Don't call `describe_nooklets` or `list_designs` to plan a build (call `describe_nooklets` only when an error sends you there). The fields are in [references/nooklets.md](references/nooklets.md), the choices for each kind of business are in [references/business-recipes.md](references/business-recipes.md), how to make it look finished is in [references/design-playbook.md](references/design-playbook.md), and the ready-made looks and typefaces are in [references/looks.md](references/looks.md).
- After a save, trust the revision it returns. Don't read the Nook again to check.

## 1. Check the account

If the HereNook tools aren't available, HereNook isn't signed in yet. Say so in one line and tell them how to connect: in the Claude app, open the connectors menu in the message box (or Customize, Connectors), choose HereNook and connect; in Claude Code, type `/mcp` and choose herenook; in ChatGPT, add HereNook from Apps in Settings. HereNook's sign-in page opens: sign in and click Allow. Meanwhile, go on with the interview.

Call `get_account`. If `canBuildWithAI` is false, say that building with AI apps is part of HereNook's Paid plan and that they can see their plan in HereNook, in Settings, then Plan and billing. Stop there. Never quote prices or push an upgrade.

Keep its `addOns` in mind for the plan. A Nook can only hold the add-ons it has: a new one starts with `everyNook`, and the owner can put one from `canPlace` on it in their Settings. Never plan a page around one in `notAdded`. If the owner wants one, say it is an add-on their account doesn't have yet, and build without it.

## 2. Interview the builder

The builder already knows most of what matters. Ask in short rounds, two or three questions at a time, in plain words. "Don't know" is a fine answer; research will look for it.

1. The business name, and what they do, for whom.
2. Where they work: a shop address, or the towns and areas they cover.
3. How customers should reach them: phone, email, WhatsApp, a booking link, walk in.
4. Hours, prices and services, if known.
5. Where they show up online: website, Instagram, Facebook, LinkedIn, a directory or register, a Google Maps link.
6. If the builder is on the HereNook team and this is for a client: the owner's email, for the handover.
7. Anything the owner especially wants said, or never said.
8. The look they have in mind (see below).

Must-haves before you build. Ask again for anything still missing after research:
- the name, what they do and where
- at least one way to reach them
- the owner's email when it's for a client
- at least one photo or logo of their own, or the owner will add photos from the upload link (step 6)

### Standard, or a design of its own?

Ask this before any research, in these words or close to them, and wait for the answer:

> "Would you like a standard Nook, or a design of its own?
>
> **Standard:** HereNook's own layouts with your colours and photos. You can change all of it yourself in HereNook, with no AI.
>
> **A design of its own:** a page designed just for this business. You can change less of it yourself in HereNook: the words, photos, prices and hours, the colours and typefaces. For any change to the design, such as the layout or making a new section fit, you rely on an AI app like Claude or ChatGPT."

**Always say that limit before a design of its own,** even when they asked for one themselves, and get a yes to it. Nobody should find out later that they can't change their page's design in HereNook.

If it is for a client, ask who will look after the Nook, because the answer is about them. If they say "you choose", choose a standard Nook when whoever looks after it won't be using an AI app, and a design of its own when they will. Say which, and why, in one line. They can change their mind later: a standard Nook can be given a design of its own, and the owner can switch that design off in HereNook.

The rest of this skill says where the two part ways.

### Ask about the look

Ask in these words, or close to them:

> "Do you have a look in mind? A website you like, a theme or style, a brand guide, or colours you always use? Share whatever you have. I'll use it as a guide and never copy anyone's site. If you don't have any of these, that's fine."

Many people don't know where to find these. If they seem unsure, offer the ones that fit, one line each:

- **A website you like the look of:** send the link, or a screenshot from your phone. It doesn't have to be in your trade.
- **Your logo, sign or shop front:** a photo is enough.
- **A brand guide:** whoever made your logo usually has one, often a PDF with your colours and fonts. Ask them for it.
- **Canva:** if you make posters or posts in Canva, its Brand Kit lists your colours and fonts. A screenshot is enough.
- **Your current website's theme:** on Squarespace, Wix, Shopify or WordPress, the theme's name is in the site's Design or Themes settings. The name or your site's link is enough.
- **Instagram or Pinterest:** your own feed, or an account or board whose look you love. The link is enough.

If they have none of these, say it's fine, and confirm the kind of business in one line:

> "No problem. So you're a florist in Langley, mostly weddings and everyday bouquets, is that right? I'll look at your competitors and at the best-designed sites in your trade anywhere, then show you three different directions for your page, on your own content, and you choose."

For a standard Nook, end it this way instead: "I'll choose colours and lettering that suit you, and you can change them any time."

Never skip that confirmation: the research and the look both depend on the kind of business.

## 3. Research

Research is a core step: it is where you add the most value. Use your own web search and page reading. It does three jobs:

1. **Fill gaps** the interview left (hours, address, services).
2. **Find more worth showing.** The builder said "group benefits for trades", and their agency page also lists wealth planning for business owners. That's a suggested Service.
3. **Catch what's out of date or contradicts.** The builder's notes say "taking new clients", but the clinic's own page says the list is full. Say so before the page says the wrong thing.
4. **Look at their competitors**, to build something better than all of them. See below.

Keep it bounded:
- The business's own pages first: website, profiles, agency or employer page, licence register.
- Then up to about six targeted searches. Read only the pages that answer something.
- Keep short notes with the link for each fact. Don't carry whole pages around.
- Stop when the must-haves are covered and you've looked for more, for conflicts and at the competitors.

### Competitors

Find three to five:
- the same trade nearby (search the trade and the town)
- the best-known in the trade anywhere
- one related business that does something especially well (a florist can learn from a bakery's pre-orders)

If the builder shared a site or style they like, look at that too.

For each one, note what works and what's missing, in how it looks and in what it does:
- **How it looks:** the page colour, the lettering, the buttons, how photos are used.
- **What it does:**
  - how a customer books, orders or asks for a quote, and how many taps that takes on a phone
  - whether prices and hours are easy to find
  - real photos of the work, and reviews
  - delivery areas or a service map
  - anything they lack that HereNook has: booking, a guided chat, offers, stamp cards, sign-ups

The aim is a Nook better than the best of them, in looks and in features. Take patterns, never their words, photos, logos or exact look. Never name or point at a competitor or an admired site anywhere on the owner's page; they belong in the chat with the builder only. Open at most five of their sites, and keep a line or two of notes each. A plain search for a trade and a town often returns directories and "ten best" lists. Those are not the competitors' sites: take the business names from them, then open each business's own site.

### The best-designed sites in the trade

Only for a design of its own. For a standard Nook, skip this part.

Competitors show what customers nearby are offered. They rarely show how good a page can be. Also find two or three of the best-designed sites for this kind of business anywhere: search the trade with words such as "best website", "award" or "studio", and look at well-known names in the trade in big cities. For each, note its design as patterns you could draw from memory:
- **The first screen:** a photograph from edge to edge, the name in very large type, words beside a picture.
- **The main offer:** wide rows, a list with prices, a wall of photographs, a few large tiles.
- **The proof:** figures, quotations, finished work.
- **The ask:** where the main button sits, and what it says.
- **Colour and lettering:** light or dark, the kind of typeface, how much is left empty.

These are what the three directions in step 7 are made from. Patterns only: never a site's words, pictures or exact look.

### Report

Report in **one short list**, with a link for each finding:

- **Confirmed**: what research agrees with
- **New**: what's worth adding, as suggestions
- **Conflicts**: where sources disagree, or the builder's notes look out of date
- **Not found**: must-haves still missing
- **Design**: the two or three best-designed sites you found, and one line on what makes each work.
- **Competitors**: who you looked at, what the best of them do well, and how this Nook will beat them. Make each point concrete. For example: "Two of the three make you phone to order; yours will take orders on the page, with delivery areas shown."

The builder decides. Nothing they haven't confirmed goes on the page.

## 4. Plan, in a few lines

A Nook wins customers when it looks finished: photos first, one clear main button, sections that each look different. Read [references/design-playbook.md](references/design-playbook.md) now and plan to its bar, not just the text.

Pick the Nooklets from [references/business-recipes.md](references/business-recipes.md), in the order a visitor needs them: what they came for first, then how to act. Usually 4 to 7 sections. Include what beats the competitors: anything they make hard that this Nook can make easy. Promise only what HereNook has. Say the plan in a few lines: the layout, the cover photo, the main button, then the sections in order with their photos. The look comes after the content is in (step 7): for a design of its own, say that you will then show them three directions to choose from, unless they already have a look in mind. Wait for an OK.

## 5. Build

1. `create_nook` with the name and an `idempotencyKey` (for example the business name in lowercase), so a retry never makes two Nooks.
2. Photos first (step 6): gather and `import_images` enough for the cover, the Gallery and the section photos, then `view_images` and decide which goes where.
3. **One** `apply_changes` with everything: `about` (descriptor, tagline, introduction, coverImageId, logoImageId), `design` (the layout; the look follows in step 7), `page` (opening headline and main button), `socials`, every Nooklet as an `add` with its photos, and `sections` (overline, lead-in, background, photo). Use `newSectionTitle` to group Nooklets; adds with the same heading share a section. Pass an `idempotencyKey`.
4. Check the outline from `preview_nook` against the bar in the playbook, and clear its `tidy` list: each entry names a look problem and the call that fixes it. Fix everything with one more `apply_changes`, then give it its look (step 7) before you show the builder.
5. If a change fails, the error names the change and the field ("Change 3 (add, services): “services[1].price” …"). Nothing was saved. Fix that field and send the whole call again. `preview_nook` and `publish_nook` list everything that stops a publish at once, each naming its Nooklet: fix them all in one `apply_changes`.
6. **A price that only makes sense with its unit** (a square foot, a room, a linear foot): give the service `priceType: "From"` and put the unit in its `priceNote` ("a square foot"). A note of up to 40 characters shows right after the price wherever the price shows, so no visitor can read "From $420" as the price of the whole job.
7. **Three things worth knowing as you build:** the opening headline (`page.openingHeadline`) shows under the name only when there is no tagline, so give one or the other. A Documents or Contact card carries a line of HereNook's own unless you set `spaciousDescription`: the owner's words, or "" for no line. A section started with `newSectionTitle` goes where `position` says among the sections (0 is first). Give every section a short `navLabel`, one to three words ("Packages", "The place", "Contact"): the top menu cuts a long title off with dots. And leave a service's duration out where minutes mean nothing: a wedding package is not "480 min".

## 6. Photos

In this order:
1. The business's own photos, from its own pages: call `find_page_photos` with its website, its Airbnb or booking listing, or an agency or menu page. You see small pictures of what's there; `import_images` the ones you choose (their links are in the answer). Do this before asking anyone for photos.
2. Photos attached in ChatGPT: `add_chat_file` (kind `photo`). Photos the builder has on their computer: `request_file_upload` (kind `photo`) shows an upload card in the chat for each one (see Files). Photos on the owner's phone: `request_photo_upload` gives the owner a link to add them from their phone. `list_images` lists the account's library, newest first; it's shared by all this account's Nooks, so look before you use anything from it.
3. Before you place photos, look at them: `view_images` shows up to 6 at a time as small pictures. Choose the cover and the Gallery from what they actually show, then place them in one `apply_changes` (`about.coverImageId`, and a `gallery` with `photos`). Never place photos you haven't looked at.
4. Free stock photos for atmosphere (the town, the season, the kind of work), never as if they were the business's own place, team or products: `search_stock_photos` when Pixabay is connected, otherwise free-licence photos from Pexels or Unsplash by their direct image link. Many results on those sites are computer-made pictures: choose real photographs, look at each with `view_images` before you place it, and never let a made-up picture stand for work the business did. See the playbook.

Never use photos of children, photos from a Google listing, or photos that clearly belong to someone else.

## When HereNook says no

Every refusal, from a tool or from the upload card, comes with the reason and a fix (`error.message` and `error.fix` from a tool; "Reason: … Fix: …" from the card).
- If you can do the fix yourself without changing what the builder gave you, do it, then try again once: shrink the photos inside a PDF that's too big, re-export a PDF that won't open, convert a HEIC photo to JPEG, ask for a new card when one expired. Tell the builder in one line what you did.
- If only a person can do it (reconnect HereNook, change plan, free up storage, the owner's own Studio after a handover), tell the builder the reason and the fix in plain words, in that order. Don't guess at another cause, and never work around it with a browser.
- `release_by_admin` means a HereNook admin checks and releases this builder's Nooks. Don't publish, take offline or hand over, and don't retry. Say the Nook is saved and ready for the admin to check, and show the preview link from `preview_nook` they can send along.

## Files (PDF, Word or a photo)

When the Nook needs a document (house rules, a menu, a price list, a welcome pack, a brochure), ask first, in one message:

> "Do you have it as a PDF? If so, I'll open an upload card for you to drop it into. If not, tell me what it should say, or send me something to work from (an old guide, a photo of a printed menu, a Word file), and I'll make it and put it on the Nook."

**They attached it in ChatGPT.** `add_chat_file` with the attachment as `file` and the kind; it answers with the `imageId` or `fileId` straight away, with no card. If it can't fetch the attachment, fall back to the upload card below.

**They have the file.**
1. Check the size if you can see it: documents up to 10 MB, photos up to 5 MB. If it's bigger, make a smaller copy with exactly the same content (shrink only the photos inside it) and give it to them.
2. `request_file_upload` with the kind and the name visitors should see. An upload card appears under your message in Claude's or ChatGPT's chat.
3. Say in one line: "Drop the file into the card. If I'm asking to use HereNook, allow it." A file dropped early waits in the card and goes by itself once the link arrives. Don't try to send it yourself from the chat: its sandbox can't reach HereNook.
4. When they say it's in, or the card tells you, `check_upload` with the `uploadId` gives the `fileId` (or `imageId`).

**They don't have it, or they sent a reference.**
1. Gather what it must say: ask for anything missing, and read every page of a reference they sent. Keep their facts exactly: times, prices, rules, names, numbers.
2. `make_document`: a title, a short subtitle, then blocks in order. `facts` for the 2 to 4 key facts in a row of boxes (check-in, check-out, quiet hours, guests), `heading`, `paragraph`, `list`, `note` for one rule that must stand out, `photo` with an imageId from the library. HereNook makes the PDF in the Nook's colours and type as they are at that moment, and stores it; the answer gives a `fileId`. If the Nook is getting its own look, set the look settings (step 7) before you make a document, or make it again afterwards. Never make the PDF in your own sandbox for HereNook.
3. Tell them in one line that it's made in the Nook's look, with their words; if a reference had a design they want kept exactly, they can still send that file with the card.

**Then** add it in `apply_changes` to a `documents` Nooklet: `items: [{ "name": "House rules guide", "format": "PDF", "file": "<fileId>" }]`, replacing a written (TXT) version unless they want both. Preview, and never use a browser.

## 7. Give it its own look

Do this once the content and photos are in, so you judge the look on the real page. Read [references/looks.md](references/looks.md) now: it has the method, the ready-made looks, the typefaces, and what the strongest sites in each trade do.

**A standard Nook gets its look from the settings alone:** steps 1 and 3 to 6 below, then "Look at it, fix, look again". Never offer it three directions and never write it a look sheet, so the owner can change everything in HereNook.

**Start from the business, never from the last look you used.** Two Nooks for different businesses must not come out alike.

1. **Find their colours and style**, in this order:
   1. Their own brand: the logo, the sign, the shop front, their photos, their website's stylesheet (`view_images` on the logo and photos you imported).
   2. What they shared in the interview: a site, a theme, a brand guide or a feed they like. Take its feel (light or dark, the kind of lettering, the shape of buttons), and keep their own colours where they have them.
   3. No colours or style of their own: start from the trade in looks.md, and from the competitors you looked at.
   
   Aim to look better than the best competitor, and different from all of them. If every accountant in town is navy and gold, this one shouldn't be. If what they shared depends on a layout the settings can't make (a split opening, a huge name, a printed menu), set the colours, lettering and corners here first, then write a look sheet for the layout (below). On a standard Nook, say that this layout needs a design of its own and ask if they want to switch.
2. **No look in mind? Offer three directions and wait** (a design of its own only; "Three directions", below). When they shared a site, a brand guide or a clear wish, skip this and go straight to their look.
3. **Choose, in this order**, one line each in your notes, for each direction or for their look:
   1. **Page base**: light when the photos carry the colour, a pale tint of their colour when one colour is the business, dark for calm, discretion or evening. Set `pageColor` and `textColor` together; the text must read on the page.
   2. **Heading face**: narrow capitals for trades, a light serif for advisers, a high-contrast serif for salons and florists, a round serif for bakeries, a tight sans for finance and clinics. Then the text face that goes with it.
   3. **One action colour** (`accentColor`): their loudest colour, for every button and nothing else. Then the band, card and highlight colours from the same few colours.
   4. **Corners and button shape**: square, soft, or round with pills.
   5. **Card edge**: none, line, dashed, bold or stamped. Flat beats soft shadows.

   You only pick surfaces. HereNook works out the colour of every word on a button, card, band and highlight.
4. **Start point.** If a ready-made look in looks.md is close, take its `design` and change what this business needs; its action colour always gives way to theirs. Otherwise build the look from the settings.
5. **Set it.** One `set_design` with `pageColor`, `textColor` and `look`. On a dark page with `soft` sections, use one `apply_changes` instead: the same values as its `design`, and `sections` setting each `soft` one to `inherit` (or its own `color`), or their words disappear.
6. **Look at it** (below), then tell the builder in two lines: where the colours came from, and the feel you chose.

### Look at it, fix, look again

The outline tells you what is on the page, not how it looks. After every look change:

1. `view_nook` with the default `part: "top"`: the first screen at phone and desktop width. Check, phone first:
   - The name and headline read clearly, and nothing is cut off.
   - The main button is on the first screen and is the loudest thing there.
   - Every word reads: on the page, on cards, on the band, on the Announcement.
   - The headings are in the face you chose, and the colours sit well beside the cover photo.
   - It looks like this business, not like HereNook's standard green and cream, and not like the last Nook you made.
2. Fix what is wrong with one `set_design` that changes only the look, then look again. To check one section after a fix, pass its `sectionId`.
3. When the top is right, `view_nook` with `part: "page"` to see the whole page before you show the builder: bands, cards, the Announcement, the footer. It shows six phone screens and three desktop screens at a time, and says how many there are ("screens 1 to 6 of 10"). On a longer page, call it again with `start` (the first screen to show, as its note says) until you have seen the last section and the footer. `sectionId` looks at one section.
4. **Stop after three rounds** of fixing and looking. Show the builder what you have, and say in a line what you would still change.

**Looks are counted.** Each account can take only so many pictures an hour, and a whole long page at both widths is several calls. Spend them where they tell you something:
- `width: "phone"` for a quick check; both widths when you judge a layout.
- The whole page (`part: "page"`, then `start` for the rest) once before a look sheet and once when you think you are done.
- In between, the first screen and the sections you just changed, each with its `sectionId`.
- `preview_nook` costs no looks: use it whenever it is the builder who needs to see.
- Saving a look sheet is counted too: each `set_look_sheet` has HereNook look at the page for its advice, and an account has only so many of those an hour. Don't save a sheet to try one line. Write a whole pass, then save it once.
- When `view_nook` says how many looks are left, plan the rest of the work around that number.

If `view_nook` answers that it couldn't take pictures (its reply has `unavailable`, or HereNook says the hourly limit is reached), don't try again. Carry on with `preview_nook` and with work that needs no looking, tell the builder plainly that the look hasn't been checked by eye and when looking opens again (the refusal says), and look then before you call it finished. `view_nook` takes one set of pictures at a time per account, so never call it twice at once.

### Three directions, and the builder chooses

This is for a design of its own. When the builder has no look in mind, don't choose for them. Offer three directions on their own page, and wait.

A direction is a whole page design, not a colour scheme. Each has:
- **A name** of two or three words, and **the one idea** in a sentence ("The page reads like a set of drawings").
- **The first screen:** what a visitor sees before they scroll.
- **The page:** how the main offer, the proof and the ask are laid out, one line each.
- **Colours and lettering,** and where they come from.
- **What it learns from** the best sites you looked at, as patterns ("one photograph across the opening, as the strongest builders' sites do"). You may name those sites in the chat, never on the page.

**The three must be three different pages.** Describe each without a single colour word. If two of the descriptions then read alike, they are one design in two colourways, and one has to go. Make them differ in the opening (a photograph from edge to edge, words beside a picture, type alone), in how the main offer is shown (wide rows, a price list, tickets, a wall), and in rhythm (open and quiet, dense and loud, dark bands and light). When the business has its own colours, all three keep them and differ in everything else. And none of the three may be the shape of the last Nook you built.

Show each one, don't only describe it. For each direction in turn:
1. `set_design` with its look settings, then `set_look_sheet` with its frame only: the top line, the opening, and the base for every section (pass one in [references/look-sheets.md](references/look-sheets.md)).
2. `view_nook` with `width: "phone"`, the first screen, to check nothing is broken (one look each; the desktop comes when one is chosen). Fix once if it is.
3. `preview_nook`, so the builder sees that direction's page in the chat, with its name and its lines above it.

Nothing is published by any of this. If the builder's app shows no preview, give each direction in words and say that you couldn't show it.

Then say which one you would choose and why, in a line, and ask:

> "Which of these is closest to what you want? You can also mix them: the opening of one with the services of another."

**Stop here and wait for their answer.** Build nothing more until they choose.

When they choose, set that direction's look settings and frame again (the draft holds the last one you showed), then carry it through to the full design (below). A mix is a new direction: say it back in three lines before you build it.

### Make it their own website: the look sheet

The settings choose colours, typefaces and shapes, and a Nook with settings alone is still plainly a Nook. A look sheet is a stylesheet you write for this one Nook, and it reshapes the page. **The bar: someone who knows HereNook well should not be able to tell this page runs on it.** Only the footer's "Crafted with HereNook" says so. Read [references/look-sheets.md](references/look-sheets.md) before you write one: it has what gives a Nook away, a layout for each kind of section, and how a sheet works.

Every Nook with a design of its own gets one, unless it has a custom design from HereNook. A standard Nook never does. New colours, a new typeface and a rearranged opening are not enough: every section gets its own layout, the cards lose their boxes, and HereNook's small drawings go.

1. Finish the look settings first, chosen for this design: `width: "full"` so the page can run to the edges of the window, the heading face, weight and case, and corners and buttons that match it. The sheet is laid over them, and the pop-up windows and the booking, sign-up and shop pages keep the settings look.
2. Look at the whole page as the settings leave it, `view_nook` with `part: "page"`. Then `describe_look_sheets` once: the parts of the page a sheet can style and their names, the rules, and five starting sheets to learn from, never to start from.
3. Plan one line per section, from the direction the builder chose (or from their own look): how the best site in this trade would show it, and how this page does better.
4. Write it in passes, sending the whole sheet with `set_look_sheet` each time: the frame (top line, opening, every section's base), then each section's own layout, then the phone. If it names lines it won't take, fix them and send the whole sheet again.
5. Read its advice, then `view_nook` at both widths and the whole page. Go down the list of what gives a Nook away; anything still there is the next thing to fix. If a section got worse than it was before the sheet, a rule of yours did it, so take that rule out before you add another. Fix and look again, at most six rounds.
6. Tell the builder in two or three lines what the page now does. Never change their words, prices or photos for a look, and never hide something a visitor needs.

## 8. Write like the owner

- Plain, warm, specific, in the owner's voice ("we", or "I" for a one-person business). Say what they do, where, and for whom.
- Short sentences. No hype: no "world-class", "elevate", "unlock", "seamless", "nestled", "passionate about".
- Never call the business "small", and never call the page a "link in bio". It's a Nook.
- Buttons say what happens: "Book a call", "Call us", "Order a cake".
- Never invent prices, reviews, awards, years in business, licence numbers or designations. For insurance, finance, health and legal work, also never promise outcomes or returns, and show a licence or designation only when the builder confirmed it.

## 9. Preview, then publish on a clear yes

1. `preview_nook`. Where the app shows the preview, the builder sees the page. Otherwise share the outline and the `studioPreviewUrl`. If you couldn't look at the pictures in step 7, say so here: "I couldn't look at the page myself this time, so the look hasn't been checked by eye. Please look at it on your phone."
2. Fix anything in `issues` with one `apply_changes`, then preview again.
3. Ask "Shall I publish it?" Publish only after a clear yes, with `publish_nook` and the `expectedRevision` from that preview.
4. Share the `publicUrl`. Offer a short address with `set_address` (for example `maren-holt`).

## 10. Hand over (HereNook team only)

Only the HereNook team can hand a Nook to its owner. Skip this step for anyone else; if `create_claim_link` answers `plan_required`, say HereNook hands Nooks to their owners itself, and don't retry.

Ask first. Then `create_claim_link` with the owner's email and an `idempotencyKey`. HereNook emails the owner a link that works once, for that email. Tell the builder what the owner will see. The link is shown once, so don't lose it.

Once the owner claims the Nook, it belongs to them and this account can't change it any more.

## When something fails

Every error has a `code`, a `message` and a `fix`. Follow the fix.

- `revision_conflict`: someone is editing in Studio. Read the outline again and redo only your change.
- `plan_required` or `addon_required`: say so plainly and choose something the plan allows. Don't sell.
- `invalid_input`: correct the field it names.
- `rate_limited`: wait `retryAfterSeconds`.
- `handed_over`: the owner has claimed this Nook. Changes are now theirs to make.
