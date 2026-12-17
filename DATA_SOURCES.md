# Data Sources, Release Schedule, and Licensing Policy

This document specifies all market series used in the DF-AMEF evaluation so that researchers with commercial terminal access can reconstruct the exact input panel.

## 1. Primary Spot Benchmark Series (Battery-Grade Lithium Carbonate)

| Source | Ticker / Series ID | Specification | Unit | Assumed Release (CST) | License |
|---|---|---|---|---|---|
| **Lonzhong Information** | `SR155393027` | Battery-grade $\text{Li}_2\text{CO}_3$ ($\ge 99.5\%$), China delivered spot | CNY / tonne | 12:00 | Commercial (restricted) |
| **Wind Financial Terminal** | `Y0540244` | Battery-grade $\text{Li}_2\text{CO}_3$ ($\ge 99.5\%$), China delivered spot | CNY / tonne | 12:00 | Commercial (restricted) |

- **Development Window:** 26 November 2024 – 13 November 2025 (235 origins for 1–3 day rules; latest non-overlapping origin for 10-day rules is 4 November 2025, 228 origins maturing by 18 November 2025).
- **Test Window:** 19 November 2025 – 23 October 2026 (224 rolling origins, 672 short-horizon pairs, 1,568 longer-horizon pairs per source).
- **Missing Quotes:** Lonzhong did not publish on 16–17 July 2026 (carried forward from 15 July 2026; removing affected endpoints leaves benchmark rankings unchanged).

## 2. Exchange-Reported Futures-Market & Macro Variables

| Variable Group | Source | Fields Used | Assumed Release (CST) |
|---|---|---|---|
| **Futures Contract Sheet** | Guangzhou Futures Exchange (GFEX) | Daily settlement/close prices, volume, and open interest across listed lithium carbonate (`LC`) maturities | 15:00 |
| **Warehouse Receipts** | GFEX | Daily registered warehouse receipts and rolling changes | 16:30 |
| **Member Positions** | GFEX | Top-20 member long/short open interest and net position changes | 16:30 |
| **FX Rate** | China Foreign Exchange Trade System (CFETS) | Daily USD/CNY reference rate | 16:30 |

- **Forecast Cutoff:** All forecasts are generated at **17:00 CST** on trading day $t$.
- **Timestamp Caveat & Robustness:** Commercial archives do not preserve complete pre-17:00 receipt timestamps or historical revision snapshots; robustness to delayed availability is audited via 1-day release-lag stress tests in `results/supp_lag_robustness.csv`.

## 3. Cross-Commodity Generalization Benchmark (Industrial Silicon)

| Source | Commodity & Grade | Futures Market | Evaluation Window | Origins |
|---|---|---|---|---:|
| Commercial spot benchmark & GFEX | Industrial Silicon (Grade 441) | GFEX `SI` futures, receipts & top-20 positions | 2 January 2024 – 4 December 2026 | 708 |

- Industrial silicon is strictly isolated as an external generalization benchmark and never participates in DF-AMEF training, feature screening, or hyperparameter tuning.

## 4. Redistribution & Licensing Policy

Raw commercial spot quotations from Lonzhong Information and Wind, together with licensed historical enterprise market feeds, cannot be redistributed publicly due to data-vendor copyright and licensing agreements. Aggregated evaluation tables (`results/*.csv`) and the model architecture (`figures/`) are provided publicly here; complete model and benchmark source code will be open-sourced upon manuscript acceptance.
