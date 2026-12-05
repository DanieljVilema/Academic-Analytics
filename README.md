# Academic Analytics & Automated Institutional Reporting Platform

An offline-first classroom assessment registry and automated ETL reporting platform designed to measure student computational thinking gains across pre-test and post-test evaluations and generate standardized Word (`.docx`) and PDF institutional audit reports.

## Key Capabilities

- **Zero-Internet Local Server (`server.js`):** Native Node.js HTTP server (`http://localhost:3000`) with local JSON file persistence (`data/db.json`) so educators can manage rosters and scores in offline classrooms.
- **Optional Cloud Deployment (`api/data.js`, `supabase/schema.sql`, `vercel.json`):** Supports serverless deployment on Vercel backed by Supabase when online synchronization is desired.
- **Classroom & Assessment Management (`paginas/`):**
  - Create, edit, and organize classes (`Clase 1`, `Clase 2`, etc.) with custom max scores per activity.
  - Register students individually or via bulk import, record activity grades with automatic total calculation, and export class gradebooks as Excel-compatible CSVs.
  - Export and import full JSON backups directly from the UI.
- **Automated Node.js + Python ETL Reporting Pipeline (`scripts/`):**
  - `scripts/process_test_data.js` ingests raw Excel evaluation workbooks (`xlsx`), grades pre-test vs. post-test answer keys, and outputs structured analytics (`data/test_results_paralelo_b.json`).
  - `scripts/generate_docx_report.py` (`python-docx`) compiles the processed metrics into standardized institutional Word/PDF audit reports.

## Tech Stack

| Layer | Technologies |
|---|---|
| Backend Server | Node.js (>= 20, Native HTTP Server) |
| Frontend UI | Vanilla JavaScript (ES Modules), HTML5, CSS3 |
| ETL & Reporting | Node.js (`xlsx` / SheetJS), Python 3 (`python-docx`) |
| Optional Cloud Sync | Vercel Serverless Functions, Supabase (`@supabase/supabase-js`) |

## Quick Start (Offline Local Mode)

1. Ensure **Node.js 20+** is installed.
2. Install dependencies and start the local server:

```bash
git clone https://github.com/DanieljVilema/Academic-Analytics.git
cd Academic-Analytics
npm install
npm start
```

3. Open in your browser:

```text
http://localhost:3000
```

> **Note:** Do not serve this app via VS Code Live Server if you want edits saved to disk — Live Server only serves static files and does not run the `/api/data` persistence endpoint provided by `npm start`.

## Automated ETL & Report Generation

To re-run the pre/post-test evaluation ETL pipeline and regenerate the institutional report:

```bash
# 1. Process raw Excel evaluation sheets into structured JSON
node scripts/process_test_data.js

# 2. Generate formatted Word (.docx) institutional report (requires python-docx)
pip install python-docx
python scripts/generate_docx_report.py
```

## Project Structure

```text
Academic-Analytics/
├── index.html                 # Entry redirect to main application view
├── server.js                  # Local Node.js HTTP server & /api/data persistence
├── package.json               # Node.js >=20 config & dependencies (@supabase/supabase-js, xlsx)
├── vercel.json                # Optional Vercel deployment config
├── api/
│   └── data.js                # Serverless Supabase data endpoint
├── supabase/
│   └── schema.sql             # Database schema for optional cloud mode
├── data/
│   ├── db.example.json        # Example gradebook data structure
│   ├── db.json                # Local classroom database
│   └── test_results_paralelo_b.json
├── paginas/
│   ├── index.html             # Classes & main overview
│   ├── clase.html             # Per-class activity & grading matrix
│   ├── dashboard.html         # Visual analytics dashboard
│   ├── estudiantes.html       # Student roster management
│   └── informe-resultados.html# Institutional results summary view
├── scripts/
│   ├── process_test_data.js   # Excel pre/post-test ETL processor
│   ├── generate_docx_report.py# Automated Word (.docx) audit report generator
│   ├── sync_default_data.js   # Default dataset synchronization helper
│   └── update_db.js           # Database update script
└── src/
    ├── css/                   # Stylesheets (styles, dashboard, layout, report)
    └── js/                    # Modular client logic (app, backup, class-detail, dashboard, report, storage, students)
```