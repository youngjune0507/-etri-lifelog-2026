# Experiment Log

## Default Configuration
- N_FOLDS: 5
- RANDOM_SEEDS: [42, 1234, 9999, 7, 314, 2025, 777, 555]
- CV strategy: Time-based split within subjects (make_folds_fs)

---

## Experiments

### [2026-05-15] Baseline
- TOP_FEATURES: 50
- LGBM_N_TRIALS: 100 / XGB_N_TRIALS: 100 / CAT_N_TRIALS: 30
- OOF: 0.55780
- **LB: 0.5946 ← Best record**
- Notes: First submission, reference point

---

### [2026-05-15] TOP_FEATURES Ablation

| TOP_FEATURES | Final Feature Count | OOF | LB |
|---|---|---|---|
| 35 | 124 | 0.55166 | — |
| **40** | **135** | **0.55015** | 0.5971 |
| 45 | 144 | 0.55179 | — |
| 50 (baseline) | 155 | 0.55780 | **0.5946** |

- Conclusion: OOF is best at 40 features, but LB is best at 50 — clear sign of OOF overfitting. Keep TOP_FEATURES=50.

---

### [2026-05-15] Subject-hole CV

- TOP_FEATURES: 50
- CV: Entire subjects held out per fold
- OOF: 0.57962
- LB: 0.6041
- **Conclusion: ❌ Discarded**
- Reason: Train and test share the same subjects (700 days total = 450 train + 250 test). Holding out entire subjects simulates a different problem than the actual test structure. Time-based CV is correct.

---

### [2026-05-15] Enhanced Features

- New features: EMA (span=7/14), pct_change, IQR, MAD
- Blend grid: refined to 0.05-step (from 0.1-step)
- TOP_FEATURES: 50
- OOF: TBD
- LB: TBD
- Feature importance check (Q1): 10 new features entered top 50 — pct1 series contributed 8, ema series 2. IQR did not enter top 50.

---

## Lessons Learned

1. OOF and LB do not always agree — especially dangerous with only 450 training rows.
2. Subject-hole CV is structurally wrong for this competition.
3. pct_change (day-over-day change rate) is the most useful new feature type.
4. XGBoost consistently receives the highest blend weight across targets.
5. Reducing TOP_FEATURES improves OOF but hurts LB — do not reduce below 50.
