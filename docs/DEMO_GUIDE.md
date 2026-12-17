# Recorded Demo Walkthrough Guide

Three videos showcase the complete **ServiceVibe** system:

## 1. Full Architecture & Live Headphones Demo (`9:20`)
- **Backend Walkthrough**: All 6 custom tables in ServiceNow Studio, `ServiceVibeAdminUtils`, `ServiceVibeMatcher`, all 8 Business Rules, daily aging job, 4/4 passing ATF suite, and UI Builder workspace setup.
- **Live Scenario (Sony WH-1000XM4 Headphones)**:
  - `Manish Rathod` submits Lost Report **`LST000055`** (Status: `Open`)
  - `Yesh Kumar` submits Found Item **`FND000050`** (Status: `Submitted`)
  - System creates **`MAT000072`** (Location `100`, Colour `100`, Brand `90`, Date `80`, Total `59`)
  - Admin accepts match, creates Claim **`CLM000026`**, completes 4-step verification & handover
  - Custody Log **`CUS000029`** created (`Returned`); `LST000055` updated to `Recovered` (`Active = false`), `FND000050` to `Returned` (`Active = false`)
  - Analytics Dashboard demonstrated with live **`Electronics`** category filter

## 2. Multimodal Image Matching & Email Notification Demo (`4:06`)
- **Live Scenario (White OnePlus Nord 4 Mobile Phone with Photos)**:
  - `Manish Rathod` submits **`LST000059`** with `image.png`
  - `Yesh Kumar` submits **`FND000054`** with `image.png`
  - `Embeddings` table shows two `Completed` records using **`all-MiniLM-L6-v2`** (text) and **`clip-vit-base-patch32`** (image)
  - System generates High-confidence Match **`MAT000084`**:
    - Total Score: **`87`**
    - Image Similarity: **`92`**
    - Brand Score: **`100`**, Colour Score: **`100`**, Date Score: **`100`**
    - Description Score: **`80`**, Location Score: **`67`**
  - Automated email sent to Gmail: *Possible Match Found for Your Lost Item - MAT000084* with downloadable found image link
  - `Manish Rathod` submits **`CLM000037`** via `Submit Ownership Claim`
  - Admin completes verification & handover → Custody Log **`CUS000031`** (`Returned`)

## 3. End-to-End 10-Step Workflow Animation (`1:44`)
- Visual step-by-step explainer covering ESC login, submission, Business Rules, Outbound REST to Python API, vector storage, weighted scoring, threshold (`> 30`), admin acceptance, email notification, and claim/custody closure.
