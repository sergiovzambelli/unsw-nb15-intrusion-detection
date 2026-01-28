# UNSW-NB15 Intrusion Detection Pipeline

## Dataset Download

The UNSW-NB15 dataset is not included in this repository due to its size and licensing constraints.

You can download the dataset directly from the official source maintained by the Australian Centre for Cyber Security at the University of New South Wales.

Official download page:
https://research.unsw.edu.au/projects/unsw-nb15-dataset

After downloading, extract the CSV files locally and place them in the data/raw/ directory. The repository structure and notebooks assume that raw data files are available locally and are not versioned in Git.

---

This project presents a complete and reproducible machine learning pipeline for intrusion detection using the UNSW-NB15 dataset. The work focuses on binary intrusion detection while also exploring multiclass attack categorization as an exploratory extension.

The pipeline integrates structured exploratory data analysis, feature engineering, differentiated preprocessing, multiple baseline models, and statistically grounded evaluation. Particular attention is given to robustness, interpretability, and operational relevance in a cybersecurity context.

## Dataset

The experiments are conducted on the UNSW-NB15 dataset, which contains labeled network traffic flows representing both benign activity and multiple categories of attacks. The dataset includes numerical traffic statistics, protocol-level features, and categorical attributes describing connection properties.

The primary target variable is a binary label distinguishing normal from malicious traffic. The attack category label is used only for exploratory analysis and post-hoc error inspection and is never exposed to the model during training.

## Methodology Overview

The project follows a structured workflow starting from exploratory data analysis and progressing toward model selection and interpretation. Categorical features are analyzed for cardinality and rare modalities, while numerical features are examined for skewness, sparsity, dominant values, and correlation structure.

Highly correlated numerical features are aggregated into compact and interpretable descriptors representing latency, traffic volume, and TCP behavior. Preprocessing distinguishes between dense numerical variables, which are robustly scaled, and sparse or binary-like numerical variables, which are passed through without scaling to avoid noise amplification.

Models are evaluated using stratified cross-validation with a custom caching mechanism that stores trained models and out-of-fold predictions, enabling efficient experimentation without repeated retraining.

## Models and Experiments

Baseline models include Logistic Regression, Random Forest, and Histogram-based Gradient Boosting, all trained using a unified preprocessing pipeline. Additional experiments investigate the impact of SMOTE-based oversampling and mutual-information-based feature selection.

SMOTE is evaluated as a data-level imbalance mitigation strategy but is not adopted in the final models due to its tendency to increase false positives without improving ranking performance. Feature selection is applied only to Logistic Regression, where it yields a statistically significant improvement in performance.

Decision threshold optimization is explicitly tested and shown to provide negligible benefit, as models already achieve strong class separation with the default threshold.

## Evaluation and Interpretation

Model performance is assessed using metrics robust to class imbalance, including F1-score and ROC AUC. Statistical significance of performance differences is evaluated using the Wilcoxon signed-rank test.

Model interpretability is addressed through feature importance analysis and SHAP values, which confirm that the models rely on semantically meaningful traffic characteristics aligned with domain knowledge.

An exploratory multiclass classification experiment on attack categories is included as a consistency check, highlighting the challenges posed by extreme class imbalance and motivating future work rather than serving as a primary objective.

## Reproducibility

All feature engineering steps are deterministic and target-independent, preventing data leakage. Cross-validation splits are stratified and reproducible via fixed random seeds. Cached models and predictions allow results to be reproduced and analyzed without rerunning computationally expensive training procedures.

The notebook retains all outputs from the last execution, enabling result inspection even without re-running the code, provided that external data files are available.

## Notes

This project is intended as an academic and exploratory study of intrusion detection modeling. While the pipeline is designed with operational considerations in mind, further validation would be required for deployment in real-world security environments.