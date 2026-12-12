<p align="center">
  <img src="docs/assets/banner.svg" alt="Restaurant market expansion analysis banner" width="100%">
</p>

# Restaurant Market Expansion Analysis

![Python 3.11](https://img.shields.io/badge/Python-3.11-3776AB?logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white)
![scikit--learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white)
![Tests](https://img.shields.io/badge/tests-37%20passing-2ea44f)

This project compares three ways to shortlist US metropolitan areas for limited-service restaurant expansion: population, an establishment-density white-space score, and Ridge regression. It uses official Census and OMB data, applies a fixed historical cutoff, and evaluates the rankings against later industry-wide establishment counts.

## Results at a glance

The held-out evaluation uses the 100 largest eligible metropolitan areas at the 2018-02-01 cutoff and CBP establishment net additions from 2018 to 2021. Values below are from the committed evaluation tables and [final audit](FINAL_AUDIT.md).

| K | Method | Selected additions | Regret | Overlap with hindsight | Precision@K |
|---:|---|---:|---:|---:|---:|
| 5 | Population | -8 | 1,210 | 2 | 0.40 |
| 5 | White-space | 838 | 364 | 3 | 0.60 |
| 5 | Ridge | -8 | 1,210 | 2 | 0.40 |
| 10 | Population | 29 | 1,819 | 3 | 0.30 |
| 10 | White-space | 1,081 | 767 | 5 | 0.50 |
| 10 | Ridge | 29 | 1,819 | 3 | 0.30 |
| 20 | Population | 139 | 2,413 | 8 | 0.40 |
| 20 | White-space | 1,359 | 1,193 | 10 | 0.50 |
| 20 | Ridge | 53 | 2,499 | 8 | 0.40 |

White-space led on captured additions and regret for K=5, 10, and 20 in this single evaluation window. The outcome measures industry-wide establishment changes; it does not measure chain revenue, profit, survival, or causal effects of entry.

![Observed net additions for the three methods](outputs/figures/captured_net_additions_by_k.png)

## Pipeline

```mermaid
flowchart LR
    A[Official Census CBP, PEP and OMB files] --> B[Validate sources and build MSA panel]
    B --> C[Apply date cutoffs and leakage checks]
    C --> D[Select 100 candidates by 2016 population]
    D --> E[Rank with population, white-space and Ridge]
    E --> F[Evaluate against 2018–2021 CBP outcomes]
    F --> G[Tables, figures and audit report]
```

## Highlights

- **Time cutoff:** features are dated before 2010-01-01 for training and before 2018-02-01 for evaluation; target periods follow their respective cutoffs.
- **Leakage checks:** the top-100 candidate set is selected using 2016 population and CBSA tie-breakers; held-out labels are removed before ranking.
- **Held-out evaluation:** all three methods use the same 100 candidates and are compared with 2018–2021 establishment outcomes. The period includes COVID-19 and is the only evaluation window.
- **Source and data checks:** the source manifest records status, sizes, and SHA-256 hashes; processed panel and ranking outputs are validated by the build and tests.

## Quickstart

Use Python 3.11.9. From a fresh clone in PowerShell:

```powershell
git clone https://github.com/punitgauttam/restaurant-market-expansion-ml.git
cd restaurant-market-expansion-ml
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m pytest -q
.\.venv\Scripts\python.exe -m src.fetch_data
.\.venv\Scripts\python.exe -m src.build_dataset
.\.venv\Scripts\python.exe run_all.py --train-cutoff 2010-01-01 --evaluation-cutoff 2018-02-01
.\.venv\Scripts\python.exe reports/verify_reports.py
```

The source downloader needs network access to official Census and OMB endpoints. It validates cached downloads and does not extract archives. The resulting rankings and plots are written to `outputs/tables/` and `outputs/figures/`.

## Repository layout

| Path | Contents |
|---|---|
| `src/` | Source acquisition, panel construction, validation, features, ranking, and evaluation |
| `data/processed/` | MSA panel, source manifest, and data dictionary |
| `outputs/tables/` | Candidate list, rankings, shortlists, and evaluation metrics |
| `outputs/figures/` | Figures generated from committed output tables |
| `docs/` | Data contract, source acquisition notes, and design proposal |
| `reports/` | Report index, verification script, and review figures |
| `tests/` | Data, leakage, and ranking checks |
| `presentation_assets/` | Static dashboard and chart-generation assets |
| `FINAL_AUDIT.md` | Verification evidence, exact metrics, and limitations |

## Limitations and next steps

- The evaluation contains one 2018–2021 window, which includes the COVID-19 disruption.
- OMB 2017 county assignments are applied retrospectively; this is not a historical boundary reconstruction.
- Industry-wide establishment counts do not show the performance of a specific restaurant chain.
- Suppressed post-2017 CBP cells are unknown, not zero.
- The model rankings are evidence for a shortlist, not a causal estimate or a guarantee of future performance.

See [REPORT.md](REPORT.md), [the design proposal](docs/revised_design_proposal.md), and [the audit](FINAL_AUDIT.md) for methods and verification details.

## Author

**Punit Kumar Gautam**, MS in Artificial Intelligence, Plaksha University. [LinkedIn](https://www.linkedin.com/in/punit-gautam-a24575251)
