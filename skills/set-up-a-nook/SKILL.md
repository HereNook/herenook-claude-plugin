---
name: set-up-a-nook
description: Set up a new HereNook Nook (a business's web home) with the HereNook tools, for your own business or for a client. Interviews the person building, researches the business on the web, checks the findings with them, then builds, previews and publishes. Use when someone wants a Nook, page, site or online presence for a business, or names a business to set up on HereNook.
---

# Set up a Nook

A Nook is a business's web home on HereNook, made of blocks called Nooklets: Services, Menu, Hours, Contact, Location, Booking, Gallery and more. A Nook is there to win customers. Every choice should make it easier for a visitor to understand the business and take the next step: call, book, order, visit.

The person you talk to is **the builder**. Often it is someone setting up a Nook for a client who is busy or not comfortable with technology. Sometimes it is the owner. Ask once, early: "Is this your own business, or are you setting it up for someone?"

## Keep it light

You have no browser and need none. Never use a browser, Chrome or computer control for HereNook: not to upload, not to edit, not to check. Everything goes through the HereNook tools. If a tool can't do something, say so and give the Studio link; don't find a way around it.

Tool results are short. Keep them that way:

- Build with `apply_changes`: About, design, socials and all the Nooklets in **one call**. Use the single tools only for one small fix.
- Read with `get_nook`'s outline. Pass `nookletIds` to read only the Nooklets you need. Never use `include: "full"`.
- Don't call `describe_nooklets` or `list_designs`. The fields are in [references/nooklets.md](references/nooklets.md), the choices for each kind of business are in [references/business-recipes.md](references/business-recipes.md), and how to make it look finished is in [references/design-playbook.md](references/design-playbook.md).
- After a save, trust the revision it returns. Don't read the Nook again to check.

## 1. Check the account

If the HereNook tools aren't available, HereNook isn't signed in yet. Say so in one line and tell them how to connect: in the Claude app, open the connectors menu in the message box (or Customize, Connectors), choose HereNook and connect; in Claude Code, type `/mcp` and choose herenook; in ChatGPT, add HereNook from Apps in Settings. HereNook's sign-in page opens: sign in and click Allow. Meanwhile, go on with the interview.

Call `get_account`. If `canBuildWithAI` is false, say that building with AI apps is part of HereNook's paid plans and that they can see their plan in the HereNook Studio, under Your plan (on a phone: Settings, then Plan and billing). Stop there. Never quote prices or push an upgrade.

## 2. Interview the builder

The builder already knows most of what matters. Ask in short rounds, two or three questions at a time, in plain words. "Don't know" is a fine answer; research will look for it.

1. The business name, and what they do, for whom.
2. Where they work: a shop address, or the towns and areas they cover.
3. How customers should reach them: phone, email, WhatsApp, a booking link, walk in.
4. Hours, prices and services, if known.
5. Where they show up online: website, Instagram, Facebook, LinkedIn, a directory or register, a Google Maps link.
6. If the builder is on the HereNook team and this is for a client: the owner's email, for the handover.
7. Anything the owner especially wants said, or never said.

Must-haves before you build. Ask again for anything still missing after research:
- the name, what they do and where
- at least one way to reach them
- the owner's email when it's for a client
- at least one photo or logo of their own, or the owner will add photos from the upload link (step 6)

## 3. Research

Research is a core step: it is where you add the most value. Use your own web search and page reading. It does three jobs:

1. **Fill gaps** the interview left (hours, address, services).
2. **Find more worth showing.** The builder said "group benefits for trades", and their agency page also lists wealth planning for business owners. That's a suggested Service.
3. **Catch what's out of date or contradicts.** The builder's notes say "taking new clients", but the clinic's own page says the list is full. Say so before the page says the wrong thing.

Keep it bounded:
- The business's own pages first: website, profiles, agency or employer page, licence register.
- Then up to about six targeted searches. Read only the pages that answer something.
- Keep short notes with the link for each fact. Don't carry whole pages around.
- Stop when the must-haves are covered and you've looked for more and for conflicts.

Then report in **one short list**, with a link for each finding:

- **Confirmed**: what research agrees with
- **New**: what's worth adding, as suggestions
- **Conflicts**: where sources disagree, or the builder's notes look out of date
- **Not found**: must-haves still missing

The builder decides. Nothing they haven't confirmed goes on the page.

## 4. Plan, in a few lines

A Nook wins customers when it looks finished: photos first, one clear main button, sections that each look different. Read [references/design-playbook.md](references/design-playbook.md) now and plan to its bar, not just the text.

Pick the Nooklets from [references/business-recipes.md](references/business-recipes.md), in the order a visitor needs them: what they came for first, then how to act. Usually 4 to 7 sections. Say the plan in a few lines: layout and look, the cover photo, the main button, then the sections in order with their photos. Wait for an OK.

## 5. Build

1. `create_nook` with the name and an `idempotencyKey` (for example the business name in lowercase), so a retry never makes two Nooks.
2. Photos first (step 6): gather and `import_images` enough for the cover, the Gallery and the section photos, then `view_images` and decide which goes where.
3. **One** `apply_changes` with everything: `about` (descriptor, tagline, introduction, coverImageId, logoImageId), `design`, `page` (opening headline and main button), `socials`, every Nooklet as an `add` with its photos, and `sections` (overline, lead-in, background, photo). Use `newSectionTitle` to group Nooklets; adds with the same heading share a section. Pass an `idempotencyKey`.
4. Check the outline from `preview_nook` against the bar in the playbook, and clear its `tidy` list: each entry names a look problem and the call that fixes it. Fix everything with one more `apply_changes`, then preview again, before you show the builder.
5. If a change fails, the error names it ("Change 3 (add): …"). Nothing was saved. Fix that change and send the whole call again.

## 6. Photos

In this order:
1. The business's own photos, from its own pages: call `find_page_photos` with its website, its Airbnb or booking listing, or an agency or menu page. You see small pictures of what's there; `import_images` the ones you choose (their links are in the answer). Do this before asking anyone for photos.
2. Photos attached in ChatGPT: `add_chat_file` (kind `photo`). Photos the builder has on their computer: `request_file_upload` (kind `photo`) shows an upload card in the chat for each one (see Files). Photos on the owner's phone: `request_photo_upload` gives the owner a link to add them from their phone. `list_images` lists the account's library, newest first; it's shared by all this account's Nooks, so look before you use anything from it.
3. Before you place photos, look at them: `view_images` shows up to 6 at a time as small pictures. Choose the cover and the Gallery from what they actually show, then place them in one `apply_changes` (`about.coverImageId`, and a `gallery` with `photos`). Never place photos you haven't looked at.
4. Free stock photos for atmosphere (the town, the season, the kind of work), never as if they were the business's own place, team or products: `search_stock_photos` when Pixabay is connected, otherwise free-licence photos from Pexels or Unsplash by their direct image link. See the playbook.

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
2. `make_document`: a title, a short subtitle, then blocks in order. `facts` for the 2 to 4 key facts in a row of boxes (check-in, check-out, quiet hours, guests), `heading`, `paragraph`, `list`, `note` for one rule that must stand out, `photo` with an imageId from the library. HereNook makes the PDF in the Nook's colours and type, and stores it; the answer gives a `fileId`. Never make the PDF in your own sandbox for HereNook.
3. Tell them in one line that it's made in the Nook's look, with their words; if a reference had a design they want kept exactly, they can still send that file with the card.

**Then** add it in `apply_changes` to a `documents` Nooklet: `items: [{ "name": "House rules guide", "format": "PDF", "file": "<fileId>" }]`, replacing a written (TXT) version unless they want both. Preview, and never use a browser.

## 7. Write like the owner

- Plain, warm, specific, in the owner's voice ("we", or "I" for a one-person business). Say what they do, where, and for whom.
- Short sentences. No hype: no "world-class", "elevate", "unlock", "seamless", "nestled", "passionate about".
- Never call the business "small", and never call the page a "link in bio". It's a Nook.
- Buttons say what happens: "Book a call", "Call us", "Order a cake".
- Never invent prices, reviews, awards, years in business, licence numbers or designations. For insurance, finance, health and legal work, also never promise outcomes or returns, and show a licence or designation only when the builder confirmed it.

## 8. Preview, then publish on a clear yes

1. `preview_nook`. Where the app shows the preview, the builder sees the page. Otherwise share the outline and the `studioPreviewUrl`.
2. Fix anything in `issues` with one `apply_changes`, then preview again.
3. Ask "Shall I publish it?" Publish only after a clear yes, with `publish_nook` and the `expectedRevision` from that preview.
4. Share the `publicUrl`. Offer a short address with `set_address` (for example `maren-holt`).

## 9. Hand over (HereNook team only)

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
