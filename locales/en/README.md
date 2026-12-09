# Awesome Time Series [![Awesome](https://awesome.re/badge.svg)](https://github.com/sindresorhus/awesome)

> A curated collection of open-source resources for time series models (v1, consolidating Batch 1 and the 2026-11-29 Window 2 adjudication, **18 verified entries included · 0 pending verification**).
> stars/language/license/push dates are each verified verbatim against live GitHub REST API responses (see [`data/catalog-audit.json`](data/catalog-audit.json)); `[Archived]` = last push earlier than 2024-11-29 (more than 2 years). This list is released under CC0-1.0; each included repository follows its own open-source license.

🌐 [简体中文](../../README.md) · **English** · [Español](../es/README.md) · [Français](../fr/README.md) · [हिन्दी](../hi/README.md)
## Contents

- [Foundation Models for Time Series](#foundation-models-for-time-series)
- [Transformer-Era Forecasting Models (Official Paper Code)](#transformer-era-forecasting-models-official-paper-code)
- [Classic Deep & Statistical Baselines](#classic-deep--statistical-baselines)
- [Mature Toolboxes & Frameworks](#mature-toolboxes--frameworks)
- [Evaluation Benchmarks](#evaluation-benchmarks)
- [Memory-Bias Corrections and Closed Candidates](#memory-bias-corrections-and-closed-candidates)
- [Exploration Notes](#exploration-notes)
- [Verification Notes](#verification-notes)

## Foundation Models for Time Series

- [google-research/timesfm](https://github.com/google-research/timesfm) — TimesFM: Google Research's pretrained time series foundation model ([Hugging Face: google/timesfm-3.0-pytorch](https://huggingface.co/google/timesfm-3.0-pytorch)) — ⭐ 35945 · `Python` · `Apache-2.0` · push 2026-11-13
- [amazon-science/chronos-forecasting](https://github.com/amazon-science/chronos-forecasting) — Chronos pretrained time series forecasting models (top live search hit; original `amazon/` hint bias corrected) — ⭐ 6392 · `Python` · `Apache-2.0` · push 2026-11-30
- [KimMeen/Time-LLM](https://github.com/KimMeen/Time-LLM) — Time-LLM (ICLR 2024): official implementation of time series forecasting via reprogramming large language models (verified and included in Window 2; original `KimJangmin/` hint bias corrected) — ⭐ 2724 · `Python` · `Apache-2.0` · push 2025-10-15
- [SalesforceAIResearch/uni2ts](https://github.com/SalesforceAIResearch/uni2ts) — Unified Training of Universal Time Series Forecasting Transformers (official Salesforce Moirai implementation) — ⭐ 1635 · `Jupyter Notebook` · `Apache-2.0` · push 2026-06-02
- [time-series-foundation-models/lag-llama](https://github.com/time-series-foundation-models/lag-llama) — Lag-Llama: a foundation model for probabilistic time series forecasting (top live search hit; original hint bias corrected) — ⭐ 1605 · `Python` · `Apache-2.0` · push 2025-06-06
- [Time-MoE/Time-MoE](https://github.com/Time-MoE/Time-MoE) — Time-MoE: a tens-of-billions-of-parameters Mixture-of-Experts time series foundation model, official ICLR 2025 Spotlight implementation — ⭐ 1013 · `Python` · `Apache-2.0` · push 2026-03-21
- [moment-timeseries-foundation-model/moment](https://github.com/moment-timeseries-foundation-model/moment) — MOMENT, an open family of time series foundation models, ICML'24 — ⭐ 886 · `TypeScript` · `MIT` · push 2026-02-10

## Transformer-Era Forecasting Models (Official Paper Code)

- [thuml/iTransformer](https://github.com/thuml/iTransformer) — iTransformer: Inverted Transformers Are Effective for Time Series Forecasting, official ICLR 2024 Spotlight implementation — ⭐ 2255 · `Python` · `MIT` · push 2025-07-17
- [MAZiqing/FEDformer](https://github.com/MAZiqing/FEDformer) — FEDformer: Frequency Enhanced Decomposed Transformer (official ICML 2022 implementation, verified and included in Window 2; original `Liyuming0620/` hint bias corrected) — ⭐ 818 · `Python` · `MIT` · push 2023-08-16 **[Archived]**
- [Thinklab-SJTU/Crossformer](https://github.com/Thinklab-SJTU/Crossformer) — Crossformer: Transformer utilizing cross-dimension dependency for multivariate time series forecasting (official ICLR 2023 implementation, verified and included in Window 2; original `Elrickczz/` hint bias corrected) — ⭐ 717 · `Python` · `Apache-2.0` · push 2023-12-01 **[Archived]**

## Classic Deep & Statistical Baselines

- [ServiceNow/N-BEATS](https://github.com/ServiceNow/N-BEATS) — N-BEATS (initiated by ServiceNow Research at Element AI): official implementation of the neural network benchmark model for univariate time series forecasting (confirmed by targeted core-API live testing in Window 2; original `service-now-research/` hint bias corrected) — ⭐ 614 · `Python` · `NOASSERTION` · push 2022-08-08 **[Archived]**
- Note: `awslabs/deepar` was verified to have no standalone official repository; the official DeepAR implementation has always lived inside `awslabs/gluonts` below, so it gets no separate entry.

## Mature Toolboxes & Frameworks

- [thuml/Time-Series-Library](https://github.com/thuml/Time-Series-Library) — A comprehensive library of advanced deep time series models (TSlib) — ⭐ 13145 · `Python` · `MIT` · push 2026-04-18
- [sktime/sktime](https://github.com/sktime/sktime) — A unified framework for machine learning with time series — ⭐ 10114 · `Python` · `BSD-3-Clause` · push 2026-12-02
- [unit8co/darts](https://github.com/unit8co/darts) — A user-friendly library for time series forecasting and anomaly detection — ⭐ 9612 · `Python` · `Apache-2.0` · push 2026-11-24
- [awslabs/gluonts](https://github.com/awslabs/gluonts) — Probabilistic time series modeling in Python (includes the official DeepAR and other implementations) — ⭐ 5268 · `Python` · `Apache-2.0` · push 2026-10-13
- [Nixtla/statsforecast](https://github.com/Nixtla/statsforecast) — A lightning-fast forecasting library for statistical and econometric models — ⭐ 5004 · `Python` · `Apache-2.0` · push 2026-11-23
- [Nixtla/neuralforecast](https://github.com/Nixtla/neuralforecast) — Scalable and user-friendly library of neural forecasting algorithms — ⭐ 4332 · `Python` · `Apache-2.0` · push 2026-12-02

## Evaluation Benchmarks

- [SalesforceAIResearch/gift-eval](https://github.com/SalesforceAIResearch/gift-eval) — GIFT-Eval: official repository of Salesforce AI Research's general time series forecasting evaluation benchmark (verified and included in Window 2; original `SalesforceResearch/` hint bias corrected) — ⭐ 286 · `Jupyter Notebook` · `Apache-2.0` · push 2026-12-02

## Memory-Bias Corrections and Closed Candidates

Every entry below went through two rounds of dual-channel independent verification with live core-API testing (Batch 1 on 2026-11-27 and Window 2 on 2026-11-29) and has been fully resolved or closed (current pending verification = 0):

| Original memory hint | Disposition | Verified canonical repo / notes |
| --- | --- | --- |
| `amazon/chronos-forecasting` | Corrected and included | `amazon-science/chronos-forecasting` |
| `TimeSeriesFoundation/Lag-Llama` | Corrected and included | `time-series-foundation-models/lag-llama` |
| `Gemma?/moment` | Corrected and included | `moment-timeseries-foundation-model/moment` |
| `aion-ai/TSlib` | Corrected and included | `thuml/Time-Series-Library` |
| `unit8company/darts` | Corrected and included | `unit8co/darts` |
| `KimJangmin/Time-LLM` | Corrected and included | `KimMeen/Time-LLM` (Window 2) |
| `Elrickczz/Crossformer` | Corrected and included | `Thinklab-SJTU/Crossformer` (Window 2) |
| `Liyuming0620/FEDformer` | Corrected and included | `MAZiqing/FEDformer` (Window 2) |
| `service-now-research/N-BEATS` | Corrected and included | `ServiceNow/N-BEATS` (Window 2) |
| `SalesforceResearch/GIFT-Eval` | Corrected and included | `SalesforceAIResearch/gift-eval` (Window 2) |
| `awslabs/deepar` | Merged into existing entry | Official implementation lives inside `awslabs/gluonts`; no separate entry (Window 2) |
| `yitschn/nettransformer` | Dropped and closed | Core API 404; search returns only unrelated projects (Window 2) |
| `Nixtla/time-fm` | Dropped and closed | Core API 404; `Nixtla/timefm` also 404 (Window 2) |
| `blue-yeti/proft` | Dropped and closed | Core API 404; search returns only FTP projects such as ProFTPD (Window 2) |

## Exploration Notes

- **Time series x multi-player game-theoretic information modeling**: watch whether time series foundation models can be combined with game analysis, modeling the dynamic activity information of multiple (or two) game players; kept as a long-term research and tool-evolution note for follow-up.

## Verification Notes

- Full-table totals: **18 verified entries included · 0 pending verification · 0 duplicate URLs** (13 included from Batch 1 + 5 added via Window 2 supplemental collection; `FEDformer`, `Crossformer` and `N-BEATS` are labeled `**[Archived]**` under the rule because they have had no new push in the last two years, retained as historically important official paper implementations).
- 2026-12-03 patrol round (owner-runnable scripted live testing, anonymous direct GitHub core API testing returned 200 for 18/18): no dead links, no renames, no license changes; star counts and push dates refreshed to this round's live values. The official GitHub `archived` boolean for `FEDformer`/`Crossformer`/`N-BEATS` is now false, but all three still have last pushes earlier than 2024-11-29, so per this list's top-line rule (push older than 2 years -> mark `[Archived]`) the labels are retained; the audit JSON's `archived` field records this list's semantics rather than the GitHub boolean, and the two meanings are distinguished in the audit's `patrol_20261203.archive_semantics_note`.
- Hugging Face entry `google/timesfm-3.0-pytorch`: a direct connection from this execution host to huggingface.co timed out due to DNS pollution (not a 4xx, so not judged dead); its existence was verified live through the hf-mirror.com mirror API (public, time-series-forecasting, downloads 324815, license:other), and the snapshot is stored in the patrol evidence directory.
- The GitHub REST API live metadata, dual-channel cross-comparison and adjudication records for all included entries are in [`data/catalog-audit.json`](data/catalog-audit.json).
