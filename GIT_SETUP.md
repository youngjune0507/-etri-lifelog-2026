# GitHub Setup Guide

## Step 1 — Create repository on GitHub
1. Go to https://github.com/new
2. Repository name: `etri-lifelog-2026`
3. Description: `ETRI Human Understanding AI Paper Challenge 2026 — Multimodal lifelog sleep & wellbeing prediction`
4. Visibility: **Public**
5. **Do NOT** initialize with README (we'll push our own)
6. Click **Create repository**

---

## Step 2 — Set up local folder structure

Organize your files like this:

```
etri-lifelog-2026/
├── README.md
├── .gitignore
├── requirements.txt
├── src/
│   ├── baseline.py          ← original best code
│   └── enhanced.py          ← EMA + pct_change version
├── notebooks/
│   └── eda_and_experiments.ipynb
├── submissions/
│   └── .gitkeep
└── docs/
    └── experiment_log.md
```

---

## Step 3 — Initialize and push (run in terminal)

```bash
cd C:\Users\yeong\etri-lifelog-2026

git init
git add .
git commit -m "Initial commit: baseline LB 0.5946"
git branch -M main
git remote add origin https://github.com/[YOUR_GITHUB_ID]/etri-lifelog-2026.git
git push -u origin main
```

Replace `[YOUR_GITHUB_ID]` with your actual GitHub username.

---

## Step 4 — Commit after each experiment

```bash
git add src/enhanced.py docs/experiment_log.md
git commit -m "feat: add EMA/pct_change features"
git push
```

---

## Commit Message Convention

| Prefix | When to use |
|---|---|
| `feat:` | New feature or model added |
| `exp:` | Experiment result recorded |
| `fix:` | Bug fix |
| `docs:` | Documentation update |

### Examples
```
git commit -m "exp: TOP_FEATURES ablation 35/40/45, best OOF=0.55015"
git commit -m "feat: add EMA span=7/14 and pct_change to STEP5"
git commit -m "fix: XGBoost inf error from pct_change zero division"
git commit -m "exp: enhanced features LB=TBD, OOF=TBD"
```
