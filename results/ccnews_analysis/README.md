# CCNews Analysis Results (2020–2024)

Aggregate model predictions and yearly summaries from 125,000 news articles (25,000 per year).

| File | Description |
| --- | --- |
| [overall_all_tasks_summary.json](overall_all_tasks_summary.json) | Overall corpus metrics for theme, bias and NER. |
| [yearly_all_tasks_summary.csv](yearly_all_tasks_summary.csv) | Yearly metrics for the three NLP tasks. |
| [yearly_theme_prevalence.csv](yearly_theme_prevalence.csv) | Annual predicted theme distributions among confident predictions. |
| [yearly_theme_bias_summary.csv](yearly_theme_bias_summary.csv) | Annual bias measures grouped by predicted theme. |
| [part_manifest.csv](part_manifest.csv) | Processing log for the inference batches; references original Parquet files. |
| [theme_only/](theme_only/) | Supplementary theme inference summaries and wide-format prevalence table. |

## Overall results

- Articles: 125,000
- Theme confidence threshold: 0.63437831
- Theme coverage: 74.8096%; uncertainty rate: 25.1904%
- Bias sentence threshold: 0.705
- Mean article-level bias probability: 0.17522916698505886
- Mean article-level bias ratio: 8.214075776270764%
- Mean unique detected entity strings per article: 23.585216

Theme prevalence is calculated among confident predictions. Bias scores are model-estimated linguistic signals, not verified bias. NER counts unique detected strings, not necessarily distinct real-world actors.

## Availability of article-level outputs

This folder contains aggregate predictions and summaries, not the individual predictions for all 125,000 articles. The five original yearly `ccnews_2020_final_all_tasks.parquet` through `ccnews_2024_final_all_tasks.parquet` files (and the batch Parquet files referenced in the manifest) were not supplied for this package. The manifest is a processing record, not a download link to those files. No article-level predictions have been reconstructed or fabricated.
