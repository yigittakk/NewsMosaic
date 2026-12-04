# Model Evaluation Results

Classification reports and performance metrics for the three NLP tasks in NewsMosaic.

- [Model performance summary](model_performance_summary.csv): consolidated test results from the supplied evaluation files.
- [Theme classification](theme/): classical baselines and initial RoBERTa (13 classes), final joint RoBERTa (16 classes), external and weak-label validation, and confidence-threshold diagnostics.
- [Linguistic bias detection](bias/): Logistic Regression, Linear SVM and SetFit baselines; ModernBERT evaluation on BABE, MBIC and BASIL.
- [Named entity recognition](ner/): BERT-base-cased overall and per-entity test metrics on CoNLL-2003.

## Interpretation

Classification results use macro-F1; NER uses entity-level F1 and token-level accuracy. Different taxonomies and evaluation datasets are not directly comparable. Identical test examples across model families have not been independently verified. Weak CCNews validation labels are not human-verified ground truth. BASIL is an additional external evaluation using lexical-bias annotations. The MBIC and BASIL metrics files do not establish that the final article-inference threshold was used in those evaluations.

The original evaluation metrics, reports, confusion matrices and threshold diagnostics are preserved unchanged. The consolidated summary is newly generated from those files. Training code, model weights, raw datasets and benchmark prediction files containing source text are not included.
