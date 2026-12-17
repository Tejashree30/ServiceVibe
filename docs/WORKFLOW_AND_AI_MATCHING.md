# Workflow & AI Matching Engine

## Embedding Generation Pipeline
1. When a **Lost Report** or **Found Item** is inserted/updated, async Business Rules (`Generate Lost Report Embedding` / `Generate Found Report Embedding`) invoke an Outbound REST Message to the Python API.
2. When an image attachment is uploaded to either table, `Generate Attachment Image Embedding` runs asynchronously on `sys_attachment`.
3. The Python API generates:
   - **Text Embedding**: `all-MiniLM-L6-v2`
   - **Image Embedding**: `clip-vit-base-patch32`
4. Vectors are stored in the `Embedding` table with `Processing Status = Completed`.

## Matching Logic (`ServiceVibeMatcher`)
- Triggered automatically by `SV - Trigger Matching on Lost Report` and `SV - Trigger Matching on Found Item`.
- **Category Gate**: Only compares active Lost Reports and Found Items that share the same **Category** (validated by `ATF-04`).
- **Minimum Threshold**: `MIN_THRESHOLD = 30`. Only pairs exceeding the threshold create a `Match Suggestion` record (`Pending`).
- **Text Similarity**: In `evaluatePair()`, uses semantic cosine similarity on stored `Text Vector` values, falling back to keyword similarity if vectors are unavailable.
- **Image Similarity**: When both records have `Image Vector` values, computes semantic cosine similarity between the two image vectors.
- **Responsible AI Principle**: Match scores are strictly **recommendations, not proof of ownership**. Human administrator review and ownership verification are mandatory before any item handover.

## Post-Match Notification & Handover Workflow
1. Admin previews both records in **Match Review** and clicks **Accept Match**.
2. An automated email notification (`Possible Match Found for Your Lost Item - MATXXXXXXX`) is sent to the reporter with:
   - Lost Report number & item name
   - Matched Found Item number, name, and location
   - Direct link to view/download the found item image
   - Instructions to log in to the portal and submit an ownership claim
3. Reporter submits **Ownership Claim (`CLM`)** in Employee Center.
4. Admin steps through the 4-button guided workflow in Claim Management:
   - **Start Verification** → `Verification Status = Under Review`
   - **Verify Ownership** → `Verification Status = Verified` + sets `Verified By` & `Verification Date`
   - **Approve Claim** → `Approval Status = Approved` (item awaits handover)
   - **Complete Handover** → Automatically creates **Custody Log (`CUS`)** with `Action = Returned` and closes both `Lost Report` (`Recovered`, `Active = false`) and `Found Item` (`Returned`, `Active = false`).
