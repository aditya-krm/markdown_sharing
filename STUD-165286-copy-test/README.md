# STUD-165286: copy, save, reopen, save (production test)

Tested on production on 2 Dec 2026. This covers the steps you listed for #34812, plus the code points and the pre-fix copies you asked about.

## Short answer

- **Copies made after the fix keep their logo sizes and account info.** I copied a scorecard, edited it, saved it three times (overwrite twice, "Save as new" once) with two different users, and every copy matched the source on all 12 products. I could not reproduce the bug.
- **Copies made before the fix did lose sizes. They need a backfill.** 239 of 553 saved customer copies are in that group (list below).
- **Switching a product's view does drop that product's copied size.** It is small and only hits the product you switch, so it cannot explain "all the logos reverted".
- **Account info did not change** in any save I did.

## What I tested

| | |
|---|---|
| Source scorecard | `13024`, "2027 Golf Catalog // Cold Weather Scorecard" (public, owned by someone else) |
| Why this one | 8 of its 12 products take their size from the owner's Products page, which is the case #34812 handles. (My first pick, 34970, has its sizes saved on the collection itself, so it can't show this bug.) |
| User A | Puka Admin (Pukka tenant, does not own the source) |
| User B | Kristine (does not own the copy that Puka Admin made) |
| Customer on the copy | Poppy Hills GC |

Source before the test: [`00-baseline-source-13024.txt`](00-baseline-source-13024.txt)

![Source scorecard 13024](01-source-13024.png)

## Steps and results

| # | What I did | Copy | Sizes vs source | Account info |
|---|---|---|---|---|
| 1 | Puka Admin: **Save for Current Customer** on 13024 | `44506` | Same on all 12. 8 are tagged to the master's owner, 4 are collection overrides | Saved correctly |
| 2 | Puka Admin reopens, Edit, renames, **Publish changes** | `44506` | Same on all 12 | Unchanged |
| 3 | **Kristine** reopens, Edit, renames, **Overwrite** | `44506` | Same on all 12. The copy now belongs to Kristine | Unchanged |
| 4 | Kristine edits and publishes again (she is the owner now) | `44506` | Same on all 12 | Unchanged |
| 5 | Puka Admin (now a non-owner) edits, **Save as new Collection** | `44672` | Same on all 12 | Same values |

Screenshots for the steps:

- Save for Customer dialog: [`02-save-for-customer-dialog.png`](02-save-for-customer-dialog.png)
- Copy reopened, before editing: [`04-copy1-reopened-before-edit.png`](04-copy1-reopened-before-edit.png)
- The choice a non-owner gets (Overwrite or Save as new): [`13-kristine-save-choice.png`](13-kristine-save-choice.png) and [`21-pukaadmin-save-choice.png`](21-pukaadmin-save-choice.png)
- Copy before and after Kristine's two publishes (only the title I typed changed): [`40-copy-before-vs-after-saves.png`](40-copy-before-vs-after-saves.png)

