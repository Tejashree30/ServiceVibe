# Testing & Automated Test Framework (ATF)

## Regression Suite: `ServiceVibe End-to-End Regression Suite`
All four tests pass with **`Success`** status in ServiceNow ATF:

| Test ID | Test Name | What It Validates |
| :--- | :--- | :--- |
| **ATF-01** | Lost & Found Intake and Default Rules | Inserting a Lost Report sets `Status = Open`; inserting a Found Item sets `Status = Submitted`. |
| **ATF-02** | Claim & Custody Log Defaults | Inserting a Claim sets `Verification Status = Pending`; inserting a Custody Log auto-populates `Timestamp`. |
| **ATF-03** | End-to-End 5-Table Relational Chain | Creates and links records across `Lost Report` → `Found Item` → `Match Suggestion` → `Claim` → `Custody Log`. |
| **ATF-04** | AI Matching Engine & Category Gate | Verifies mismatched categories produce no Match Suggestion, while matching items generate a pending suggestion with `Total Score >= 80`. |

## Manual & Security Verification
- **Role Impersonation Tests**: Tested reporting flows with multiple student users (`Manish Rathod`, `Yesh Kumar`) to confirm:
  - Users can submit Lost Reports, Found Items, and Ownership Claims.
  - Users see only their own records in `Track My Reports` (`sv_my_reports`).
  - `Match Suggestion` records remain restricted to administrators.
- **Email Notification Test**: Verified automated Gmail delivery (`Possible Match Found for Your Lost Item - MAT000084`) with clickable found-image attachment link.
