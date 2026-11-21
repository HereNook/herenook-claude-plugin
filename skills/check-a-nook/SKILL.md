---
name: check-a-nook
description: Check whether a live HereNook Nook is still right, by comparing it with the business's current web presence, and list what looks out of date (hours, services, prices, "taking new clients", address, phone). Use when someone asks to check, review, audit or refresh a Nook, or for regular care of a client's Nook.
---

# Check a Nook

A Nook goes out of date quietly: new hours, a moved office, a service dropped, a list that's now full. This check finds that, cheaply, and fixes it only on the builder's yes.

1. **Read the facts on the Nook.** `list_nooks` to find it. `get_nook` for the outline, then `get_nook` with `nookletIds` for only the Nooklets that carry facts: Hours, Contact, Location (`area`), Services, Products, Menu, Booking, and any `announcement`. The outline already has the About text.
2. **Read the business's current web presence.** Its own website and profiles first, then a few targeted searches (its name and town; "new clients" or "new patients" where that matters). Keep short notes with a link for each fact. Stop when every fact on the Nook has been looked for.
3. **Report in one short list**, with a link for each finding:
   - **Out of date**: what the Nook says, what the web says now, and where
   - **New**: things the business now offers or says that the Nook doesn't show
   - **Can't tell**: facts no source confirms either way
   - **Looks right**: one line is enough
   Also flag anything time-bound that has passed, such as an announcement whose `endDate` is gone or a holiday closure from last year.
4. **Fix on a yes.** For what the builder confirms, one `apply_changes` call, then `preview_nook`, then `publish_nook` only after a clear yes. Fields are in [../set-up-a-nook/references/nooklets.md](../set-up-a-nook/references/nooklets.md).

Sources can be old too. When the business's own page and a directory disagree, the business's own, more recent page usually wins, but say both and let the builder decide. Never change a fact on a guess.
