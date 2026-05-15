# ETRI Lifelog 2026 — Sleep & Wellbeing Prediction

**ETRI Human Understanding AI Paper Challenge 2026 (ICTC Workshop)**  
Multimodal lifelog pipeline for predicting sleep quality, fatigue, and stress.

[![LB Score](https://img.shields.io/badge/LB%20Best-0.5946-blue)]()
[![Python](https://img.shields.io/badge/Python-3.11-green)]()
[![License](https://img.shields.io/badge/License-MIT-yellow)]()

---

## Overview

| Item | Detail |
|---|---|
| Host | ETRI (Electronics and Telecommunications Research Institute) |
| Metric | Log Loss (lower is better) |
| Targets | Q1, Q2, Q3, S1, S2, S3, S4 (7 binary classification tasks) |
| Data | Smartphone + smartwatch lifelog, 700 days total |
| Best LB | **0.5946** |

### Target Definitions

| Target | Description |
|---|---|
| Q1 | Subjective sleep quality immediately after waking up |
| Q2 | Physical fatigue just before sleep |
| Q3 | Stress level just before sleep |
| S1 | Adherence to total sleep time (TST) guideline |
| S2 | Adherence to sleep efficiency (SE) guideline |
| S3 | Adherence to sleep onset latency (SOL) guideline |
| S4 | Additional metric introduced in 2026 |

---

## Project Structure

```
etri-lifelog-2026/
├── README.md
├── .gitignore
├── requirements.txt
│
├── src/
│   ├── baseline.py          # Baseline pipeline (LB 0.5968)
│   └── enhanced.py          # Enhanced features: EMA + IQR + MAD + pct_change
│
├── notebooks/
│   └── eda_and_experiments.ipynb
│
├── submissions/
│   └── .gitkeep             # CSV files excluded via .gitignore
│
└── docs/
    └── experiment_log.md    # Experiment tracking
```

---

## Methodology

### 1. Date-Level Feature Engineering

Features extracted from 11 sensor sources, aggregated per subject per day:

- **mActivity** — Activity type ratios, time-segment activity patterns
- **wPedo** — Steps, calories, speed, running ratio
- **mScreenStatus** — Screen-on ratio, late-night screen usage
- **mLight / wLight** — Illuminance statistics (mean, std, IQR, MAD)
- **mACStatus** — Pre-sleep charging pattern
- **mGps** — Movement speed, displacement, location variance
- **mUsageStats** — Late-night / evening app usage duration
- **mWifi / mBle** — Unique device counts, RSSI statistics
- **mAmbience** — Music / speech / silence ratios

### 2. Sleep-Period Features (00:00–09:00)

Sensor readings during sleep hours:
- **wHr** — Heart rate statistics + spike count during sleep
- **wPedo** — Movement during sleep
- **mActivity** — Still ratio during sleep
- **mScreenStatus** — Screen usage during sleep
- **wLight** — Illuminance during sleep

### 3. Time-Series Features

| Feature | Description |
|---|---|
| Lag 1–2 | Previous 1–2 day values |
| Rolling Mean | 3 / 7 / 14-day moving average |
| EMA | Exponential moving average (span=7, 14) |
| pct_change | Day-over-day percentage change |
| Subject Z-score | Per-subject normalization |

### 4. Target Encoding

Past rolling mean (3 / 7 / 14 / 21 days) + lag1 for each target, computed with time-shifted windows to prevent leakage.

### 5. Model Ensemble

```
LightGBM + XGBoost + CatBoost
  ↓ Optuna hyperparameter tuning (100–150 trials per model per target)
  ↓ 8 random seeds × 5 folds ensemble
  ↓ Per-target optimal blend weights (0.05-step grid search)
```

---

## Experiment Log Summary

| Experiment | TOP_FEATURES | OOF | LB | Note |
|---|---|---|---|---|
| Baseline | 50 | 0.55780 | **0.5946** | Best LB |
| TOP_FEATURES=35 | 35 | 0.55166 | — | |
| TOP_FEATURES=40 | 40 | 0.55015 | 0.5971 | Better OOF, worse LB |
| TOP_FEATURES=45 | 45 | 0.55179 | — | |
| Subject-hole CV | 50 | 0.57962 | 0.6041 | ❌ Discarded |
| Enhanced Features | 50 | TBD | TBD | EMA + MAD + pct_change |

---

## Getting Started

```bash
# Install dependencies
pip install -r requirements.txt

# Download data (requires competition registration)
# https://epretx.etri.re.kr/dataDetail?lang=ko&id=459
# Place data under: data/ch2025_data_items/

# Run baseline
python src/baseline.py

# Run enhanced version
python src/enhanced.py
```

---

## Key Insights

1. **OOF ≠ LB**: OOF improvement does not guarantee LB improvement on this small dataset (450 train rows). Overfitting to CV is a real risk.
2. **Subject-hole CV is inappropriate**: Train and test share the same subjects — only dates differ. Time-based split CV is the correct choice.
3. **pct_change is effective**: Day-over-day change rate contributes meaningfully to sleep quality prediction.
4. **XGBoost dominates blending**: XGBoost receives the highest blend weights across most targets.
5. **Fewer features ≠ better LB**: Reducing TOP_FEATURES improved OOF but hurt LB — keep TOP_FEATURES=50.

---

## License

MIT License
