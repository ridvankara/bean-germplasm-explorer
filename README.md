# bean-germplasm-explorer
> Variable Selection | Bayesian Inference | Cluster Analysis | Molecular Diversity

---

## Live Application

**[https://ridvankara.shinyapps.io/bean-app-v2/](https://ridvankara.shinyapps.io/bean-app-v2/)**

Interactive Shiny app with 5 modules:
- **Trait Predictor** — Real-time HSW and CYI prediction from morphological inputs (LASSO, R² = 0.937)
- **Germplasm Explorer** — Interactive filtering and visualization of 123 genotypes
- **Cluster Analysis** — Radar chart, boxplots, scatter by cluster
- **Model Summary** — LASSO / Elastic Net / Bayesian coefficient comparison
- **About** — Study overview and model equations

---

## Study Overview

| Item | Value |
|------|-------|
| Genotypes | 123 (*Phaseolus vulgaris* L.) |
| Traits | 14 morphological (12 predictors + 2 responses) |
| Markers | 474 ISSR+RAPD (96 genotypes) |
| HSW model R² | 0.937 (LASSO), 0.939 (Bayesian) |
| CYI model R² | 0.403 (LASSO) |
| Clusters | 4 (mclust VEI, BIC = -1194.79) |
| Mantel r | 0.126 (p = 0.024) |
