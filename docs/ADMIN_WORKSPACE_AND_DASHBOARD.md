# ServiceVibe Admin Workspace & Analytics Dashboard

Built in **UI Builder** and restricted to the **`x_snc_servicevibe.admin`** role.

## Workspace Pages (7 Side-Navigation Routes)
| Page | URL Path | Type | Purpose |
| :--- | :--- | :--- | :--- |
| **Home** | `/home` | Landing | Live KPI cards (`Pending Matches`, `Pending Claims`, `Awaiting Handover`, `Stored Inventory`) + Quick Actions |
| **Match Review** | `/matches` | List / Record | Side-by-side preview of Lost Report & Found Item, score breakdown, `Accept Match` / `Reject Match` |
| **Claim Management** | `/claims` | List / Record | 4-step workflow: `Start Verification`, `Verify Ownership`, `Approve Claim`, `Complete Handover` |
| **Inventory Management** | `/inventory` | List / Record | All Found Items and physical storage status |
| **Lost Report Management** | `/lost-reports` | List / Record | All Lost Reports and recovery status |
| **Custody History** | `/custody-history` | List / Record | Complete `CUS` audit trail of item movements & handovers |
| **Analytics Dashboard** | `/analytics` | Dashboard | Real-time operations, recovery, hotspots, aging & SLA metrics |

## Analytics Dashboard Tabs
### Tab 1: `Live Operations & Recovery`
- **KPI Cards**: `Open Lost Reports`, `Unclaimed Found Items`, `Matches Awaiting Review`, `Recovered Items`, `Successfully Returned`
- **Visualizations**: Recovery Rate & Report Status, Match Suggestions by Review Status, Claims by Approval Status, Reports by Item Category, Match Confidence Breakdown

### Tab 2: `Hotspots, Aging & SLA`
- **KPI Cards**: `Aging Inventory (> 30 Days)`, `Claims Pending Verification`
- **Visualizations**: Most Frequently Reported Loss Locations, Open Claims & Handovers Queue, Recent Custody Handovers

### Interactive Filtering
- Global **`Filter by Item Category`** selector (e.g., filtering by `Electronics`) dynamically updates KPIs and charts across both tabs in real time.
