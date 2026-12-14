# Awesome Time Series [![Awesome](https://awesome.re/badge.svg)](https://github.com/sindresorhus/awesome)

> 时间序列模型开源资源合集：时序基础模型、Transformer 时代预测模型、经典深度与统计基线、成熟工具箱与框架、评测基准及探索备忘。
> `[Archived]` = 长期无更新。本清单采用 CC0-1.0 发布，各收录仓库遵循其自身开源协议。

🌐 **简体中文** · [English](locales/en/README.md) · [Español](locales/es/README.md) · [Français](locales/fr/README.md) · [हिन्दी](locales/hi/README.md)
## Contents

- [时序基础模型](#时序基础模型)
- [Transformer 时代预测模型（论文官方代码）](#transformer-时代预测模型论文官方代码)
- [经典深度与统计基线](#经典深度与统计基线)
- [成熟工具箱与框架](#成熟工具箱与框架)
- [评测基准](#评测基准)
- [探索备忘](#探索备忘)

## 时序基础模型

- [google-research/timesfm](https://github.com/google-research/timesfm) — TimesFM：Google Research 预训练时序基础模型（[Hugging Face: google/timesfm-3.0-pytorch](https://huggingface.co/google/timesfm-3.0-pytorch)） — ⭐ 35945 · `Python` · `Apache-2.0` · push 2026-11-13
- [amazon-science/chronos-forecasting](https://github.com/amazon-science/chronos-forecasting) — Chronos 预训练时序预测模型（search 实测 top 命中，已修正原 hint `amazon/` 偏差） — ⭐ 6392 · `Python` · `Apache-2.0` · push 2026-11-30
- [KimMeen/Time-LLM](https://github.com/KimMeen/Time-LLM) — Time-LLM（ICLR 2024）：通过重编程大语言模型进行时间序列预测的官方实现（窗口 2 核验收录，已修正原 hint `KimJangmin/` 偏差） — ⭐ 2724 · `Python` · `Apache-2.0` · push 2025-10-15
- [SalesforceAIResearch/uni2ts](https://github.com/SalesforceAIResearch/uni2ts) — Unified Training of Universal Time Series Forecasting Transformers（Salesforce Moirai 官方实现） — ⭐ 1635 · `Jupyter Notebook` · `Apache-2.0` · push 2026-06-02
- [time-series-foundation-models/lag-llama](https://github.com/time-series-foundation-models/lag-llama) — Lag-Llama：面向概率时序预测的基础模型（search 实测 top 命中，已修正原 hint 偏差） — ⭐ 1605 · `Python` · `Apache-2.0` · push 2025-06-06
- [Time-MoE/Time-MoE](https://github.com/Time-MoE/Time-MoE) — Time-MoE：百亿级参数 Mixture of Experts 时序基础模型，ICLR 2025 Spotlight 官方实现 — ⭐ 1013 · `Python` · `Apache-2.0` · push 2026-03-21
- [moment-timeseries-foundation-model/moment](https://github.com/moment-timeseries-foundation-model/moment) — MOMENT 开放时序基础模型家族，ICML'24 — ⭐ 886 · `TypeScript` · `MIT` · push 2026-02-10

## Transformer 时代预测模型（论文官方代码）

- [thuml/iTransformer](https://github.com/thuml/iTransformer) — iTransformer：Inverted Transformers Are Effective for Time Series Forecasting，ICLR 2024 Spotlight 官方实现 — ⭐ 2255 · `Python` · `MIT` · push 2025-07-17
- [MAZiqing/FEDformer](https://github.com/MAZiqing/FEDformer) — FEDformer：Frequency Enhanced Decomposed Transformer（ICML 2022 官方实现，窗口 2 核验收录，已修正原 hint `Liyuming0620/` 偏差） — ⭐ 818 · `Python` · `MIT` · push 2023-08-16 **[Archived]**
- [Thinklab-SJTU/Crossformer](https://github.com/Thinklab-SJTU/Crossformer) — Crossformer：利用跨维度依赖的多变量时序预测 Transformer（ICLR 2023 官方实现，窗口 2 核验收录，已修正原 hint `Elrickczz/` 偏差） — ⭐ 717 · `Python` · `Apache-2.0` · push 2023-12-01 **[Archived]**

## 经典深度与统计基线

- [ServiceNow/N-BEATS](https://github.com/ServiceNow/N-BEATS) — N-BEATS（ServiceNow Research 发起自 Element AI）：面向单变量时序预测的神经网络基准模型官方实现（窗口 2 定向核心 API 实测确认，已修正原 hint `service-now-research/` 偏差） — ⭐ 614 · `Python` · `NOASSERTION` · push 2022-08-08 **[Archived]**
- 注：`awslabs/deepar` 经核验不存在独立官方仓库，DeepAR 官方实现历来位于下文 `awslabs/gluonts` 内，不单列条目。

## 成熟工具箱与框架

- [thuml/Time-Series-Library](https://github.com/thuml/Time-Series-Library) — 高级深度时序模型综合库（TSlib） — ⭐ 13145 · `Python` · `MIT` · push 2026-04-18
- [sktime/sktime](https://github.com/sktime/sktime) — 统一的时序机器学习框架 — ⭐ 10114 · `Python` · `BSD-3-Clause` · push 2026-12-02
- [unit8co/darts](https://github.com/unit8co/darts) — 用户友好的时序预测与异常检测库 — ⭐ 9612 · `Python` · `Apache-2.0` · push 2026-11-24
- [awslabs/gluonts](https://github.com/awslabs/gluonts) — Probabilistic time series modeling in Python（含官方 DeepAR 等实现） — ⭐ 5268 · `Python` · `Apache-2.0` · push 2026-10-13
- [Nixtla/statsforecast](https://github.com/Nixtla/statsforecast) — 统计与计量模型的高速预测库 — ⭐ 5004 · `Python` · `Apache-2.0` · push 2026-11-23
- [Nixtla/neuralforecast](https://github.com/Nixtla/neuralforecast) — 可扩展、用户友好的神经网络预测算法库 — ⭐ 4332 · `Python` · `Apache-2.0` · push 2026-12-02

## 评测基准

- [SalesforceAIResearch/gift-eval](https://github.com/SalesforceAIResearch/gift-eval) — GIFT-Eval：Salesforce AI Research 通用时序预测评测基准官方仓库（窗口 2 核验收录，已修正原 hint `SalesforceResearch/` 偏差） — ⭐ 286 · `Jupyter Notebook` · `Apache-2.0` · push 2026-12-02

## 探索备忘

- **时序 × 多方博弈信息建模方向**：关注「时间序列基础模型是否可结合到博弈分析中，根据博弈多方/双方的动态活动信息建模」，列为后续长期研究与工具演化备忘方向。
