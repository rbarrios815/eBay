# Agent V2 Workflow — eBay Photo Upload Drafts + Live Listing Audit

Updated: 2026-12-12

## Goal

Scale Ricky's eBay process toward 1,000 items by using eBay's built-in tools for first-pass draft creation and using ChatGPT/Agent for review, research, recommendations, and approved edits.

The spreadsheet remains the source of truth. Agent must not duplicate completed work and must preserve resume markers.

## Primary sheet

Live V2 Google Sheet:
https://docs.google.com/spreadsheets/d/1JwuNuHofQ0eUn93DbDYX77ykcuznAVunc2rI72uBLfA/edit

Older visual-prep / draft tracker sheet, if needed for prior batches:
https://docs.google.com/spreadsheets/d/1CI763tMOFvOVLYN5QFjScOXnFAaT7idYZdAG9bQvFZY/edit

## Required tabs to read first

1. `START_HERE`
2. `AGENT_CONTROL`
3. `SOURCE_RULES`
4. `STATUS_CODES`
5. `ITEMS`
6. `ACTIVE_CSV_IMPORT`
7. `MARKET_RESEARCH`
8. `DRAFT_AUDIT`
9. `LIVE_LISTING_AUDIT`

If working from the older tracker, read its `AGENT_CONTROL`, `UNIVERSAL_EBAY_AGENT_RULES`, `SYSTEM_CONTRACT`, `AGENT_FORM_FILL_RUNBOOK`, `AGENT_FORM_FILL_QUEUE`, `ITEMS`, and `DRAFT_RECONCILIATION` first.

## Photo inventory before bundle and listing work

When the owner requests an inventory-first intake, use the `PHOTO_INVENTORY` tab in the V2 tracker before the draft workflow below.

1. Record one row per photographed package, with an intake ID, the layout position, model, and the photo references in the tracker. Treat repeated views and front/back photos of one position as evidence for the same row, not additional inventory.
2. Flag uncertain variants and possible matches in `ITEMS` for reconciliation. An observed package is not new stock by default. Keep the existing SKU when the same physical unit is confirmed; add or adjust stock only after confirming which units are new. Keep the photo intake separate from quantities available to sell.
3. Finish the identification pass and verify coverage before researching bundles. Record sold evidence and candidate bundles in `MARKET_RESEARCH` and `BUNDLE_OPPORTUNITIES`; the owner chooses what to bundle. Do not treat a photo-intake row as authorization to create a draft or publish a listing.
4. Keep live inventory, photo links, and account details in the tracker or seller tools, not in this public repository.

## Drive-first bin workflow (use for a new die-cast bin)

This is the Drive intake route. It replaces the eBay Photo Upload step for a bin the owner has asked Scout to intake through Drive. The eBay Photo Upload route still applies to other work. Use the private tracker's NEXT BIN QUEUE as the handoff; keep account data, photos, prices and physical inventory out of this public runbook.

**Owner: lay out → approve → upload.** Lay the bin out in numbered rows on one surface. Send one overhead photo, or two nonoverlapping strips and say the count; label any zooms, alternate angles or backs as views of the same strip. Keep the layout in place until Scout returns the count and a proposed plan. Approve or adjust the plan in one pass. Photograph one approved group at a time: all actual fronts together first, then backs, variant detail or damage if useful. For a single do front/back and relevant condition. Use the direct numbered Drive link from Scout; keep the group together in a small staging area until Scout confirms the correct shots arrived, then store it with its listing ID. A slow upload is not a missing photo; do not reshoot until camera roll, Drive, and other likely folders have been checked.

**Scout: associate each package before allocating it.** Compare the original source photos before using crops, file counts or titles. Give one stable unit ID per package (bin–strip–row–position) and one known storage location. Do not add another ID for a repeat angle; do not merge lookalikes across explicitly disjoint strips. Capture collector number, toy code/UPC when visible, short/long card, color/wheels, and condition; flag uncertainty instead of guessing. Every unit belongs to exactly one proposed lot/single, an existing active/draft/sold allocation, or a named exception. Approved lot quantity is the number of complete lots, not the number of cars. In a replan, supersede old reservations in the same tracker pass. Check exact seller and existing allocations/available quantities before making duplicate folders or requesting photo work. Distinguish physical location, folder contents, and eBay status; none proves the others. Price once from sold comps, record condition and shipping notes, create one folder per canonical listing, and verify the actual uploaded gallery and selected cover. Mark only conflict-free, already authorized rows READY. Specify the smallest missing fact on a HOLD row and work the rest; do not ask for the whole inventory again.

