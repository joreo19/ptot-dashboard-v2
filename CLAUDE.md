# PTOT Dashboard v2 (ptot-fresh)

**ABANDONED — do not work here.** An attempted clean-codebase rebuild of the PTOT
revenue dashboard that never went anywhere: a single commit from 2026-03-14. The
active dashboard is `PTOT/Dashboard/` (v1), which has 50+ commits and ongoing work.

GitHub: github.com/joreo19/ptot-dashboard-v2 — still on the personal account.
This repo was deliberately **not** moved to the JandTSolutions org with the
active repos, because it is dead.

## Stack

- **Framework**: Streamlit 1.32.0
- **Data**: Google Drive API + openpyxl + pandas
- **Charts**: Plotly 5.19.0
- **Auth**: Google Service Account

## How to Run

```bash
pip install -r requirements.txt
streamlit run app.py
# Accessible at http://localhost:8501
```

Requires either:
- `GOOGLE_SERVICE_ACCOUNT` env var (JSON string), or
- `service_account.json` file in project root (DO NOT COMMIT)

## Key Files

- `app.py` — Streamlit UI and dashboard logic
- `data_loader.py` — Google Drive API integration and Excel parsing

## Notes

- Not active. `PTOT/Dashboard/` (v1) is the live dashboard; this rebuild was dropped
- Same data sources as v1: Google Drive Excel files, one per year (2021–2026)
- `service_account.json` must never be committed
- See `PTOT/Dashboard/CLAUDE.md` for full context on data structure, worker columns, and Drive file IDs — the same constraints apply here
