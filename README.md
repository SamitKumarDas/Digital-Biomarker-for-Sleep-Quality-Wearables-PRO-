
# 💤 Digital Biomarker for Sleep Quality (Wearables + PRO)

A reproducible pipeline to **develop and validate a digital sleep-quality biomarker** using wearable-derived signals and a **PRO** (PSQI-like proxy). The project demonstrates **reliability**, **validity** and **predictive modeling** aligned with clinical **COA/PRO** practices.

---

## ✨ Highlights

- **Reliability & Validity**: Test–retest (Pearson, **ICC(2,1)**), convergent validity (Spearman vs PRO), and known-groups validity (Welch t‑test, **Cohen’s d**).
- **Clinical usability**: Compliance/missingness summaries, evaluability flags, predictive modeling (LogReg + RandomForest), ROC AUC.
- **Reproducible pipeline**: Clear folder structure, pinned requirements, deterministic seed, and exported tables/plots to `outputs/`.
- **Documentation**: Notebook with didactic markdown & comments, plus `ANALYSIS_PLAN.md` and `DATA_DICTIONARY.md`.

---

## 🗂️ Repository Structure

```
.
├── data/                         # Synthetic CSVs created by the notebook (or place real data here)
├── outputs/                      # Exported tables & plots (created on run)
├── src/                          # (Optional) helper modules if you modularize
├── sleep_digital_biomarker.ipynb # Main, annotated notebook (run top→bottom)
├── ANALYSIS_PLAN.md              # Study plan & metrics
├── DATA_DICTIONARY.md            # Field definitions for nightly/weekly data
└── requirements.txt              # Minimal environment
```

---

## 🚀 Getting Started

### Option A — Local (Python 3.10+ recommended)
```bash
git clone <your-fork-url>.git
cd sleep_digital_biomarker_project_final3
python -m venv .venv && source .venv/bin/activate  # on Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook  # or: jupyter lab
# Open sleep_digital_biomarker.ipynb and Run All
```

### Option B — Google Colab (no setup)
1. Upload the repo (or ZIP) to your Drive **or** open the notebook directly in Colab.
2. In the first code cell, the notebook will auto-create `data/` and `outputs/`.
3. Run cells top→bottom.

> If you only have this notebook, drop it in Colab and run. It will **synthesize data** automatically and export results to `outputs/`.

---

## 🧪 What the Notebook Does

1. **Simulate** nightly wearable data for 120 subjects × 14 nights (or ingest real data if you provide files).
2. **Engineer weekly features** (Week 1 vs Week 2): sleep efficiency, awakenings, HRV, bedtime/waketime variability.
3. Build a **PSQI-like** PRO (0–21; higher=worse) to enable convergent and known-groups analyses.
4. **Reliability**: Pearson and **ICC(2,1)** test–retest between Week 1 and Week 2.
5. **Validity**: Spearman correlations with PRO; Welch t‑tests and Cohen’s d for known‑groups.
6. **Modeling**: Logistic Regression & Random Forest for **poor** (PSQI≥5) vs **good** sleepers; 5‑fold CV AUC + test AUC.
7. **Clinical usability**: Compliance, missingness, and evaluability flags.
8. **Exports**: CSVs + plots + a concise `outputs/summary.txt` for slides or reports.

---

## 📊 Key Exports (in `outputs/`)

- `reliability_results.csv` — Pearson & ICC(2,1) per endpoint  
- `validity_convergent.csv` — Spearman rho vs PSQI  
- `validity_known_groups.csv` — Group means, Welch p‑value, **Cohen’s d**  
- `clinical_usability.csv` — Nights recorded, compliance, evaluability flag  
- `model_permutation_importance.csv` — Global feature importance (RF)  
- `roc_curves.png`, `pdp_<feature>.png` — Plots for quick storytelling  
- `summary.txt` — One‑file digest to drop into a slide deck

---

## 🔄 Using Real Data (Swap In)

- Place your files under `data/` and point paths in the notebook (section **2) Data Ingestion**).  
- Expected nightly inputs include fields like:
  - `subject_id`, `night`, `time_in_bed_h`, `sleep_duration_h`, `awakenings`, `hrv_ms`, `bedtime_min`, `waketime_min`
- Weekly features are aggregated automatically. See **`DATA_DICTIONARY.md`** for full schema.

> Tip: If your PRO is true **PSQI**, replace the synthetic label creation cell with the real scores. Adjust thresholds (e.g., poor sleep at PSQI≥5/6/7) per protocol.

---

## 📐 Methods (at a glance)

- **Reliability**: Test–retest across Week 1 vs Week 2; **ICC(2,1)** (two‑way random, absolute agreement).  
- **Validity**:  
  - *Convergent*: Spearman correlation between digital endpoints and PRO.  
  - *Known‑groups*: Welch t‑tests + **Cohen’s d** effect size between good vs poor sleepers.  
- **Modeling**: Logistic Regression (interpretable baseline) & Random Forest (non‑linear), with 5‑fold CV AUC and a held‑out test AUC.  

See `ANALYSIS_PLAN.md` for targeted thresholds and reporting guidance.

---

## 🧰 Reproducibility

- Deterministic **RNG seed** set globally (`np.random.seed(42)`).
- All saves are routed to `outputs/`; folders created on the fly.
- Minimal, pinned dependencies in `requirements.txt`.

---

## 🗺️ Roadmap / Next Steps

- Swap synthetic PRO for real **PSQI/ePRO**; align cutoffs to literature or protocol.
- Add **calibration** (calibration curve, Brier score) and **decision curve** analysis.
- Formal **data quality checks** (min nights, plausible ranges, outlier rules).
- Extend XAI with **SHAP** (local + global) and clinician‑facing summaries.
- Package pipeline as a tiny library + CLI; add unit tests and CI.

---

## 📖 References (non‑exhaustive)
- McGraw KO, Wong SP (1996). “Forming inferences about some intraclass correlation coefficients.” *Psychological Methods*, 1(1), 30–46. (ICC(2,1) reference)
- Buysse DJ, et al. (1989). “The Pittsburgh Sleep Quality Index (PSQI).” *Psychiatry Research*, 28(2), 193–213.

> Replace or extend with study‑specific references when you use real datasets.

---
