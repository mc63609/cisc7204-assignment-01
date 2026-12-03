# CISC7204 Assignment 01 — Preliminary Project Proposal

**Air Pollution and Influenza-Associated Hospitalisation in Hong Kong: A Monthly Time-Series Analysis with Age-Stratified Effects**

CHEN JUNYANG (MC636096) · CISC7204 *Data Science and Data Visualization* · University of Macau · October 2026

---

## The question

> Does ambient air pollution in Hong Kong — measured by the Air Quality Health Index (AQHI) — associate with influenza-associated hospital admission rates, and does the strength of that association differ across the six age groups (0–5, 6–11, 12–17, 18–49, 50–64, 65+)?

The interesting part is not "is there a correlation" but "is the correlation an artefact of season". Hong Kong's pollution and its influenza admissions both peak in winter, so a raw positive correlation is expected and uninformative. The proposal is therefore built around separating that seasonal confound from any genuine pollution signal.

## What is in this repository

| Path | What it is |
|---|---|
| `proposal/CISC7204-Assgn01-MC636096-PreliminaryProjectProposal.docx` | The submitted proposal (6 sections, 4 tables, 3-panel figure) |
| `notebook/CISC7204-Assgn01-MC636096-VerificationNotebook.ipynb` | Executed verification notebook — every number in the figure is computed here from the raw government files |
| `figures/fig3_research_question.png` | The 3-panel visualisation submitted with the proposal, produced by the notebook |
| `data/processed/analysis_monthly.csv` | The aligned monthly analysis table (outcome rates + mean AQHI) written by the notebook |

## The proposal

| Section | Content |
|---|---|
| 1. Project topic name | Question, region (Hong Kong) and domain (environmental health), and why the question matters |
| 2. Purpose | Outcomes, skills (pandas, seaborn decomposition, statsmodels) and knowledge (seasonal confounding, ecological fallacy, Poisson/negative-binomial rates, distributed lags) |
| 3. Tasks, steps and deliverables | Six phases mapped to course modules, two open datasets, and the analysis design |
| 4. Criteria for success | Deliverable characteristics, a rubric, and the final interactive dashboard |
| 5. Limitations | A limitations-and-mitigation matrix |
| 6. Visualisation of the research question | The 3-panel figure |

**Data — both official, open, no API key**

| Role | Dataset | Granularity |
|---|---|---|
| Outcome | CHP *Flu Express* — influenza hospital admission **rates** per 10,000 population | Weekly, 6 age groups |
| Exposure | EPD *Air Quality Health Index* — 18 monitoring stations | Hourly, per station |

## What the verification notebook does

1. **Outcome** — downloads `chp.gov.hk/files/misc/flux_data.csv`, checks completeness of the six `Adm_*` columns, aggregates surveillance weeks to calendar months.
2. **Exposure** — downloads one AQHI CSV per month (the archive starts in 2014), locates the real header row behind six lines of notes, and averages across all stations and hours.
3. **Alignment** — joins the two series on `year × month`, keeping only months present in both.
4. **Analysis** — Pearson correlation per age group, repeated at lags of 0–4 months.
5. **Visualisation** — three panels: (A) seasonal profile by age group, (B) the pollution–admission association per age group with confidence intervals, (C) the lag structure.

The notebook is deliberately explicit that these are **unadjusted** correlations. Their job is to prove the pipeline works end to end, that the two datasets align, and that the age dimension is informative enough to justify the full model. The full project adds harmonic seasonal terms, temperature, viral strain and distributed lags before any association is interpreted.

## Reproducing it

```bash
pip install pandas numpy matplotlib jupyter
jupyter notebook notebook/CISC7204-Assgn01-MC636096-VerificationNotebook.ipynb
```

Run the cells from the repository root. The notebook needs an internet connection: it pulls the live Flu Express CSV and roughly 144 monthly AQHI files (a few minutes). Outputs are written to `data/processed/` and `figures/`.

> The EPD server serves an incomplete TLS certificate chain, so the notebook disables certificate verification for these two public government endpoints. That is a server configuration quirk, noted in the notebook itself, not a data issue.

> **Note on live data.** The notebook downloads the *current* archives, which now extend further than they did at submission, so re-running shifts each correlation by a few hundredths. `figures/visualization-of-research-result.png` is the exact version submitted with the proposal; `figures/fig3_research_question.png` is the one produced by the latest run, kept so the difference is visible rather than hidden.

## Status

Submitted for CISC7204 Assignment 01 (individual work). The proposal is a plan: the pipeline above is a working pilot, not the finished analysis.
