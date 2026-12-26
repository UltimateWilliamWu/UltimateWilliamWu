# William Wu

[**English**](./readme.md) · [简体中文](./README.zh-CN.md) &nbsp; | &nbsp; [LinkedIn](https://www.linkedin.com/in/tianxiong-wu-277954301/) · [Email](mailto:william-wu2001@outlook.com) · [All repositories](https://github.com/UltimateWilliamWu?tab=repositories)

**Financial data engineering · Quantitative development · AI engineering**

I build Python tools to track economic releases, rank stocks and analyse sentiment in financial news. I studied software engineering before pursuing postgraduate work in AI at UNSW Sydney.

## Selected projects

### [Financial sentiment classification](https://github.com/UltimateWilliamWu/Financial-sentiment-classification) · 2026

For this UNSW COMP6713 team project, I contributed to the [long-document training pipeline](https://github.com/UltimateWilliamWu/Financial-sentiment-classification/blob/main/src/longtext/train.py) and the [Gradio demo](https://github.com/UltimateWilliamWu/Financial-sentiment-classification/blob/main/src/longtext/demo.py). We kept identical texts in the same split to reduce data leakage. For long documents, we averaged class probabilities across overlapping chunks to produce one sentiment label per document.

Our [team report](https://github.com/UltimateWilliamWu/Financial-sentiment-classification/blob/main/docs/final_report.md) compares classifiers for positive, neutral and negative sentiment. These are the test **Macro-F1** scores for the two fine-tuned models.

| Test set | DistilRoBERTa | FinBERT |
| :--- | ---: | ---: |
| [Short texts (609)](https://github.com/UltimateWilliamWu/Financial-sentiment-classification/blob/main/output/shorttext/figures/model_metrics_summary.csv) | **0.9191** | 0.8878 |
| [Long documents (1,435)](https://github.com/UltimateWilliamWu/Financial-sentiment-classification/blob/main/output/longtext/figures/model_metrics_summary.csv) | 0.7090 | **0.7235** |

### [TrendRadar](https://github.com/UltimateWilliamWu/TrendRadar) · Financial news dashboard

I maintain a finance-focused version of [sansan0/TrendRadar](https://github.com/sansan0/TrendRadar). I added US Bureau of Labor Statistics [RSS feeds](https://github.com/UltimateWilliamWu/TrendRadar/blob/master/config/config.yaml) for CPI and PPI releases alongside Federal Reserve and SEC announcements.

The [live dashboard](https://trend-radar-alpha-eight.vercel.app/) shows how many RSS items pass the three-day filter even when no keywords match. [GitHub Actions](https://github.com/UltimateWilliamWu/TrendRadar/blob/master/.github/workflows/crawler.yml) runs the pipeline on a schedule. I [excluded the archive](https://github.com/UltimateWilliamWu/TrendRadar/blob/master/.vercelignore) from Vercel deployments while keeping past reports in Git.

### [Personal_Qlib](https://github.com/UltimateWilliamWu/Personal_Qlib/tree/main/Personal_Strategy) · Stock ranking

I use [Microsoft Qlib](https://github.com/microsoft/qlib) to study how models rank CSI 800 stocks. The [LightGBM experiment](https://github.com/UltimateWilliamWu/Personal_Qlib/blob/main/Personal_Strategy/MachineLearning/lgb_ranker.py) uses Alpha360 features and ranks stocks within each day by their five-day forward returns. The script moves each cutoff back five trading days to limit label overlap. Optuna tunes the model for NDCG@10. I use daily Rank IC to evaluate it on a later period.

In a separate [PyTorch Transformer experiment](https://github.com/UltimateWilliamWu/Personal_Qlib/blob/main/Personal_Strategy/Transformer/Transformer_Training.py), the model reads [20-day windows of Alpha158 features](https://github.com/UltimateWilliamWu/Personal_Qlib/blob/main/Personal_Strategy/Transformer/Transformer_DataProcessing.py). Each batch contains stocks whose windows end on the same trading day.

## GitHub stats

[![GitHub stats for UltimateWilliamWu](https://github-profile-summary-cards.vercel.app/api/cards/stats?username=UltimateWilliamWu&theme=github_dark)](https://github.com/UltimateWilliamWu?tab=repositories)
