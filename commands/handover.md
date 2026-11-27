---
description: For the HereNook team only. Send a Nook's owner the link that hands the Nook over to them
argument-hint: "[which Nook] [owner's email]"
---
Hand over this HereNook Nook to its owner: $ARGUMENTS

Only the HereNook team can hand Nooks over. If HereNook answers `plan_required`, tell me that HereNook hands Nooks to their owners itself, and stop.

Find the Nook with list_nooks. It must be live; if it isn't, offer to preview and publish it first. Confirm the owner's email with me, then call create_claim_link with an idempotencyKey. Tell me what the owner will receive, that the link works once for that email, and that once they claim it this account can no longer change the Nook. If HereNook answers `release_by_admin`, a HereNook admin hands over this account's Nooks: tell me the Nook is ready for them, and don't try again.