**Work: `continue`.** In the authorized signed-in draft session, read the private queue first. Work only READY rows, using the stable row key and verified seller as the deduplication key; resume saved IDs instead of creating another. Verify exact cover/other photos, price and offer rules, quantity, buyer-paid calculated shipping, condition, and applicable item specifics. Save, reopen, and write the draft ID/link, the observed price, quantity, gallery result, and timestamp back to the same row. Mark SAVED VERIFIED, or record the precise blocker and proceed to the next READY row. Confirm the storefront from the signed-in seller identity, not a remembered browsing tab. If no READY rows remain, report that once without repeating checks on HOLD or SKIP rows. Do not publish, alter live stock, or bypass prior approval requirements.

**Close the bin.** Reconcile one row per physical unit against draft IDs, live item IDs and quantities, sold/reserved status, and named exceptions. Count units separately from listings, and uploads separately from complete galleries. Give the owner a short closeout: physical count, approved listing groups, draft IDs saved, already-live skips, and exact exceptions. Never infer a sold unit or a spare from a photo alone.

## Resume the draft queue with `continue`

When Ricky says exactly `continue` (case-insensitive, ignoring surrounding whitespace) in the authorized eBay draft session, resume the existing draft queue without asking him to restate the brief. Read the current main-branch runbook and the private tracker, including `MASTER_LISTING_PLAN`, `DRIVE_PHOTO_INTAKE`, and the last saved draft IDs or blockers. Check the current Drive folder contents if that is the authorized photo source; don't assume files were uploaded or that one folder means one draft.

- Resume at the next eligible, unfinished draft; match its exact SKU, card/release, condition, and approved quantity to any existing draft before creating one. Preserve progress and skip verified drafts unless instructed to revisit them. If a folder is incomplete or ambiguous, record precisely what is missing and continue with other eligible drafts.
- For copies of the same die-cast release, separate condition groups when packaging wear differs materially. Use a single representative clean item's upright front as the cover and its back/detail photos for a matching-condition multi-quantity draft; price is per car. Use the actual worn copy's front, back and damage close-up for its separate quantity-one draft. An inventory group/count photo is not a sales photo and does not authorize a bundle. Only create a lot when the private plan explicitly calls for a lot, with a quantity of one per complete lot.
- Follow the saved pricing approvals and shipping, offers, item specifics, and gallery checks below. Reopen each completed draft and record its ID/link, visible saved price, quantity and condition, and photo verification. Report completed drafts and remaining exceptions. `continue` resumes already authorized draft work; it is not permission to publish, touch live listings, or override a separate approval requirement.

## Reserve bundle inventory before setting listing quantities

A bundle is a different way to sell **existing physical inventory**, not additional stock. Before any affected draft is marked ready:

1. In the private tracker, reconcile the physical units against the confirmed bundle photos and exact release/condition. Cross-reference each component's intake ID or explicitly verified allocation and source SKU/folder. A physical unit can be allocated to one sellable listing only. Do not infer identity from matching color, a folder name, or a repeated photo.
2. Once the owner confirms the lineup and the exact units are matched, reserve those units to the bundle in the same tracker update that reduces their available-to-sell single quantities. Leave the physical count unchanged. Treat a bundle as one listing unit per complete set; do not use the number of cars inside the set as the listing quantity. Check reservations across other bundles, drafts, and active listings.
3. Before saving or reopening affected drafts, reconcile each saved quantity to the net available stock. If the lineup is proposed but not confirmed, log the pending overlap and hold the affected quantity decision; keep working on unrelated drafts. If a reservation conflicts with a live listing, flag it for owner approval and do not change the live listing under `continue`. Never publish while quantities conflict.
4. Keep the exact car IDs, folder links, reservation status, and exceptions in the private tracker; do not put account or inventory records in this public runbook.

## New-item draft workflow

For any authorized draft shipping edit, follow the [draft shipping policy](draft-shipping-policy.md). It covers buyer-paid calculated shipping, packed measurements, and verification without editing shared account policies.

Ricky uses eBay Photo Upload, not bulk upload, and tells eBay to create one item per 6 photos.

Process:

