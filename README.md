# ServiceVibe — AI-Powered Lost & Found Management System

> **ServiceNow Hackathon (in collaboration with KPMG)**  
> **CMR College of Engineering and Technology**, Hyderabad, Telangana  
> *Innovating for a Smarter Tomorrow*
> Demo Video Link of Project[https://drive.google.com/file/d/1miu4DMS_Z33S3q-pTF3QNeJqVJlZ6A0s/view?usp=drivesdk]

![ServiceNow](https://img.shields.io/badge/Platform-ServiceNow-293E40?style=flat-square&logo=servicenow&logoColor=white)
![Scope](https://img.shields.io/badge/App%20Scope-ServiceVibe-00A88F?style=flat-square)
![ATF](https://img.shields.io/badge/ATF%20Regression-4%2F4%20Passed-brightgreen?style=flat-square)
![AI Matching](https://img.shields.io/badge/Embeddings-MiniLM%20%2B%20CLIP-blue?style=flat-square)

**ServiceVibe** is an end-to-end, AI-powered Lost & Found Management System built on ServiceNow. It connects students and campus users through the **Employee Center (`/esc`)**, automates candidate matching using **semantic text and image embeddings** via an external Python API, enforces **human-in-the-loop ownership verification** inside a custom **UI Builder Admin Workspace**, and maintains a complete **chain-of-custody audit log** with real-time operational analytics.

---

## Key Highlights

- **Student Self-Service Portal (Employee Center `/esc`)**: Dedicated Record Producers for reporting lost items, reporting found items, submitting ownership claims, and tracking personal submissions in one place (`sv_my_reports`).
- **Smart Adaptive Forms**: Reusable `SV Category Extra Details` variable set with dynamic visibility, 15-character description quality validation, image attachment support, and auto-filled reporter/finder ownership and contact email.
- **Multimodal AI Matching Engine**: Generates **text embeddings** (`all-MiniLM-L6-v2`) and **image embeddings** (`clip-vit-base-patch32`) asynchronously via Outbound REST to a Python API. Compares active records within matching categories with weighted scoring and a minimum threshold of **30**.
- **Human-in-the-Loop Verification**: AI match scores are recommendations—not proof of ownership. Admins review matches side-by-side, accept/reject candidates, verify ownership evidence, approve claims, and record physical handover in the **Custody Log**.
- **Automated Email Notifications**: Accepted matches trigger an email notification to the lost item reporter containing matched item details, a link to the found image, and instructions to submit an ownership claim.
- **Real-Time Analytics & Aging Alerts**: Two-tab UI Builder Analytics Dashboard (`Live Operations & Recovery` and `Hotspots, Aging & SLA`) with dynamic category filtering, plus a daily Scheduled Job flagging unclaimed inventory stored **30+ days**.
- **Automated Test Framework (ATF)**: Full 4-test regression suite (`ATF-01` through `ATF-04`) verifying defaults, relational chains, and matching/category gating logic.

---

## End-to-End 10-Step Workflow

```text
1. User Login into Employee Center (ESC)
2. Submit Lost / Found Report (+ optional image attachment)
3. Business Rules trigger automatically
4. Outbound REST sends text & image to Python API -> saves vectors in Embedding table
5. ServiceVibeMatcher computes weighted score (text + image similarity)
6. Scores > 30 are created as Pending Match Suggestions
7. Admin reviews candidates in ServiceVibe Admin Workspace (UI Builder)
8. Admin accepts or rejects the match
9. Automated email sent to the reporter with match & image details
10. Reporter submits Ownership Claim -> Admin verifies, approves & hands over -> Custody Log updated
```

---

## Repository Structure

```text
ServiceVibe/
├── README.md                                  # Project overview and quick start
├── LICENSE                                    # MIT License
├── .gitignore                                 # Standard ignore rules for ServiceNow/Python/media
├── CONTRIBUTING.md                            # Update Set & collaboration guidelines
├── docs/
│   ├── ARCHITECTURE.md                        # System architecture & integration flow
│   ├── DATA_MODEL.md                          # Complete schema for all 6 custom tables
│   ├── WORKFLOW_AND_AI_MATCHING.md            # Embeddings, scoring, notifications & handover
│   ├── PORTAL_AND_EMPLOYEE_CENTER.md          # Employee Center, Record Producers & Client Scripts
│   ├── ADMIN_WORKSPACE_AND_DASHBOARD.md       # UI Builder workspace pages & analytics dashboard
│   ├── TESTING_AND_ATF.md                     # ATF test cases & ACL impersonation verification
│   ├── DEMO_GUIDE.md                          # Walkthrough of recorded demos & sample records
│   └── TEAM_AND_ROLES.md                      # 6-member team allocation & update sets
├── servicenow/
│   ├── script_includes/README.md              # ServiceVibeAdminUtils & ServiceVibeMatcher overview
│   ├── business_rules/README.md               # All 8 Business Rules documented
│   ├── scheduled_jobs/README.md               # Daily 30+ day aging inventory job
│   └── portal/catalog_client_scripts_reference.md  # Portal client script & variable set notes
└── media/
    └── README.md                              # Placeholder guide for uploading demo videos/screenshots
```

> **Note:** ServiceNow application artifacts (tables, Business Rules, UI Builder pages, Flow/Notifications, and ATF tests) live inside the `ServiceVibe` scoped application on the ServiceNow instance. This repository documents the complete architecture, data model, automation rules, portal implementation, testing strategy, and demo walkthroughs.

---

## Quick Reference: Custom Tables

| Table Label | Table Name | Prefix | Purpose |
| :--- | :--- | :--- | :--- |
| **Lost Report** | `x_snc_servicevibe_lost_report` | `LST` | Tracks lost item submissions from students/users |
| **Found Item** | `x_snc_servicevibe_found_item` | `FND` | Tracks found items and physical storage locations |
| **Embedding** | `x_snc_servicevibe_embedding` | — | Stores `all-MiniLM-L6-v2` text vectors & `clip-vit-base-patch32` image vectors |
| **Match Suggestion** | `x_snc_servicevibe_match_suggestion` | `MAT` | Stores AI-scored lost/found pairs for admin review |
| **Claim** | `x_snc_servicevibe_claim` | `CLM` | Tracks ownership claims, verification, and approval |
| **Custody Log** | `x_snc_servicevibe_custody_log` | `CUS` | Immutable audit trail of physical item movements & handovers |

---

## Team

| Member | Role | Local Update Set |
| :--- | :--- | :--- |
| **Manish Rathod** | Team Lead & Integration | `SV_Manish_Integration` |
| **Sadhineni Yaswanth Kumar** | Database & Foundation | `SV_Yaswanth_Database` |
| **Chakinarapu Srinitha** | AI Matching | `SV_Srinitha_Matching` |
| **Kamana Tejashree** | Portal Owner (Employee Center & UI) | `SV_Tejashree_Portal` |
| **Gedela Charan** | Admin Workspace & Workflows | `SV_Charan_Workspace` |
| **Nimma Manideep Reddy** | Reports, Dashboards & QA | `SV_Manideep_Reports` |

---

## Documentation Links

- [System Architecture](docs/ARCHITECTURE.md)
- [Data Model & Tables](docs/DATA_MODEL.md)
- [Workflow & AI Matching](docs/WORKFLOW_AND_AI_MATCHING.md)
- [Employee Center & Portal (Portal Owner)](docs/PORTAL_AND_EMPLOYEE_CENTER.md)
- [Admin Workspace & Analytics Dashboard](docs/ADMIN_WORKSPACE_AND_DASHBOARD.md)
- [Testing & ATF Regression Suite](docs/TESTING_AND_ATF.md)
- [Demo Walkthrough Guide](docs/DEMO_GUIDE.md)
- [Team & Roles](docs/TEAM_AND_ROLES.md)
