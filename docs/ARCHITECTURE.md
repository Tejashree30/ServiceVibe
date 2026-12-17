# System Architecture

## High-Level Layers

1. **User Presentation Layer — Employee Center (`/esc`)**
   - Entry point for students and campus users.
   - Provides Quick Links for `Report a Lost Item`, `Report a Found Item`, `Track My Reports`, and `Submit Ownership Claim`.
   - Enforces user-scoped visibility via `Reporter`, `Finder`, and `Claimant` references.

2. **Admin Presentation Layer — ServiceVibe Admin Workspace (UI Builder)**
   - Dedicated operational workspace restricted to `x_snc_servicevibe.admin`.
   - Contains 7 side-navigation pages including Match Review, Claim Management, Inventory Management, Lost Reports, Custody History, and the Analytics Dashboard.

3. **ServiceNow Application Layer (`ServiceVibe` Scope)**
   - **Data Layer**: 6 custom tables (`Lost Report`, `Found Item`, `Embedding`, `Match Suggestion`, `Claim`, `Custody Log`).
   - **Automation Layer**: 8 Business Rules (before-insert defaults, async embedding triggers, after-insert/update matching triggers).
   - **Logic Layer**: 2 Script Includes (`ServiceVibeMatcher` and `ServiceVibeAdminUtils`).
   - **Background Operations**: 1 daily Scheduled Script Execution (`SV - Check Aging Unclaimed Inventory (30+ Days)`).
   - **Quality Assurance**: 4 Automated Test Framework (ATF) tests grouped into `ServiceVibe End-to-End Regression Suite`.

4. **External AI Embedding Layer (Python API)**
   - Invoked from ServiceNow via **Outbound REST Message**.
   - **Text Model**: `all-MiniLM-L6-v2`
   - **Image Model**: `clip-vit-base-patch32`
   - Returns vector embeddings stored in the `Embedding` table (`x_snc_servicevibe_embedding`).

## Component Flow

```text
Employee Center (/esc)
   │  (Submit Lost/Found Report + Image)
   ▼
ServiceNow Tables (LST / FND + sys_attachment)
   │  (Async Business Rules -> Outbound REST)
   ▼
External Python API (all-MiniLM-L6-v2 & clip-vit-base-patch32)
   │  (Vector embeddings returned)
   ▼
Embedding Table (x_snc_servicevibe_embedding)
   │  (After Insert/Update BR -> ServiceVibeMatcher)
   ▼
Match Suggestion Table (MAT, score > 30)
   │  (Admin reviews in UI Builder Workspace)
   ▼
Accepted Match -> Email Notification (Gmail) -> Ownership Claim (CLM)
   │  (4-step verification & handover)
   ▼
Custody Log (CUS, Action = Returned) + Closed LST/FND Records + Live Dashboard
```