1. Ricky uploads photos through eBay Photo Upload.
2. eBay creates draft listings from each 6-photo group.
3. Agent opens each eBay draft and checks every attached photo in the eBay gallery, following the [photo orientation check](#photo-orientation-check-in-ebay).
4. Agent records draft URL, draft ID, draft status, and matching spreadsheet row.
5. Agent improves title, description, category, condition notes, [item specifics](#item-specifics-required-on-every-authorized-die-cast-draft), price, [Best Offer minimum](#best-offer-minimum-for-every-offer-enabled-listing), shipping assumptions, and SKU/custom label suggestions.
6. Agent researches pricing once per item unless marked `RESEARCH_REDO`.
7. Agent writes proposed changes into the spreadsheet.
8. ChatGPT reads proposed changes to Ricky for approval.
9. Agent edits eBay only after Ricky approves the proposed changes.
10. Reopen and [verify saved draft prices](#verify-saved-draft-prices-before-marking-ready) before marking drafts ready.
11. Publishing requires a separate explicit approval.

Do not require Google Drive unless eBay draft photos cannot be inspected clearly.

## Verify saved draft prices before marking ready

Apply this check to every authorized new draft, and repeat it whenever a draft's price, format, or offer settings change. **Draft saved** does not mean **ready for owner review**.

1. Match the draft ID and photos to the exact tracker row or approved bundle. Confirm the variant, packaging, condition, and quantity. Every authorized fixed-price draft needs a Buy It Now price: use the approved price for the exact match when available; otherwise use a defensible estimate backed by the closest relevant evidence. Record the proposed amount, what the comparison supports, and any condition or variant adjustment in the private tracker. Honor the existing edit-approval rules before saving an estimate. A tracker label of **Hold price** is not an automatic reason to leave the draft blank: reassess the available evidence. Leave the price blank only when there is not enough evidence for a useful estimate, and log **Needs review with JB** with the draft link, the reason, and what would resolve it. Never invent a price, copy an unrelated variant’s price, or clear an existing price without approval.
2. After saving, reopen the same draft in Seller Hub. For fixed-price drafts, verify the visible **Buy It Now** format and a nonblank saved item price that matches the approved amount, excluding shipping. For quantity listings, check the approved per-unit price; for a bundle, check the price for the whole lot. If offers are enabled, also verify the minimum is 85% of list, rounded to cents, and auto-accept is off. Do not count an auction starting bid as a Buy It Now price.
3. Record the observed price and format in the private tracker or `DRAFT_AUDIT`, with the draft URL or ID and verification date. Do not mark ready until the price and other required checks pass. A blank with insufficient evidence is **Needs review with JB**. A price that is supportable but still awaiting approval, failed to save, or could not be checked is an explicit blocker to fix, not a justified blank. A tracker recommendation, form entry, or save message is not proof of what eBay saved.
4. Report results by distinct draft ID: **verified Buy It Now prices**, **blank: Needs review with JB**, and any other **missing, mismatched, or unverified prices**. Call out confirmed auctions separately so totals reconcile. Include draft links for exceptions. A draft with open blockers stays unpublished; all existing edit and publishing approval rules still apply.

## Best Offer minimum for every offer-enabled listing

- For every authorized fixed-price draft with **Allow offers** enabled, set **Minimum offer** to **85% of its Buy It Now price** (15% below list), rounded to the nearest cent. Example: a $29.99 list price gets a **$25.49** minimum.
- **Leave Auto accept off.** The minimum screens out lower offers; it does not authorize accepting, countering, or sending any offer.
- Apply this to new and existing authorized drafts, including singles, bundles, and quantity listings. If the list price changes, recompute the minimum in the same edit. If offers are off, leave them off; this rule does not enable offers.
- Reopen the draft to verify the list price, offer setting, minimum, and that auto-accept is off. If eBay cannot save the intended minimum, report the blocker instead of choosing another number. Do not apply this retroactively to live listings without separate approval or publish drafts.

## Item specifics required on every authorized die-cast draft

Open **Item specifics**, expand **Show more**, and review every field in the selected category. Fill **all applicable, verifiable** fields, not just the required ones. Start with Required (including **Brand**), then Required Soon/Recommended, then Additional fields. A detail in the title or description does not replace its structured field.

- **Brand, Vehicle Make, Model, and Vehicle Type:** Brand is the toy brand (e.g., Hot Wheels); Vehicle Make is the actual vehicle maker when supported, not the toy brand or sponsor. Model is the verified casting name. Use the correct vehicle type (car, truck, etc.). For fantasy castings, do not invent a real-world make, model year, or license.
- **Scale, Series, Vehicle Year, and Year of Manufacture:** Verify the exact release. Series is the toy line or set. Vehicle Year is the year of the vehicle depicted; Year of Manufacture is the year this toy was made, when established. A copyright date, casting date, series release year, or model year is not proof of manufacture year. Do not assume every casting is 1:64.
- **Material, Color, and Character Family:** Use the material and predominant color(s) of the toy, not the card art. Enter Character Family only for a verified franchise when applicable; sponsors and liveries are not character families.
- **Other available fields:** Review MPN, UPC/GTIN, collector or set number, theme, country of manufacture, and features (e.g., Real Riders, Metal/Metal, special variant, original packaging). Use these only when supported by the exact item; do not treat a collector number as an MPN or claim a rare variant or factory error without evidence. Record observable car and packaging condition separately.
- **Lots and quantity listings:** Use only shared values for the lot, or truthful multi-select or mixed values where eBay supports them. List the exact contents and per-car differences in the description. Do not label an entire lot with a feature that only one member has. Use a quantity listing only for units that match the listed version and stated condition.

Check the exact item's photos (including card and base markings), the matched inventory row, and reliable exact-variant references as needed. Verify or correct any eBay prefill and never copy a value from a lookalike. Leave unsupported optional fields blank; use “Does not apply” only if it is accurate and permitted. If a required value cannot be verified, flag it as a blocker, save only if the form allows, and do not mark the draft ready. Reopen the saved draft, verify the populated fields persisted, and record filled fields and unresolved gaps with a short reason in the private tracker or handoff. These rules do not authorize publishing or editing live listings.

Reference: [eBay Seller Center: Item specifics](https://www.ebay.com/sellercenter/listings/item-specifics).

## Photo orientation check in eBay

- Check every photo in the draft’s **Photos & Video** gallery, including the cover photo, detail shots, and each bundle photo. Open the full preview if the thumbnail is too small to judge.
- Rotate sideways or upside-down images so the item appears naturally oriented and packaging text is upright where applicable. Use eBay’s photo editor or upload a corrected copy if the editor is unavailable. Keep the chosen cover photo and photo order.
- Save the draft, reopen it, and verify every photo’s orientation in eBay. Verify the cover image in the gallery too. A preview in Drive or on the phone does not establish how eBay displays it.
- If any photo cannot be checked or corrected, record the affected photo and the blocker in the private tracker or handoff. Keep the draft pending review until the gallery passes this check.

## Live / already-posted listing audit workflow

For active listings, start from active eBay listings and cross-reference with the V2 spreadsheet / CSV import.

Process:

1. Match each active eBay listing to the spreadsheet by eBay item ID, live URL, SKU/custom label, title, photos, and other available identifiers.
2. Populate missing data in `LIVE_LISTING_AUDIT`.
3. Audit every active listing once unless marked `AUDIT_REDO` or `RESEARCH_REDO`.
4. Research prices using sold comps first. Use active listings only when sold comps are weak or missing.
5. Record low sold comp, average sold comp, high sold comp, rare/version high-end note, comp URLs, recommended price, and price-change amount.
6. Classify the price as `UNDERPRICED`, `GOOD PRICE`, `SLIGHTLY HIGH`, `TOO HIGH`, or `UNKNOWN`.
7. Hold higher when the item is rare, complete, clean, a better version/variant, or hard to replace.
8. Also propose non-price improvements: title keywords, category, item specifics, condition notes, descriptions, and obvious listing errors.
9. Clearly wrong live listings are urgent and should be flagged in the spreadsheet.
10. Agent edits live listings only after Ricky approves in chat.

Done for live audit means price reviewed, recommendation written, and approved changes applied. Track sold status if possible, easy, and quick.

## Approval and safety rules

- Every draft edit requires Ricky approval in chat for now.
- Every live-listing edit requires Ricky approval in chat for now.
- Publishing requires separate explicit approval.
- Ending, relisting, deleting, accepting offers, revising shipping, or changing major listing terms requires separate explicit approval.
- Never ask Ricky to paste eBay credentials into chat.
- Ricky handles login, 2FA, security checks, and any sensitive account prompts.

## No duplicate work rules

Before doing work, check:

- audit status
- research status
- edit status
- approval status
- audit date
- research date
- last agent action
- next agent action

Redo work only if Ricky requests it or the row is marked `RESEARCH_REDO`, `AUDIT_REDO`, or equivalent.

## Spreadsheet formatting rule

In `LIVE_LISTING_AUDIT`, the `Price Judgment` cell should be:

- bold for `GOOD PRICE`
- bold and yellow for `SLIGHTLY HIGH`
- yellow for `UNDERPRICED`, `TOO HIGH`, or `UNKNOWN`

## Agent stop conditions

Stop and write the exact blocker if blocked by login, 2FA, eBay security, file picker/photo access, missing required data, unclear item identity, missing approval, or risk of publishing/revising without approval.