![Before and after Kristine's saves](40-copy-before-vs-after-saves.png)

Two things about the flow that are easy to miss:

- **"Save as new Collection" only shows up for a non-owner.** The owner just gets Publish. So to test both buttons you need two users, as you said.
- **Publishing as a non-owner hands the copy to the publisher.** After step 3 the copy reported `is_owner: true` for Kristine. This is `buildCollectionPublishPatch` setting `user_id` and `created_by`.

## The view switch (`updateProductPreview`)

I could not do this in the UI. Every product in this scorecard has one preview, so "Change preview" only offers one view (see [`06-change-preview-dialog.png`](06-change-preview-dialog.png)).

So I called `POST /v1/collections/:id/update-product-preview` directly on my test copy `44672`, using `preview_key: null` (the only "different view" I could send). Raw output: [`30-view-switch-api-test.json`](30-view-switch-api-test.json) and [`31-view-switch-api-test-more.txt`](31-view-switch-api-test-more.txt).

| Product | Before | After |
|---|---|---|
| GC686 | 35.4/58.2/30/14.7 (tagged) | same numbers, tag gone, falls back to catalog |
| GC725-CW2703 | 38.2/62.3/24.7/10 + 30.7/44.7/38.8/11.9 (tagged) | 38.1/62.3/24.7/10 + 30.7/44.7/38.8/11.9 (catalog) |
| GC473 | 35.5/62.8/30/15.3 + 27.5/43.9/44.9/16.2 (tagged) | 35.6/62.3/30/15.7 + 27.5/43.9/44.9/16.2 (catalog) |
| GC501 | 35/62.7/30/14.7 + 27.9/42.2/44.2/13.7 (tagged) | same numbers, catalog |

So your guess is right: switching a view clears the copied size on that product and it falls back to the catalog size. Here the difference is under 1 unit because this owner's sizes are close to the catalog defaults. It would be bigger for an owner who customised heavily. It only touches the product that was switched.

## Account info

- The saved snapshot (`customer_snapshot`) kept the same customer and the same values after every save. Before and after: [`03-account-info-copy1-after-save.json`](03-account-info-copy1-after-save.json).
- The edit draft is built with `customer_id: null` and no snapshot (`buildDraftCollectionInsert`). Publish only updates the name and editor fields, so the live copy keeps its snapshot.
- One thing I noticed that is not in the code you listed: **opening a customer copy switches the viewer's selected customer to the copy's customer.** Kristine started on Emerald City Gang Inc, opened the Poppy Hills copy, and her selection became Poppy Hills. If she then works in other places she is on a different account than she started on. This might be what she means by "account info changed". I put her back on Emerald City afterwards and checked it saved.

## Code points you listed

- **`clearOwnerPlacementCopies`**: on these copies the tag names the master's owner (user id starts `pukka:24`), not the person who owns the copy. A publish compares the tag to the live owner, so it never clears them. That path is safe in my runs.
- **`saveDraftAsCustomerCollection`**: it does not call the snapshot function. That was fine here because the draft already carries the tagged sizes. I could not test "draft owner is also live owner" because the "Save as new" choice is not offered to the owner.
- **`snapshotOwnerPlacementsIntoCopy` on `createDraft`**: it only copies sizes when the editor is not the owner and the size is not already tagged. All rows here were tagged or overrides, so nothing extra was written.

## Do we need a backfill? Yes.

#34812 reached production at **19 Nov 19:27 UTC** (merge `a339e85`, #34815). I read every saved customer copy in the Pukka tenant (553 copies) and compared each with its parent scorecard as it is now.

| Group | Copies |
|---|---|
| Made after the fix, sizes snapshotted correctly | 217 |
| Parent has no owner-page sizes, nothing to lose | 97 |
| Made after the fix but still wrong | **0** |
| **Made before the fix, parent has owner-page sizes, copy kept none** | **239** |

The 239 split like this:

- **17 are copies of 13024 (Cold Weather).** These are the bad ones: 8 of 12 products lose their size.
- **222 are copies of 748 ("2027 Golf Catalog Scorecard").** Only 1 of 24 products is affected in each.
- By who saved them: Owen Janos 170, Nick Welker 46, Alex Peterson 10, Tess Barger 9, Puka Admin 2, Kristine Flugga 2.
- Created between 15 Sep and 19 Nov 19:09 UTC.

The 17 Cold Weather copies: `36157` (a test by Puka Admin, 18 Nov) and `37148`, `37213`, `37214`, `37246`, `37247`, `37248`, `37279`, `37312`, `37313`, `37345`, `37379`, `37411`, `37444`, `37477`, `37510`, `37543` (Owen, 19 Nov, 15:36 to 19:09 UTC).

Full list with names, dates and savers: [`pre-fix-affected-copies.json`](pre-fix-affected-copies.json).

**A caveat on "affected":** I compared against each parent as it is today. If a parent's sizes changed after the copy was made, a backfill from today's parent would overwrite the copy with the newer sizes. You may want to snapshot only from parents that have not changed, or just ask the owners to re-save.

### Kristine's archived `34475` (and `34474`)

Both were created 16 Nov (before the fix) as copies of 13024. Checked against the master: 9 of 12 products match, 2 differ by less than 1 unit, and **card 2706 (GC132) has no placement at all**. That is the blank 2706 card you see when you open 34475. Details: [`50-kristine-archived-34475-34474.txt`](50-kristine-archived-34475-34474.txt).

## What I did not test

- A real copy that belongs to Kristine. I used my own copies of 13024, so her data was not touched.
- A product with two or more views in the UI (none in this scorecard). I only tested the API call.
- Copies that someone made by another route, for example older ones imported from another tenant.

## Clean-up

- My two test copies (`44506`, `44672`) are archived and don't show in the normal lists. The hard-delete route returned 404 for them, so they are archived, not erased. Both are named "TEST DELETE ME 165286 ...".
- Kristine is back on Emerald City Gang Inc, Puka Admin is back on Poppy Hills GC, and my own account is back on Broadmoor Hotel. All support sessions were exited without a note.

## Open questions

1. **Which scorecard did Kristine actually reopen?** I still don't have the collection id. If it is a copy made before 19 Nov, it is one of the 239 above.
2. **Backfill or re-save?** See the caveat above.
3. **Should a view switch really drop the copied size?** It follows the code comment ("a placement copied from the owner belongs to the previous view"), but the user sees a size change they did not ask for.
4. Frontend PR #3883 is titled STUD-165286 but fixes hat fonts on the Cold Weather Scorecard. It should be moved to the right card (I can't do that from here).
