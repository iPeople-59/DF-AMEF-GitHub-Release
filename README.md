# DF-AMEF: Dual-Track Adaptive Multi-Expert Framework for Lithium Carbonate Spot Price Forecasting

> **Code & Artifact Release Notice (Peer-Review Stage)**
> During peer review, this repository provides the **model architecture diagram**, **data-source documentation**, and **aggregated experimental result tables** supporting the manuscript.
> **The complete DF-AMEF source code, training pipelines for all external benchmark models, and deterministic single-thread verification scripts will be publicly released in this repository upon formal acceptance of the manuscript** (excluding commercially licensed / proprietary third-party data from Lonzhong Information and Wind).

---

## 1. Model Architecture

DF-AMEF decouples short-horizon spot-price point forecasting (**Days 1–3**) from longer-horizon six-band cumulative return probability forecasting (**Days 4–10**) under a causal **17:00 China Standard Time (CST)** cutoff:

![DF-AMEF Architecture](figures/framework.png)

*(High-resolution vector files are available in [`figures/framework.pdf`](figures/framework.pdf) and [`figures/framework.svg`](figures/framework.svg).)*

- **Stage 1 (Causal Alignment & Predictor Screening):** Aligns spot quotations, GFEX maturity-matched futures basis, term-structure slopes, warehouse receipts, top-20 member net positions, and CFETS USD/CNY exchange rates at 17:00 CST. Linear experts apply column-pivoted QR collinearity screening and 3-fold forward-chaining time-series cross-validation (`Forward-CV`), whereas tree experts (`HistGBDT`) retain the full predictor panel.
- **Stage 2 (Shared Expert Pool & Dual-Track Routing):** Combines linear and tree experts using exponentially weighted moving average of mean absolute errors (`EWMA-MAE`) computed strictly from realized outcomes. The short-horizon component applies a single volatility-scaled `tanh` bound to output daily spot forecasts; the longer-horizon component forms a volatility-bounded 3-expert base return.
- **Stage 3 (Volatility-Bounded Adjustments & Empirical Quantile Bound):** Applies horizon-specific term-structure residual adjustments and futures-divergence-gated pullback adjustments bounded by $1\sigma$ horizon volatility, followed by a data-adaptive 95% empirical quantile envelope estimated from eligible past returns.
- **Stage 4 (Asymmetric Residual Calibration):** Centers eligible standardized residuals by their exponentially weighted median and constructs a kernel–Gaussian residual mixture (`0.65 KDE + 0.35 Gaussian`) to produce mutually coherent probabilities across six ordered return bands ($\pm 5\%$ and $\pm 10\%$ horizon-end scenario thresholds).

---

## 2. Core Benchmark Results (224 Rolling Test Origins, Nov 2025 – Oct 2026)

| Benchmark Series | Short-Horizon MAPE (Days 1–3) | Closest External Model | Long-Horizon Joint RPS (Days 4–10) | Closest External Model |
|---|---:|---|---:|---|
| **Lonzhong (`SR155393027`)** | **2.6054%** ($p_{\text{Holm}}=0.0126$) | NGBoost (2.7471%) | **0.15172** ($p_{\text{Holm}}=0.1758$) | PID (0.16467) |
| **Wind (`Y0540244`)** | **2.9418%** ($p_{\text{Holm}}=0.0428$) | NGBoost (3.0352%) | **0.15625** ($p_{\text{Holm}}=0.0880$) | CQR-GBDT (0.16983) |
| **Industrial Silicon\* (Grade 441)** | 0.3337% (post hoc shrinkage: 0.2959%) | AR-GARCH-t (0.3235%) / RW (0.3247%) | **0.04198** | TV-ECM (0.04281) |

\* *Independent cross-commodity generalization benchmark (708 origins, Jan 2024 – Dec 2026); excluded from DF-AMEF core training, feature selection, and hyperparameter tuning.*

---

## 3. Repository Contents

```text
.
├── README.md                              # Project overview & post-acceptance release policy
├── DATA_SOURCES.md                        # Data dictionary, vendor tickers, release schedule & licensing
├── figures/
│   ├── framework.pdf                      # Vector architecture diagram (Fig. 1)
│   ├── framework.svg                      # Editable SVG architecture diagram
│   └── framework.png                      # High-resolution PNG preview
└── results/
    ├── summary.csv                        # Master summary metrics across LZ, Wind, and SI
    ├── table1_external_main.csv           # 14-model external benchmark comparison (MAPE, Joint RPS, Brier)
    ├── table1_horizons.csv                # Horizon-by-horizon loss breakdown (T+1..T+10)
    ├── table2_mechanism_ablation.csv      # Track decoupling, information layers & leave-one-out ablations
    ├── table3_si_boundary.csv             # Industrial silicon transfer & quote-stickiness boundary results
    ├── paired_blocks.csv                  # 20/40/60-origin fixed-weight circular block bootstrap paired tests
    ├── mcs_summary.csv                    # Model Confidence Set (MCS) & HLN-DM summary
    ├── parameter_audit_table.csv          # Pre-test development window & parameter selection audit
    ├── supp_eq25_decomp.csv               # Joint RPS directional vs. magnitude decomposition
    ├── supp_lag_robustness.csv            # 1-day release-lag stress tests & volatility regime splits
    ├── threshold_reliability.csv          # Four-threshold (±5%, ±10%) reliability calibration bins
    ├── fig6_progressive_stages.csv        # Progressive stage-by-stage construction metrics
    └── compute_benchmark.csv              # Single-thread CPU runtime & peak RSS benchmark
```

---

## 4. Planned Post-Acceptance Release

Upon formal acceptance of the manuscript, the following reproduction artifacts will be added to this repository:
- Complete DF-AMEF Python package (`core`, `forecast`, `verify`) and all 12 external comparator pipelines;
- Pinned environment specification (`requirements.txt`: Python 3.13.7, `numpy==2.3.4`, `pandas==2.3.3`, `scipy==1.16.2`, `scikit-learn==1.7.2`) and single-thread BLAS execution script;
- Automated causality verification suite (development truncation & post-June perturbation checks within $10^{-11}$) and SHA-256 integrity manifest.

Commercial spot price series from Lonzhong Information and Wind cannot be redistributed due to vendor licensing restrictions; see [`DATA_SOURCES.md`](DATA_SOURCES.md) for exact vendor tickers and acquisition details.
