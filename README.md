Phishing URL & Website Detection with SHAP Explainability

An applied machine learning and deep learning project benchmarking phishing URL and webpage classification, feature leakage screening, and SHAP-based model explainability on the PhiUSIIL dataset.

Repository Status
Documentation and repository layout are initialized for CV and portfolio review. Training notebooks, feature-selection scripts, metric tables, and figure assets will be uploaded in a follow-up commit.

Contributors:
- Md Rashedul Hoque Rakib
- Ammer Bin Jamal Tasif 
- Md Shahria Nazim Rakib 

Dataset & Preprocessing
- Source: PhiUSIIL Phishing URL Dataset (UCI Machine Learning Repository), starting from 235,795 records and 56 columns.
- Cleaning: Removed 425 duplicate records while preserving label integrity, leaving 235,370 unique records (134,850 legitimate, 100,520 phishing).
- Split: Stratified split (seed 42) into 64% training (150,636), 16% validation (37,660), and 20% held-out testing (47,074), verified with zero URL overlap across partitions.

Feature Engineering & Leakage Screening
- Excluded identifier, label, and 4 non-numeric fields (URL, Domain, TLD, Title) to retain 50 numerical predictors.
- Removed 3 leakage-sensitive features (URLSimilarityIndex, TLDLegitimateProb, URLCharProb) after sensitivity checks, leaving 47 candidate features.
- Combined Mutual Information, Random Forest impurity importance, permutation importance, and Top-K ablation to select 32 tabular features matching the 40- and 47-feature validation ceilings.

Models & Evaluation Setup
- Conventional ML (32 tabular features): Logistic Regression, Random Forest, XGBoost, CatBoost, LightGBM, LinearSVC, Extra Trees.
- Tabular Deep Learning (32 tabular features): MLP, TabM, FT-Transformer.
- Character-Level Deep Learning (first 200 URL characters): 1D CNN, BiLSTM.
- Ensemble: Equal-weight soft-voting average of XGBoost and LightGBM phishing probabilities at threshold 0.5.

SHAP Explainability
- Applied SHAP to baseline LightGBM on 500 sampled validation records for global (mean |SHAP|, beeswarm) and local (waterfall) explanations.
- Leading drivers: LineOfCode, NoOfSelfRef, IsHTTPS, NoOfExternalRef, and NoOfImage.

Reported Results
- Validation: XGBoost and LightGBM tied at 0.999891 Macro-F1 (0.999894 accuracy), ahead of Linear SVM (0.999864), Random Forest (0.999837), TabM (0.999783), and FT-Transformer (0.999756).
- Held-Out Test (47,074 records): LightGBM and the soft-voting ensemble reached 99.9979% accuracy (20,103/20,104 phishing detected, 1 missed, 0 false positives); XGBoost reached 99.9958% (20,102 detected, 2 missed, 0 false positives).
- Tuning: 3-fold stratified randomized search reached 0.999919 validation Macro-F1 for both XGBoost and LightGBM; baseline configurations were kept for final test reporting.

Scope & Next Steps
- Results reflect offline evaluation on one public dataset and may capture collection-specific patterns.
- Future work covers independent temporal/cross-dataset validation, adversarial testing, and full inference-time feature-extraction parity.

