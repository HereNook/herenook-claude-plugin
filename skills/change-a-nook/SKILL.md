---
name: change-a-nook
description: Make a change to an existing HereNook Nook with the HereNook tools, such as new hours, a holiday closure, a price, a new service, a photo or a sale notice. Use when someone asks to update, fix, add to or remove something on a Nook that already exists.
---

# Change a Nook

When HereNook refuses something, follow its reason and fix as in set-up-a-nook, "When HereNook says no".

Everyday changes should take a handful of short calls. No full-page reads, and never a browser, Chrome or computer control: everything goes through the HereNook tools.

1. **Find the Nook.** `list_nooks` and match the name. If two could match, ask which.
2. **Read only what you'll change.** `get_nook` for the outline (sections and Nooklets with their IDs). Then, if you need the current details, `get_nook` again with `nookletIds` for just those Nooklets. Never `include: "full"`.
3. **Change it in one call.** `apply_changes` with only the fields that change, for example `{ op: "update", nookletId, content: { exceptions: [...] } }`. A list such as `services`, `items` or `days` is replaced whole, so send the full list: what was there plus the change. Fields are in [../set-up-a-nook/references/nooklets.md](../set-up-a-nook/references/nooklets.md).
4. **Preview and publish on a clear yes.** `preview_nook`, show it, ask "Shall I publish it?", then `publish_nook` with that preview's `expectedRevision`. A change isn't public until it's published. If HereNook answers `release_by_admin`, an admin releases this builder's Nooks: say the change is saved and ready for them to check.

**When the Nook looks plain** (text-only cards, no cover, no photos): don't ask whether to "refresh the design". Read [../set-up-a-nook/references/design-playbook.md](../set-up-a-nook/references/design-playbook.md), find the business's own photos with `find_page_photos` on its website or listing, and come back with a concrete plan in a few lines: the cover, the main button, the sections with their photos and backgrounds. On an OK, do it in one `apply_changes`, then preview.

Common changes:
- **Holiday closure:** add an `exceptions` entry to the Hours Nooklet (`{ date: "2026-12-25", closed: true, note: "Christmas" }`), and if it helps, an `announcement` with `startDate` and `endDate` so it stops showing by itself.
- **An event or a dated offer with a link** (a registration form, tickets, a map): one `announcement` with `startDate`/`endDate`, `time`, `place`, the form's address in `actionUrl` and short `actionLabel` words ("Register now", "Get tickets"). Don't add a separate Link Nooklet for the same address: the Announcement's button leaves the page with it after `endDate`. If an Announcement already points at a Link Nooklet (`actionId`) for this, move the address onto its `actionUrl` (setting `actionUrl` clears `actionId`), put any useful note from the Link into the Announcement's `body`, then remove the Link Nooklet.
- **Sponsors in grades** (a club, event or non-profit): set the List's `format` to `sponsors`. A List with no grades yet starts with Platinum, Gold, Silver and Bronze and puts each sponsor whose `label` starts with one ("Gold partner") into it, so one `update_nooklet` often does it; read the result back with `get_nook` (`nookletIds`) to check each sponsor's `grade`. To change grades, send the whole `grades` list by name (`look`: poster, logo or name; `size`; optional `icon`); a sponsor moves with its `grade`.
- **Booking hours** (HereNook's own booking calendar): `set_booking_hours` with the days and hours they take bookings. A range is when visits happen, start to finish, so "8 to 5, last booking 3:30" with 90-minute visits is `08:00` to `17:00`; read back the latest start for each service and say if a shorter one can start later. New hours apply at once, without publishing. Opening hours on the page are the Hours Nooklet, a separate change.
- **New price or service:** update the Services, Products or Menu Nooklet's list.
- **New photos:** `find_page_photos` on the business's own pages, then `import_images`; or `add_chat_file` for a photo attached in ChatGPT; or `request_file_upload` (kind `photo`) for a photo on the builder's computer (an upload card in the chat); or `request_photo_upload` so the owner adds them from their phone. Look with `view_images`, then update `coverImageId`, the Gallery's `photos` or a section's photo.
- **A PDF or Word file:** ask first: "Do you have it as a PDF? If not, tell me what it should say or send me something to work from, and I'll make it." Have it: `add_chat_file` if it's attached in ChatGPT, otherwise `request_file_upload` (upload card), then `check_upload`. Don't have it: `make_document` with their exact facts. Add the `fileId` to a `documents` Nooklet (see set-up-a-nook, Files).
- **Remove a Nooklet:** `remove_nooklet` needs the `expectedRevision` you just read. Say what will go, and that the owner can bring it back from History in HereNook Studio.

Write like the owner, never invent facts, and never call the business "small". If the tools say `handed_over`, the owner has claimed this Nook and changes are now theirs to make.
