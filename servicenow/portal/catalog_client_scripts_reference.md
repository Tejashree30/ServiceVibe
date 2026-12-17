# Portal Catalog Client Scripts & Variable Set Notes

## Variable Set: `SV Category Extra Details` (`sv_category_extra_details`)
- Type: Single Row (Order `1000`)
- Attached to: `Report a Lost Item`, `Report a Found Item`
- Variables:
  - `device_type`
  - `serial_hint`
  - `document_type`
  - `name_on_document`
  - `distinguishing_marks`

## Catalog Client Scripts (`UI Type: All`)
1. **`SV - Hide Extra Fields on Load`** — `onLoad` script ensuring category-specific fields stay hidden until relevant.
2. **`SV - Validate Description Quality`** — `onSubmit` script requiring descriptions to meet the **15-character minimum** for better semantic matching.

> Tip: Always set **UI Type** to **`All`** so scripts run properly in Employee Center (`/esc`).
