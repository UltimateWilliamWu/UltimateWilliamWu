# William Wu

[English](./readme.md) · [**简体中文**](./README.zh-CN.md) &nbsp; | &nbsp; [LinkedIn](https://www.linkedin.com/in/tianxiong-wu-277954301/) · [邮箱](mailto:william-wu2001@outlook.com) · [全部仓库](https://github.com/UltimateWilliamWu?tab=repositories)

**金融数据工程 · 量化开发 · AI 工程**

我用 Python 跟踪宏观数据发布、研究股票排序、分析金融新闻中的市场情绪。本科读软件工程，研究生阶段在新南威尔士大学（UNSW Sydney）学习人工智能。

## 精选项目

### [金融文本情感分类](https://github.com/UltimateWilliamWu/Financial-sentiment-classification) · 2026

在 UNSW COMP6713 小组项目中，我参与了[长文本训练流程](https://github.com/UltimateWilliamWu/Financial-sentiment-classification/blob/main/src/longtext/train.py)和 [Gradio 演示界面](https://github.com/UltimateWilliamWu/Financial-sentiment-classification/blob/main/src/longtext/demo.py)的开发。划分数据集时，我们把完全相同的文本放在同一组，减少数据泄漏。处理长文时，我们把文章切成相互重叠的片段，对每一类情感的预测概率分别取平均，得到整篇文章的情感标签。

团队用 **Macro-F1** 评估模型区分正面、中性和负面情感的能力。下表是[实验报告](https://github.com/UltimateWilliamWu/Financial-sentiment-classification/blob/main/docs/final_report.md)中两种模型微调后的测试结果。

| 测试集 | DistilRoBERTa | FinBERT |
| :--- | ---: | ---: |
| [短文本（609 条）](https://github.com/UltimateWilliamWu/Financial-sentiment-classification/blob/main/output/shorttext/figures/model_metrics_summary.csv) | **0.9191** | 0.8878 |
| [长文本（1,435 篇）](https://github.com/UltimateWilliamWu/Financial-sentiment-classification/blob/main/output/longtext/figures/model_metrics_summary.csv) | 0.7090 | **0.7235** |

### [TrendRadar](https://github.com/UltimateWilliamWu/TrendRadar) · 金融新闻看板

我基于 [sansan0/TrendRadar](https://github.com/sansan0/TrendRadar) 维护金融版看板。除了美联储和美国证监会的公告，我还接入了美国劳工统计局的 [CPI 和 PPI 订阅源](https://github.com/UltimateWilliamWu/TrendRadar/blob/master/config/config.yaml)。

即使没有关键词命中，[在线看板](https://trend-radar-alpha-eight.vercel.app/)也会显示通过三天时效筛选的 RSS 条目总数。[GitHub Actions](https://github.com/UltimateWilliamWu/TrendRadar/blob/master/.github/workflows/crawler.yml) 定时运行采集任务。我将历史报告保留在 Git 仓库中，并在 [Vercel 部署时排除归档目录](https://github.com/UltimateWilliamWu/TrendRadar/blob/master/.vercelignore)。

### [Personal_Qlib](https://github.com/UltimateWilliamWu/Personal_Qlib/tree/main/Personal_Strategy) · 股票截面排序

我用 [Microsoft Qlib](https://github.com/microsoft/qlib) 研究中证 800 股票的截面排序。[LightGBM 实验](https://github.com/UltimateWilliamWu/Personal_Qlib/blob/main/Personal_Strategy/MachineLearning/lgb_ranker.py)使用 Alpha360 特征，按交易日分组，以未来五个交易日的收益率构造排序标签。为减少标签跨期重叠，脚本将各段截止日回退五个交易日。我用 Optuna 根据 NDCG@10 调参，再用后续时段的每日 Rank IC 评估排序效果。

另一组 [PyTorch Transformer 实验](https://github.com/UltimateWilliamWu/Personal_Qlib/blob/main/Personal_Strategy/Transformer/Transformer_Training.py)使用 [Alpha158 特征的 20 日滑动窗口](https://github.com/UltimateWilliamWu/Personal_Qlib/blob/main/Personal_Strategy/Transformer/Transformer_DataProcessing.py)。每个批次只包含窗口结束日相同的股票，确保模型在同一天的截面上学习排序。

## GitHub 统计

[![UltimateWilliamWu 的 GitHub 统计](https://github-profile-summary-cards.vercel.app/api/cards/stats?username=UltimateWilliamWu&theme=github_dark)](https://github.com/UltimateWilliamWu?tab=repositories)
