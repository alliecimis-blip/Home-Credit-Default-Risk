# Home-Credit-Default-Risk
git init
git add index.html
git commit -m "Add Home Credit default risk prediction site"
git branch -M main
git remote add origin https://github.com/<your-username>/<your-repo-name>.git
git push -u origin main
pipeline_py = """"""Home Credit Default Risk — Leak-Free Origination Scoring Pipeline (ISOM 835)."""
mkdir -p home-credit-default-risk-isom835/notebooks home-credit-default-risk-isom835/docs home-credit-default-risk-isom835/images
cd home-credit-default-risk-isom835

cat << 'EOF' > index.html
<!DOCTYPE html>
<html lang="en" data-theme="light">
<head>
<meta http-equiv="Content-Type" content="text/html; charset=UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Home Credit Default Risk Prediction · ISOM 835</title>
<style>
  :root { --primary: #0f4c81; --accent: #2ee6c5; --bg: #f6f8fa; --card: #ffffff; --text: #1f2937; --muted: #5b6573; --border: #e5e9ef; --radius: 12px; }
  [data-theme="dark"] { --primary: #7cc4ff; --accent: #2ee6c5; --bg: #0b0f17; --card: #131926; --text: #e6edf3; --muted: #9aa6b5; --border: #22304a; }
  * { margin: 0; padding: 0; box-sizing: border-box; }
  body { font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif; background: var(--bg); color: var(--text); line-height: 1.65; }
  nav { position: sticky; top: 0; z-index: 10; background: var(--card); border-bottom: 1px solid var(--border); }
  .nav { max-width: 1000px; margin: 0 auto; padding: 0.8rem 1.25rem; display: flex; justify-content: space-between; align-items: center; gap: 1rem; flex-wrap: wrap; }
  .brand { font-weight: 700; color: var(--primary); }
  .links { display: flex; gap: 1rem; flex-wrap: wrap; list-style: none; }
  .links a { text-decoration: none; color: var(--muted); font-size: 0.92rem; } .links a:hover { color: var(--primary); }
  .toggle { background: none; border: 1px solid var(--border); color: var(--text); border-radius: 999px; padding: 0.3rem 0.8rem; cursor: pointer; font-size: 0.85rem; }
  header { background: linear-gradient(135deg, var(--primary), #082f52); color: #fff; padding: 4.5rem 1.25rem 4rem; text-align: center; }
  header h1 { font-size: clamp(1.8rem, 5vw, 2.8rem); margin-bottom: 0.6rem; }
  header .sub { opacity: 0.9; max-width: 720px; margin: 0 auto 1.4rem; }
  .kicker { font-family: ui-monospace, SFMono-Regular, Menlo, monospace; font-size: 0.72rem; letter-spacing: 2px; text-transform: uppercase; opacity: 0.85; margin-bottom: 0.8rem; }
  .btn { display: inline-block; padding: 0.7rem 1.3rem; border-radius: 999px; text-decoration: none; font-weight: 600; margin: 0.25rem; }
  .btn.p { background: var(--accent); color: #062a24; } .btn.s { border: 1px solid rgba(255,255,255,0.6); color: #fff; }
  main { max-width: 1000px; margin: -2rem auto 3rem; padding: 0 1.25rem; }
  section.card { background: var(--card); border: 1px solid var(--border); border-radius: var(--radius); padding: 1.8rem; margin-bottom: 1.4rem; }
  section.card h2 { color: var(--primary); font-size: 1.3rem; margin-bottom: 0.6rem; }
  section.card .beat { font-family: ui-monospace, SFMono-Regular, Menlo, monospace; font-size: 0.7rem; letter-spacing: 2px; text-transform: uppercase; color: var(--muted); margin-bottom: 0.4rem; }
  p, li { color: var(--text); } ul { padding-left: 1.3rem; margin: 0.6rem 0; }
  .facts { display: grid; grid-template-columns: repeat(auto-fit, minmax(160px, 1fr)); gap: 0.8rem; margin-top: 1rem; }
  .fact { background: var(--bg); border: 1px solid var(--border); border-radius: 10px; padding: 0.9rem; }
  .fact b { display: block; font-size: 1.4rem; color: var(--primary); }
  .fact span { font-size: 0.8rem; color: var(--muted); }
  figure { margin: 1.2rem 0; } figure img { width: 100%; border-radius: 10px; border: 1px solid var(--border); }
  figcaption { font-size: 0.85rem; color: var(--muted); margin-top: 0.4rem; }
  .callout { border: 1px solid var(--border); border-left: 4px solid var(--primary); border-radius: 10px; padding: 1.1rem 1.3rem; margin: 1.2rem 0; background: var(--bg); }
  .case-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(260px, 1fr)); gap: 1rem; margin: 1rem 0; }
  .case-box { background: var(--bg); border: 1px solid var(--border); border-radius: 10px; padding: 1rem; }
  .case-box h3 { font-size: 1rem; color: var(--primary); margin-bottom: 0.35rem; }
  table { width: 100%; border-collapse: collapse; margin: 1rem 0; font-size: 0.92rem; }
  th, td { text-align: left; padding: 0.55rem 0.6rem; border-bottom: 1px solid var(--border); } th { color: var(--muted); font-weight: 600; }
  .badge { display: inline-block; padding: 0.15rem 0.5rem; border-radius: 6px; font-size: 0.78rem; font-weight: 600; background: rgba(15, 76, 129, 0.12); color: var(--primary); margin-bottom: 0.35rem; }
  footer { text-align: center; color: var(--muted); font-size: 0.85rem; padding: 2rem 1.25rem; }
  @media print { nav, .toggle, .btn { display: none; } header { background: none; color: var(--text); padding: 1rem 0; } section.card { border: none; page-break-inside: avoid; } }
</style>
</head>
<body>
<nav><div class="nav">
  <div class="brand">ISOM 835 · Prediction Story</div>
  <ul class="links">
    <li><a href="#question">Question</a></li>
    <li><a href="#data">Data</a></li>
    <li><a href="#model">Model</a></li>
    <li><a href="#decision">Decision</a></li>
    <li><a href="#trust">Trust</a></li>
  </ul>
  <button class="toggle" id="toggle" aria-label="Toggle dark mode">Dark</button>
</div></nav>

<header>
  <div class="kicker">Home Credit Default Risk · Fall 2026</div>
  <h1>Which loan applicants will experience payment difficulties at origination?</h1>
  <p class="sub">Calibrated LightGBM probabilities triage loan intake into straight-through approval, manual verification, or decline—lifting ROC AUC from 0.5000 to 0.7712.</p>
  <a class="btn p" href="notebooks/home_credit_pipeline.py">Open the pipeline code</a>
  <a class="btn s" href="#model">Model &amp; calibration</a>
  <a class="btn s" href="docs/Home%20Credit%20Default%20Risk%20—%20Eight-Minute%20Story%20Deck%20(1).pdf">Story deck (PDF)</a>
</header>

<main>
  <section class="card" id="summary">
    <div class="beat">Executive summary</div>
    <h2>Calibrated LightGBM lifts ROC AUC to 0.7712 and sets a top-15% review cutoff at PD &ge; 0.1491</h2>
    <p>We ranked and calibrated 12-month payment difficulty risk (<code>TARGET = 1</code>) across 307,511 individual loan applications at intake using a leak-free, isotonic-calibrated LightGBM pipeline trained on 119 origination features. On a stratified 20% held-out validation set (61,503 applications), the tuned model improved ROC AUC from 0.5000 (base-rate baseline) and 0.7483 (Logistic Regression) to <strong>0.7712</strong> while achieving a <strong>0.0669 Brier score</strong> and <strong>0.2419 Log Loss</strong>. Applying an operational top-15% risk alert cutoff at <strong>PD &ge; 0.1491</strong> separates high-risk applications (such as 70.69% PD) for review or decline from low-risk approvals (0.41% PD), while routing borderline near-base-rate cases (8.07% PD) to manual verification.</p>
    <div class="facts">
      <div class="fact"><b>307,511</b><span>loan applications (8.0729% default rate)</span></div>
      <div class="fact"><b>0.7712</b><span>held-out ROC AUC vs. 0.5000 baseline</span></div>
      <div class="fact"><b>0.1491</b><span>operational PD cutoff (top 15% alert budget)</span></div>
      <div class="fact"><b>0.0669</b><span>calibrated Brier score (0.2419 Log Loss)</span></div>
    </div>
  </section>

  <section class="card" id="question">
    <div class="beat">Beat 1</div>
    <h2>The question</h2>
    <p><strong>Unit:</strong> One individual loan application (<code>SK_ID_CURR</code>) at origination intake. <strong>Target:</strong> Payment difficulties / late payment (<code>TARGET = 1</code>, 24,825 positives or 8.0729%) vs. all other cases (<code>TARGET = 0</code>, 282,686 negatives or 91.9271%). <strong>Horizon:</strong> 12-month post-origination performance window. <strong>Decision:</strong> Origination underwriting triage—separating straight-through approvals, manual income/debt verification, and high-risk declines—owned by the Credit Risk Modeling &amp; Underwriting Analytics Team. Today, treating applicants near the portfolio average or relying on uncalibrated scores blurs thin-file and high-burden risk.</p>
    <p><strong>Baseline to beat:</strong> Naive base-rate predictor assigning every applicant the 8.0729% training default rate &rarr; <strong>0.5000 ROC AUC</strong>, 0.0807 PR AUC, 0.2805 Log Loss, and 0.0742 Brier Score.</p>
  </section>

  <section class="card" id="data">
    <div class="beat">Beat 2</div>
    <h2>Honest data</h2>
    <p><strong>Source &amp; split:</strong> Home Credit Default Risk <code>application_train.csv</code> containing <strong>307,511 rows</strong> and <strong>122 raw columns</strong>. Because no single timestamp defines a future cutoff across all loans, we applied a stratified 80/20 split <em>before</em> any imputation, scaling, or encoding: <strong>246,008 training rows</strong> (8.0729% base rate) and <strong>61,503 held-out validation rows</strong> (8.0728% base rate). Inside a stateless domain cleaner, we replaced the pensioner sentinel anomaly <code>DAYS_EMPLOYED == 365243</code> with <code>NaN</code> and engineered four intake ratios: <code>CREDIT_INCOME_RATIO</code>, <code>ANNUITY_INCOME_RATIO</code>, <code>PAYMENT_RATE</code>, and <code>DAYS_EMPLOYED_RATIO</code>.</p>
    <p><strong>Leakage check:</strong> Excluded <code>SK_ID_CURR</code> (row identifier) and <code>FLAG_DOCUMENT_2</code> (administrative/post-intake flag) prior to modeling, leaving <strong>119 features</strong> in the pipeline.</p>
    <table>
      <thead><tr><th>Dataset Stage</th><th>Row Count</th><th>Target Base Rate</th><th>Key Guardrail</th></tr></thead>
      <tbody>
        <tr><td>Full Training Table</td><td>307,511 rows (122 cols)</td><td>8.0729% (24,825 pos / 282,686 neg)</td><td>Loaded from local input or competition download</td></tr>
        <tr><td>Train Split (80%)</td><td>246,008 rows</td><td>8.0729%</td><td>Stratified split prior to imputation, scaling, or tuning</td></tr>
        <tr><td>Held-Out Set (20%)</td><td>61,503 rows</td><td>8.0728%</td><td>Untouched holdout used for model and calibration evaluation</td></tr>
      </tbody>
    </table>
    <div class="callout">
      <strong>Signal Summary:</strong> External credit bureau scores (<code>EXT_SOURCE_1</code>, <code>EXT_SOURCE_2</code>, <code>EXT_SOURCE_3</code>), employment tenure (<code>DAYS_EMPLOYED</code>), and payment-to-credit burden (<code>PAYMENT_RATE</code>) provide the strongest separation between repayment and default cohorts.
    </div>
  </section>

  <section class="card" id="model">
    <div class="beat">Beat 3</div>
    <h2>A validated model</h2>
    <p><strong>Pipeline &amp; tuning:</strong> All preprocessing was encapsulated inside leak-free scikit-learn <code>Pipeline</code> and <code>ColumnTransformer</code> blocks. Logistic Regression used median imputation + standard scaling for numeric features and most-frequent imputation + one-hot encoding for categoricals. Our tuned <strong>LightGBM</strong> pipeline used ordinal categorical encoding and native missingness handling, tuned via 12-iteration <code>RandomizedSearchCV</code> across <strong>5 stratified folds</strong> (60 fits total, matching the stratified origination split). Optimal parameters (<code>num_leaves=63</code>, <code>min_child_samples=150</code>, <code>learning_rate=0.02</code>, <code>colsample_bytree=0.6</code>) achieved <strong>0.7659</strong> 5-fold CV ROC AUC and <strong>0.7704</strong> held-out ROC AUC (+0.2704 over naive, +0.0221 over Logistic Regression), reaching <strong>0.7712</strong> after 5-fold isotonic <code>CalibratedClassifierCV</code>.</p>
    <table>
      <thead><tr><th>Model</th><th>Held-Out ROC AUC</th><th>PR AUC</th><th>Log Loss</th><th>Brier Score</th><th>Notes</th></tr></thead>
      <tbody>
        <tr><td>1. Naive Baseline (Base Rate)</td><td>0.5000</td><td>0.0807</td><td>0.2805</td><td>0.0742</td><td>Constant 8.0729% training base rate</td></tr>
        <tr><td>2. First Model (Logistic Regression)</td><td>0.7483</td><td>0.2282</td><td>0.2492</td><td>0.0685</td><td>Scaled + one-hot linear pipeline</td></tr>
        <tr><td>3. Tuned Model (LightGBM)</td><td>0.7704</td><td>0.2620</td><td>0.2423</td><td>0.0669</td><td>5-fold StratifiedKFold RandomizedSearchCV</td></tr>
        <tr><td><strong>4. Calibrated LightGBM (Isotonic)</strong></td><td><strong>0.7712</strong></td><td><strong>0.2620</strong></td><td><strong>0.2419</strong></td><td><strong>0.0669</strong></td><td>Selected probability stream for risk cutoffs</td></tr>
      </tbody>
    </table>
    <div class="callout">
      <strong>Calibration Reliability:</strong> Across decile bins up to ~0.30 default fraction on the held-out set, both uncalibrated and isotonic-calibrated LightGBM track closely along the 45&deg; diagonal. Isotonic calibration preserves the <strong>0.0669 Brier Score</strong>, lowers Log Loss from 0.2423 to <strong>0.2419</strong>, and lifts ROC AUC to <strong>0.7712</strong>.
    </div>
  </section>

  <section class="card" id="decision">
    <div class="beat">Beat 4</div>
    <h2>The decision, with a number</h2>
    <p><strong>Operational Rule:</strong> Use calibrated default probability <strong>PD &ge; 0.1491</strong> (the top-15% risk tier, flagging ~9,225 of 61,503 validation applications) as the initial underwriting review threshold, paired with a manual-review band around the ~8.1% base rate and targeted product/regional guardrails.</p>
    <table>
      <thead><tr><th>Decision Band / Slice</th><th>Operational Action</th><th>Risk Rationale</th></tr></thead>
      <tbody>
        <tr><td><strong>PD &ge; 0.1491</strong> (Top ~15% Risk)</td><td>Flag for underwriting review, tightened terms, or decline</td><td>Concentrates highest-risk applicants while holding overall alert volume to a 15% budget</td></tr>
        <tr><td><strong>Borderline (~0.06 – 0.1491)</strong></td><td>Route near-base-rate cases (~8.1%) for income/DTI verification</td><td>Prevents automated errors where positive and negative signals offset</td></tr>
        <tr><td><strong>Revolving &amp; Region 3 Guardrail</strong></td><td>Audit separate revolving threshold and Tier-3 false alarms</td><td>Addresses 78.48% revolving FNR and 21.11% Region 3 FPR before full automation</td></tr>
      </tbody>
    </table>
    <table>
      <thead><tr><th>Business Slice</th><th>Segment</th><th>Count</th><th>Base Default Rate</th><th>ROC AUC</th><th>FNR (Missed Defaults)</th><th>FPR (False Alarms)</th></tr></thead>
      <tbody>
        <tr><td>Contract Type</td><td>Cash loans</td><td>55,672</td><td>8.35%</td><td>0.7715</td><td>52.14%</td><td>12.99%</td></tr>
        <tr><td>Contract Type</td><td><strong>Revolving loans (Worst FNR)</strong></td><td>5,831</td><td>5.42%</td><td>0.7497</td><td><strong>78.48%</strong></td><td>5.49%</td></tr>
        <tr><td>Regional Tier</td><td>Region Rating 1</td><td>6,442</td><td>4.70%</td><td>0.7857</td><td>75.25%</td><td>4.66%</td></tr>
        <tr><td>Regional Tier</td><td>Region Rating 2</td><td>45,353</td><td>7.92%</td><td>0.7654</td><td>55.73%</td><td>11.55%</td></tr>
        <tr><td>Regional Tier</td><td><strong>Region Rating 3 (Worst FPR)</strong></td><td>9,708</td><td>11.00%</td><td>0.7626</td><td>41.29%</td><td><strong>21.11%</strong></td></tr>
        <tr><td>Loan Size</td><td>Q1: Small</td><td>15,704</td><td>7.13%</td><td>0.7692</td><td>57.73%</td><td>10.13%</td></tr>
        <tr><td>Loan Size</td><td>Q2: Medium</td><td>15,071</td><td>9.45%</td><td>0.7727</td><td>44.94%</td><td>17.56%</td></tr>
        <tr><td>Loan Size</td><td>Q3: Large</td><td>15,685</td><td>9.47%</td><td>0.7681</td><td>49.70%</td><td>15.01%</td></tr>
        <tr><td>Loan Size</td><td>Q4: Jumbo</td><td>15,043</td><td>6.23%</td><td>0.7567</td><td>69.16%</td><td>6.58%</td></tr>
      </tbody>
    </table>
  </section>

  <section class="card" id="trust">
    <div class="beat">Beat 5</div>
    <h2>The trust story</h2>
    <p><strong>Why it says that (SHAP Local Cases vs. -2.817 Base Log-Odds / ~8.1% Base Rate):</strong></p>
    <div class="case-grid">
      <div class="case-box">
        <span class="badge">Case 1 · Confident Positive</span>
        <h3>SK_ID_CURR=250277 · Pred PD: 70.69% (Actual: 1)</h3>
        <p>Low <code>EXT_SOURCE_3</code> (0.056, +1.40) and <code>EXT_SOURCE_2</code> (0.046, +0.99), missing <code>EXT_SOURCE_1</code> (+0.17), and high <code>PAYMENT_RATE</code> (+0.17) push risk &gt;8&times; above baseline &rarr; decline or require risk mitigation.</p>
      </div>
      <div class="case-box">
        <span class="badge">Case 2 · Confident Negative</span>
        <h3>SK_ID_CURR=172286 · Pred PD: 0.41% (Actual: 0)</h3>
        <p>Strong external bureau scores (<code>EXT_SOURCE_2 = 0.76</code> [-0.51], <code>EXT_SOURCE_3 = 0.738</code> [-0.47], <code>EXT_SOURCE_1 = 0.765</code> [-0.20]) and long employment (<code>DAYS_EMPLOYED = -14375</code> [-0.36]) drive near-zero risk &rarr; standard approval.</p>
      </div>
      <div class="case-box">
        <span class="badge">Case 3 · Borderline Case</span>
        <h3>SK_ID_CURR=224183 · Pred PD: 8.07% (Actual: 0)</h3>
        <p>Sits right on the ~8.1% base rate as weak <code>EXT_SOURCE_1</code> (0.202, +0.35) and shorter tenure (<code>DAYS_EMPLOYED = -411</code>, +0.12) offset solid <code>EXT_SOURCE_2</code> (0.602, -0.13) and newer vehicle age (<code>OWN_CAR_AGE = 0</code>, -0.23) &rarr; route to manual review.</p>
      </div>
    </div>
    <ul>
      <li><strong>How sure it is:</strong> Isotonic calibration aligns decile predicted probabilities with observed default fractions (0.0669 Brier, 0.2419 Log Loss), while borderline cases around ~8.1% are escalated to human underwriters.</li>
      <li><strong>Where it fails:</strong> <strong>Revolving loans</strong> miss 78.48% of defaults (<code>FNR = 0.7848</code> vs. 0.5214 on Cash loans) because revolving lines have a lower base default rate (5.42%) and post-origination utilization dynamics absent from static intake fields. <strong>Region Rating 3</strong> generates the highest false-alarm rate (<code>FPR = 0.2111</code>) alongside an 11.00% base default rate.</li>
      <li><strong>After launch &amp; fairness governance:</strong> Monitor score PSI, calibration drift, and slice FNR/FPR monthly; retrain on bureau drift or macroeconomic shifts. Audit disparate impact, selection rate, and equal opportunity across protected/proxy attributes (<code>CODE_GENDER</code>, <code>DAYS_BIRTH</code>, <code>REGION_RATING_CLIENT</code>) for ECOA / Fair Lending compliance.</li>
    </ul>
    <p><strong>Model card (v1.0-origination):</strong> <em>Owner &amp; intended use:</em> Credit Risk Modeling &amp; Underwriting Analytics Team; origination triage for <code>TARGET = 1</code> only (not post-origination collections or standalone automated adverse action) &middot; <em>Training data:</em> <code>application_train.csv</code> (307,511 rows, stratified 80/20 split, 119 features, 5-fold stratified tuning + isotonic calibration) &middot; <em>Metrics by slice:</em> 0.7712 overall ROC AUC; weakest on Revolving loans (78.48% FNR) and Region 3 (21.11% FPR) &middot; <em>Known failure modes:</em> Missing <code>EXT_SOURCE_1/2/3</code>, unmeasured revolving utilization, and macro shifts &middot; <em>Review date:</em> Fall 2026.</p>
  </section>

  <section class="card" id="ack">
    <div class="beat">Acknowledgments</div>
    <h2>Tools, data, and AI assistance</h2>
    <p><strong>Data &amp; libraries:</strong> Kaggle <em>Home Credit Default Risk</em> dataset (<code>application_train.csv</code>); Python 3 with <code>pandas</code>, <code>NumPy</code>, <code>scikit-learn</code>, <code>LightGBM</code>, <code>SHAP</code>, and <code>Matplotlib</code>. <strong>AI assistance &amp; verification:</strong> Gemini assisted with pipeline structuring, hyperparameter search, calibration evaluation, SHAP case summaries, and HTML project template formatting; all splits, leakage exclusions, baseline metrics, and slice rates were verified against executed notebook results.</p>
  </section>
</main>

<footer>Built for ISOM 835: Predictive Analytics &amp; Machine Learning &middot; Suffolk University &middot; Alessandra Cimis</footer>

<script>
  const btn = document.getElementById('toggle'), root = document.documentElement;
  const saved = localStorage.getItem('theme'); if (saved) root.setAttribute('data-theme', saved);
  btn.textContent = root.getAttribute('data-theme') === 'dark' ? 'Light' : 'Dark';
  btn.addEventListener('click', () => { const t = root.getAttribute('data-theme') === 'dark' ? 'light' : 'dark'; root.setAttribute('data-theme', t); localStorage.setItem('theme', t); btn.textContent = t === 'dark' ? 'Light' : 'Dark'; });
</script>
</body>
</html>
EOF

cat << 'EOF' > README.md
# Home Credit Default Risk — Origination Triage (ISOM 835)

**Author:** Alessandra Cimis · Suffolk University · Fall 2026

## Headline Held-Out Results (61,503 Applications)
- Naive Baseline (8.0729% Base Rate): ROC AUC `0.5000` | PR AUC `0.0807` | Log Loss `0.2805` | Brier `0.0742`
- First Model (Logistic Regression): ROC AUC `0.7483` | PR AUC `0.2282` | Log Loss `0.2492` | Brier `0.0685`
- Tuned Model (LightGBM): ROC AUC `0.7704` | PR AUC `0.2620` | Log Loss `0.2423` | Brier `0.0669`
- Calibrated LightGBM (Isotonic): ROC AUC `0.7712` | PR AUC `0.2620` | Log Loss `0.2419` | Brier `0.0669`
EOF

cat << 'EOF' > notebooks/home_credit_pipeline.py
from pathlib import Path
import warnings
warnings.filterwarnings("ignore", category=UserWarning)

import kagglehub
import numpy as np
import pandas as pd
from lightgbm import LGBMClassifier
from sklearn.base import BaseEstimator, TransformerMixin
from sklearn.calibration import CalibratedClassifierCV
from sklearn.compose import ColumnTransformer
from sklearn.metrics import brier_score_loss, roc_auc_score
from sklearn.model_selection import RandomizedSearchCV, StratifiedKFold, train_test_split
from sklearn.pipeline import Pipeline
from sklearn.preprocessing import OrdinalEncoder


def load_home_credit_table(filename: str = "application_train.csv") -> pd.DataFrame:
    kaggle_input_dir = Path("/kaggle/input")
    if kaggle_input_dir.exists():
        local_matches = list(kaggle_input_dir.rglob(filename))
        if local_matches:
            return pd.read_csv(local_matches[0])
    dataset_path = Path(kagglehub.competition_download("home-credit-default-risk"))
    direct_path = dataset_path / filename
    if direct_path.exists():
        return pd.read_csv(direct_path)
    matches = list(dataset_path.rglob(filename))
    if not matches:
        raise FileNotFoundError(f"{filename} not found under {kaggle_input_dir} or {dataset_path}")
    return pd.read_csv(matches[0])


class HomeCreditCleaner(BaseEstimator, TransformerMixin):
    def fit(self, X, y=None):
        return self

    def transform(self, X):
        X_out = X.copy()
        if "DAYS_EMPLOYED" in X_out.columns:
            X_out["DAYS_EMPLOYED"] = X_out["DAYS_EMPLOYED"].replace(365243, np.nan)
        if {"AMT_CREDIT", "AMT_INCOME_TOTAL"}.issubset(X_out.columns):
            X_out["CREDIT_INCOME_RATIO"] = X_out["AMT_CREDIT"] / (X_out["AMT_INCOME_TOTAL"] + 1.0)
        if {"AMT_ANNUITY", "AMT_INCOME_TOTAL"}.issubset(X_out.columns):
            X_out["ANNUITY_INCOME_RATIO"] = X_out["AMT_ANNUITY"] / (X_out["AMT_INCOME_TOTAL"] + 1.0)
        if {"AMT_ANNUITY", "AMT_CREDIT"}.issubset(X_out.columns):
            X_out["PAYMENT_RATE"] = X_out["AMT_ANNUITY"] / (X_out["AMT_CREDIT"] + 1.0)
        if {"DAYS_EMPLOYED", "DAYS_BIRTH"}.issubset(X_out.columns):
            X_out["DAYS_EMPLOYED_RATIO"] = X_out["DAYS_EMPLOYED"] / (X_out["DAYS_BIRTH"] - 1.0)
        return X_out


if __name__ == "__main__":
    df = load_home_credit_table("application_train.csv")
    y_all = df["TARGET"].astype(int)
    X_raw = df.drop(columns=["TARGET"])

    X_train_raw, X_val_raw, y_train, y_val = train_test_split(
        X_raw, y_all, test_size=0.20, random_state=42, stratify=y_all
    )
    leak_cols = [c for c in ["SK_ID_CURR", "FLAG_DOCUMENT_2"] if c in X_train_raw.columns]
    X_train = X_train_raw.drop(columns=leak_cols)
    X_val = X_val_raw.drop(columns=leak_cols)

    sample_cleaned = HomeCreditCleaner().fit_transform(X_train)
    num_cols = sample_cleaned.select_dtypes(include=[np.number]).columns.tolist()
    cat_cols = sample_cleaned.select_dtypes(exclude=[np.number]).columns.tolist()

    tree_pre = ColumnTransformer(
        transformers=[
            ("num", "passthrough", num_cols),
            ("cat", OrdinalEncoder(handle_unknown="use_encoded_value", unknown_value=-1, encoded_missing_value=-1), cat_cols),
        ],
        remainder="drop",
    )

    lgbm_pipe = Pipeline(
        steps=[
            ("clean", HomeCreditCleaner()),
            ("preprocess", tree_pre),
            ("model", LGBMClassifier(n_estimators=450, subsample=0.8, subsample_freq=1, random_state=42, n_jobs=-1, verbose=-1)),
        ]
    )

    cv = StratifiedKFold(n_splits=5, shuffle=True, random_state=42)
    search = RandomizedSearchCV(
        lgbm_pipe,
        param_distributions={
            "model__num_leaves": [15, 31, 45, 63],
            "model__learning_rate": [0.02, 0.03, 0.05, 0.08],
            "model__min_child_samples": [30, 60, 100, 150],
            "model__colsample_bytree": [0.6, 0.75, 0.9],
        },
        n_iter=12,
        scoring="roc_auc",
        cv=cv,
        random_state=42,
        n_jobs=1,
    )
    search.fit(X_train, y_train)
    calibrated = CalibratedClassifierCV(estimator=search.best_estimator_, method="isotonic", cv=cv, n_jobs=1)
    calibrated.fit(X_train, y_train)
    probs = calibrated.predict_proba(X_val)[:, 1]
    print(f"Calibrated Held-Out ROC AUC: {roc_auc_score(y_val, probs):.4f} | Brier: {brier_score_loss(y_val, probs):.4f}")
EOF

touch docs/.gitkeep images/.gitkeep

git init
git add .
git commit -m "Add Home Credit Default Risk ISOM 835 repository"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git
git push -u origin main
