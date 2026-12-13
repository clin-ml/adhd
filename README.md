# School-Age ADHD Comorbid Disruptive Behavior Disorders (DBD) Risk Stratification Portal

Interactive academic companion portal for:

> **Risk stratification for comorbid disruptive behavior disorders in school-age children with ADHD: Development and temporal validation of a prediction model in a Chinese clinical cohort**  
> *Department of Child Healthcare / Developmental–Behavioral Pediatrics, Kunming Children's Hospital, Yunnan, China*

## Live Companion Portal

- **Study Overview**: `https://clin-ml.github.io/adhd/`
- **Interactive Model Evaluation Workbench (9 tabs + 4 main manuscript figures)**: `https://clin-ml.github.io/adhd/eval/`
- **Online Risk Calculator (LR14 Primary Firth Model + 4-Model Consensus)**: `https://clin-ml.github.io/adhd/predict/`

## Key Highlights

- **Primary Cohort**: 2,374 unique school-age children with confirmed ADHD completing the standardized 11-scale battery within 30 days (97.9% same-day), split chronologically into development (*n* = 1,412; 262 ADHD+DBD [18.6%]; July 2021–June 2023) and temporal validation (*n* = 962; 128 ADHD+DBD [13.3%]; July 2023–June 2024), plus a separate post-truncation coding-surveillance cohort (*n* = 1,190; July 2024–March 2025).
- **Locked Primary Model (`LR14`)**: 14-variable Firth penalized logistic regression combining demographics, parent-reported executive function (BRIEF), functional impairment (WFIRS-P), interpersonal traits (APSD), caregiver stress (PSI-SF), and daily routine (QCD) — **excluding** all core ADHD symptom subscales (SNAP-IV / Conners) and DBD symptom checklists.
- **Temporal Validation Performance**: AUROC **0.752** (95% CI 0.706–0.799), Davis–Goadrich AUPRC **0.335** (vs 0.133 prevalence), sensitivity **69.5%**, specificity **71.0%**, NPV **93.8%** at locked Youden threshold `0.1924`; monotonic tertile risk stratification (**4.6% → 9.1% → 27.3%**, *P* = 5.8 × 10⁻¹⁸).
- **Zero-Backend Privacy & Exact Client-Side Inference**: 100% static HTML5 + vanilla JavaScript + self-hosted Apache ECharts v5. All risk calculations execute locally in the browser using exported Firth regression weights—no patient inputs leave the user's device, and no individual-level patient records are hosted in this repository.

## Local Preview

```bash
python3 -m http.server 18080 --bind 127.0.0.1
# Open http://127.0.0.1:18080/
```

## Academic Notice & Disclaimer

This portal is intended strictly for medical research, methodological transparency, and academic peer review. Because temporal validation demonstrated systematic absolute risk overestimation (calibration slope 0.73; CITL −0.46), `LR14` supports clinical triage prioritization rather than standalone diagnosis or uncalibrated probability estimation, pending prospective multicenter external validation.

## Contact

For academic inquiries or replication requests, contact: `chenjiyu1994@hotmail.com`.
