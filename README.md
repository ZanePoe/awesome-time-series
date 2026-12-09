# Awesome Time Series [![Awesome](https://awesome.re/badge.svg)](https://github.com/sindresorhus/awesome)

> 时间序列模型开源资源合集（v1，整合批次 1 与 2026-11-29 窗口 2 裁定，共 **18 条已核验收录 · 0 待核验**）。
> stars/语言/许可/push 日期均逐字核验自 GitHub REST API 实测响应（详见 [`data/catalog-audit.json`](data/catalog-audit.json)）；`[Archived]` = 最近 push 早于 2024-11-29（超过 2 年）。本清单采用 CC0-1.0 发布，各收录仓库遵循其自身开源协议。

🌐 **简体中文** · [English](locales/en/README.md) · [Español](locales/es/README.md) · [Français](locales/fr/README.md) · [हिन्दी](locales/hi/README.md)
## Contents

- [时序基础模型](#时序基础模型)
- [Transformer 时代预测模型（论文官方代码）](#transformer-时代预测模型论文官方代码)
- [经典深度与统计基线](#经典深度与统计基线)
- [成熟工具箱与框架](#成熟工具箱与框架)
- [评测基准](#评测基准)
- [记忆偏差修正与已关闭候选](#记忆偏差修正与已关闭候选)
- [探索备忘](#探索备忘)
- [核验说明](#核验说明)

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

## 记忆偏差修正与已关闭候选

以下条目经两轮（2026-11-27 批次 1 与 2026-11-29 窗口 2）双通道独立核验与核心 API 实测，已全部完成解析或排除关闭（当前待核验 = 0）：

| 原记忆 hint | 处置结果 | 实测规范仓库 / 说明 |
| --- | --- | --- |
| `amazon/chronos-forecasting` | 已修正并收录 | `amazon-science/chronos-forecasting` |
| `TimeSeriesFoundation/Lag-Llama` | 已修正并收录 | `time-series-foundation-models/lag-llama` |
| `Gemma?/moment` | 已修正并收录 | `moment-timeseries-foundation-model/moment` |
| `aion-ai/TSlib` | 已修正并收录 | `thuml/Time-Series-Library` |
| `unit8company/darts` | 已修正并收录 | `unit8co/darts` |
| `KimJangmin/Time-LLM` | 已修正并收录 | `KimMeen/Time-LLM`（窗口 2） |
| `Elrickczz/Crossformer` | 已修正并收录 | `Thinklab-SJTU/Crossformer`（窗口 2） |
| `Liyuming0620/FEDformer` | 已修正并收录 | `MAZiqing/FEDformer`（窗口 2） |
| `service-now-research/N-BEATS` | 已修正并收录 | `ServiceNow/N-BEATS`（窗口 2） |
| `SalesforceResearch/GIFT-Eval` | 已修正并收录 | `SalesforceAIResearch/gift-eval`（窗口 2） |
| `awslabs/deepar` | 合并至已有条目 | 官方实现在 `awslabs/gluonts` 内，不单列（窗口 2） |
| `yitschn/nettransformer` | 剔除关闭 | 核心 API 404，搜索仅无关项目（窗口 2） |
| `Nixtla/time-fm` | 剔除关闭 | 核心 API 404，`Nixtla/timefm` 亦 404（窗口 2） |
| `blue-yeti/proft` | 剔除关闭 | 核心 API 404，搜索仅 ProFTPD 等 FTP 项目（窗口 2） |

## 探索备忘

- **时序 × 多方博弈信息建模方向**：关注「时间序列基础模型是否可结合到博弈分析中，根据博弈多方/双方的动态活动信息建模」，列为后续长期研究与工具演化备忘方向。

## 核验说明

- 全表累计：**18 条已核验收录 · 0 条待核验 · 0 重复 URL**（批次 1 收录 13 条 + 窗口 2 补采收录 5 条；其中 `FEDformer`、`Crossformer`、`N-BEATS` 因近两年无新 push 按规则标注 `**[Archived]**`，作为论文官方历史重要实现保留）。
- 2026-12-03 巡检轮（负责人脚本化实测，GitHub 核心 API 匿名直测 18/18 返回 200）：无死链、无重命名、无许可变更；星标与 push 日期已刷新至本轮实测值。`FEDformer`/`Crossformer`/`N-BEATS` 的 GitHub 官方 `archived` 布尔位现为 false，但三者最近 push 仍早于 2024-11-29，按本清单首行口径（push>2 年标 `[Archived]`）维持标注；audit JSON 的 `archived` 字段记录的是本清单口径而非 GitHub 布尔位，两者语义已在 audit `patrol_20261203.archive_semantics_note` 区分。
- Hugging Face 条目 `google/timesfm-3.0-pytorch`：本执行主机直连 huggingface.co 遭 DNS 污染超时（非 4xx，不判死）；经 hf-mirror.com 镜像 API 实测存在（public，time-series-forecasting，downloads 324815，license:other），快照存巡检证据目录。
- 所有收录条目的 GitHub REST API 实测元数据、双通道交叉比对与裁定记录见 [`data/catalog-audit.json`](data/catalog-audit.json)。
