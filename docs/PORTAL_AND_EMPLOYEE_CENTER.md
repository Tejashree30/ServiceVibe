# Employee Center & Portal (Portal Owner Workstream)

> **Owner:** Kamana Tejashree (`SV_Tejashree_Portal`)

## Entry Point: Employee Center (`/esc`)
Configured with Quick Links to provide a clean, student-friendly self-service experience:
- **Report a Lost Item** — Record Producer mapped to `x_snc_servicevibe_lost_report`
- **Report a Found Item** — Record Producer mapped to `x_snc_servicevibe_found_item`
- **Track My Reports** — Redirects to portal page `sv_my_reports`
- **Submit Ownership Claim** — Record Producer mapped to `x_snc_servicevibe_claim`

## Record Producers & Data Mapping
### 1. Report a Lost Item
- Mapped fields: `Item Name`, `Category`, `Brand`, `Model`, `Colour`, `Description`, `Last Seen Location`, `Lost Date & Time`, plus auto-filled `Contact Email`.
- Supports image attachments directly on submission (`sys_attachment`).
- Server script sets `current.reporter = gs.getUserID()` and displays a confirmation message with the generated `LST` reference number.

### 2. Report a Found Item
- Mapped fields: `Item Name`, `Category`, `Brand`, `Model`, `Colour`, `Description`, `Found Location`, `Found Date & Time`, `Storage Location`, plus auto-filled `Contact Email`.
- Supports image attachments directly on submission.
- Server script sets `current.finder = gs.getUserID()` and displays a confirmation message with the generated `FND` reference number.

### 3. Submit Ownership Claim
- Mapped to `x_snc_servicevibe_claim`.
- Links to the accepted `Match Suggestion` and captures `Verification Details`.
- Server script sets `current.claimant = gs.getUserID()` and `current.claim_date = new GlideDateTime()`.

## Reusable Variable Set: `SV Category Extra Details`
- Internal name: `sv_category_extra_details` (Single Row, Order `1000`).
- Included in **both** `Report a Lost Item` and `Report a Found Item`.
- Variables (5): `device_type`, `serial_hint`, `document_type`, `name_on_document`, `distinguishing_marks`.

## Catalog Client Scripts (`UI Type: All`)
- **`SV - Hide Extra Fields on Load`**: Keeps forms clean by hiding category-specific fields until needed.
- **`SV - Validate Description Quality`**: Enforces a minimum **15-character** description to improve AI matching accuracy.

## Tracking Page: `My Lost & Found Reports` (`sv_my_reports`)
Built in Service Portal Designer with three `Data Table from Instance Definition` widgets filtered strictly to the logged-in user:
1. **My Lost Reports** (`Reporter = logged-in user`)
2. **My Found Items** (`Finder = logged-in user`)
3. **My Ownership Claims** (`Claimant = logged-in user`)

## Implementation Notes & Lessons Learned
- **Empty Select Box Dropdowns**: Fixed by setting `Choice table`, `Choice field`, and `Include none` under Type Specifications on `Select Box` variables.
- **Employee Center Quick Links Scope Lock**: Editing `/esc` Quick Links requires temporarily switching scope from `ServiceVibe` to `Employee Center`, saving `Instance Options`, and switching right back to `ServiceVibe` + `SV_Tejashree_Portal`.
- **Portal Client Scripts**: `UI Type` must be set to **`All`** (not `Desktop`) for Catalog Client Scripts to execute in Employee Center.
