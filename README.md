# VELOOP Rewards — Data Readiness & Management Blueprint

A proposed analytics data blueprint for a rewards platform. This repository contains a structured data model, event-tracking plan, KPI catalogue, data-quality controls, governance recommendations, and a Python profiler for use when source data becomes available.

> **Important:** This is a design/blueprint project, not an analysis of real VELOOP production data. The report states that referenced datasets are simulated and that profiling/audit counts remain pending until a dataset is supplied. Company-specific facts, sheet names, thresholds, and operational assumptions should be verified with the relevant stakeholders before implementation.

## Project contents

| File | Purpose |
|---|---|
| `VELOOP_Data_Blueprint.xlsx` | Main workbook: work-package specifications, entities, data dictionary, ER model, KPI catalogue, event plan, profiling plan, DQ audit, controls, dashboard and governance. |
| `docs/VELOOP_Blueprint_Report.docx` | Written project report and design rationale. |
| `assets/VELOOP_ER_Diagram.png` | Entity-relationship diagram. |
| `profile_data.py` | Python utility to profile CSV/XLSX files and produce generic data-quality findings. |
| `requirements.txt` | Python dependencies. |

## Main design areas

- **Data model:** 11 entities plus a raw event table, with documented fields and relationships.
- **Event tracking:** client-side user actions separated from server-confirmed outcomes.
- **Wallet and withdrawals:** append-only wallet ledger concept and explicit withdrawal lifecycle states.
- **KPIs:** definitions and calculation notes in the workbook's `I_KPICatalogue` sheet.
- **Data quality:** checks for missing values, duplicate keys/rows, invalid amounts, date issues, possible email/PII exposure, category inconsistencies, orphan user IDs and selected timestamp-order violations.
- **Governance:** sensitivity classification, role-based access, retention and verification items.

## Run the data profiler

### 1. Set up

Python 3.9+ is recommended.

```bash
python -m venv .venv
```

Activate the environment:

**Windows**
```bash
.venv\Scripts\activate
```

**macOS/Linux**
```bash
source .venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

### 2. Prepare input data

Place CSV files or an Excel workbook (`.xlsx`) containing the tables to profile in a folder. The script reads each CSV file and each sheet in each Excel workbook in that folder.

**Do not commit private, personal, confidential, or production data to this public repository.** Use synthetic or properly anonymized data and obtain authorization before processing any real dataset.

### 3. Run

```bash
python profile_data.py path/to/input_data path/to/output
```

If the input folder is omitted, the current directory is used. If the output folder is omitted, results are written to the current directory.

### 4. Outputs

- `profile_results.csv` — table/column-level row counts, data types, missing-value counts, distinct counts and numeric ranges where applicable.
- `dq_findings.csv` — detected data-quality issues and their counts.

The profiler performs generic heuristic checks. Findings require human review; a detected issue is not automatically proof of a data defect. Results depend entirely on the supplied input files.

## Workbook guide

The workbook is organized into work packages. Key reference sheets include:

- `G_DataDictionary` — field-level definitions.
- `H_DataModel` — logical data model.
- `I_KPICatalogue` — KPI definitions.
- `F_EventPlan` — event-tracking specification.
- `J_Profiling` and `K_DQAudit` — profiling and audit plans.
- `L_DQControls` — proposed data-quality controls.
- `P_Governance` — governance design.
- `S_Assumptions` — assumptions and items requiring verification.

## Limitations and next steps

1. Obtain the authorized source dataset and confirm its schema.
2. Map source columns to the proposed data dictionary.
3. Run the profiler and review the generated findings.
4. Replace pending counts with measured results.
5. Validate KPI definitions, thresholds, privacy requirements and assumptions with Product, Engineering, Finance and Legal stakeholders.
6. Update the workbook and report with verified evidence.

## Project status

**Blueprint prepared; live-data profiling and production validation are pending.**

## Author

Vikash Raj Patel  
Integrated M.Tech — Artificial Intelligence and Bioinformatics  
Vellore Institute of Technology (VIT), Bhopal
