# Data Model & Custom Tables

All custom tables reside in the **`ServiceVibe`** application scope.

## 1. Claim (`x_snc_servicevibe_claim`, Prefix: `CLM`)
Tracks ownership claims linked to an accepted match suggestion.

| Field Label | Type | Reference / Notes |
| :--- | :--- | :--- |
| Number | String | Auto-generated (`CLM0000XX`) |
| Approval Status | Choice | Default `pending` (e.g., Pending, Approved, Rejected) |
| Claim Date | Date/Time | Auto-populated on submission |
| Claimant | Reference | User (`sys_user`) |
| Match Suggestion | Reference | `Match Suggestion` |
| Rejection Reason | String | Reason if claim is rejected |
| Verification Details | String | Ownership proof notes submitted by claimant/admin |
| Verification Status | Choice | Default `pending` (e.g., Pending, Under Review, Verified) |
| Verification Date | Date/Time | Timestamp of verification |
| Verified By | Reference | User (`sys_user`) |

---

## 2. Custody Log (`x_snc_servicevibe_custody_log`, Prefix: `CUS`)
Maintains a complete chain-of-custody audit trail for physical items.

| Field Label | Type | Reference / Notes |
| :--- | :--- | :--- |
| Number | String | Auto-generated (`CUS0000XX`) |
| Action | Choice | `Item Received`, `Stored`, `Transferred`, `Released`, `Returned` |
| Claim | Reference | `Claim` |
| Found Item | Reference | `Found Item` |
| Handled By | Reference | User (`sys_user`) |
| Previous Location | String | Prior physical storage location |
| New Location | String | Updated physical location |
| Remarks | String | Handover/movement notes |
| Timestamp | Date/Time | Auto-set via `SV - Set Custody Timestamp` |

---

## 3. Embedding (`x_snc_servicevibe_embedding`)
Stores multimodal AI vectors generated for lost and found records.

| Field Label | Type | Notes |
| :--- | :--- | :--- |
| Source Type | Choice | `Lost` or `Found` |
| Source Record Sys Id | String | `sys_id` of the linked Lost Report or Found Item |
| Processing Status | Choice | Default `pending` (e.g., `Completed`, `Failed`) |
| Text Model Version | String | e.g., `all-MiniLM-L6-v2` |
| Text Vector | String | Numeric embedding array |
| Image Model Version | String | e.g., `clip-vit-base-patch32` |
| Image Vector | String | Numeric embedding array |

---

## 4. Found Item (`x_snc_servicevibe_found_item`, Prefix: `FND`)
Stores discovered campus items and where they are physically held.

| Field Label | Type | Reference / Notes |
| :--- | :--- | :--- |
| Number | String | Auto-generated (`FND0000XX`) |
| Active | True/False | Default `true`; set to `false` on return |
| Item Name | String | Short name of the found item |
| Category | Choice | Electronics, Accessories, Bags, Clothing, Documents, Other |
| Brand | String | Brand name |
| Model | String | Model name/number |
| Colour | Choice | Colour dropdown |
| Description | String | Detailed description |
| Found Location | String | Where item was discovered |
| Found Date | Date/Time | When item was discovered |
| Storage Location | String | Help desk / locker / office storing the item |
| Finder | Reference | User (`sys_user`) |
| Status | Choice | Default `Submitted` (via `SV - Set Found Item Defaults`) |

---

## 5. Lost Report (`x_snc_servicevibe_lost_report`, Prefix: `LST`)
Stores lost item reports submitted by students and employees.

| Field Label | Type | Reference / Notes |
| :--- | :--- | :--- |
| Number | String | Auto-generated (`LST0000XX`) |
| Active | True/False | Default `true`; set to `false` when recovered |
| Item Name | String | Short name of the lost item |
| Category | Choice | Electronics, Accessories, Bags, Clothing, Documents, Other |
| Brand | String | Brand name |
| Model | String | Model name/number |
| Colour | Choice | Colour dropdown |
| Description | String | Detailed description |
| Last Seen Location | String | Where item was last seen |
| Lost Date | Date/Time | When item was last seen |
| Reporter | Reference | User (`sys_user`) |
| Status | Choice | Default `Open` (via `SV - Set Lost Report Defaults`) |

---

## 6. Match Suggestion (`x_snc_servicevibe_match_suggestion`, Prefix: `MAT`)
Stores candidate pairs and detailed scoring breakdowns. **Admin-only ACLs** prevent claimants from viewing raw scores.

| Field Label | Type | Reference / Notes |
| :--- | :--- | :--- |
| Number | String | Auto-generated (`MAT0000XX`) |
| Lost Report | Reference | `Lost Report` |
| Found Item | Reference | `Found Item` |
| Brand Score | Decimal | Brand similarity score |
| Colour Score | Decimal | Colour similarity score |
| Date Score | Decimal | Date proximity score |
| Description Score | Decimal | Text/semantic similarity score |
| Location Score | Decimal | Location similarity score |
| Image Similarity | Decimal | Cosine similarity from image vectors |
| Total Score | Decimal | Weighted combined score (0–100) |
| Confidence | Choice | `High`, `Medium`, `Low` |
| Review Status | Choice | Default `pending` (`Pending`, `Accepted`, `Rejected`) |
| Reviewed By | Reference | User (`sys_user`) |
| Review Date | Date/Time | Timestamp of admin review |
