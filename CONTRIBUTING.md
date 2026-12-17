# Contributing & Update Set Guidelines

ServiceVibe is built inside the **`ServiceVibe`** scoped application on ServiceNow. To prevent conflicts on a shared hackathon instance, all contributors follow strict Update Set isolation:

## Rules
1. **Work strictly inside the `ServiceVibe` scope** (temporarily switching to `Employee Center` only when editing `/esc` Quick Links instance options, then immediately switching back).
2. **Use your assigned Local Update Set** — never edit records belonging to another teammate's workstream.
   - `SV_Manish_Integration` — Integration & REST
   - `SV_Yaswanth_Database` — Tables, fields, ACLs, defaults
   - `SV_Srinitha_Matching` — AI Matching & Embeddings
   - `SV_Tejashree_Portal` — Employee Center, Record Producers, Variable Sets, Client Scripts
   - `SV_Charan_Workspace` — Admin Workspace & Workflow actions
   - `SV_Manideep_Reports` — Dashboards, Reports, ATF & QA
3. **Never duplicate core tables** — reuse the 6 custom tables defined in `docs/DATA_MODEL.md`.
4. **Test with role impersonation** — confirm students can only read their own Lost/Found/Claim records and cannot access `Match Suggestion` records directly.
5. **Run the ATF suite** (`ServiceVibe End-to-End Regression Suite`) before finalizing demo changes.
