# Awesome Time Series [![Awesome](https://awesome.re/badge.svg)](https://github.com/sindresorhus/awesome)

> An awesome list of open-source time series models and toolkits: foundation models, Transformer-era forecasting models, classic deep and statistical baselines, mature toolboxes and frameworks, evaluation benchmarks, and exploration notes.
> `[Archived]` = long-term unmaintained. This list is released under CC0-1.0; each included repository follows its own open-source license.

🌐 [简体中文](../../README.md) · **English** · [Español](../es/README.md) · [Français](../fr/README.md) · [हिन्दी](../hi/README.md)
## Contents

- [Foundation Models for Time Series](#foundation-models-for-time-series)
- [Transformer-Era Forecasting Models (Official Paper Code)](#transformer-era-forecasting-models-official-paper-code)
- [Classic Deep & Statistical Baselines](#classic-deep--statistical-baselines)
- [Mature Toolboxes & Frameworks](#mature-toolboxes--frameworks)
- [Evaluation Benchmarks](#evaluation-benchmarks)
- [Exploration Notes](#exploration-notes)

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

## Exploration Notes

- **Time series x multi-player game-theoretic information modeling**: watch whether time series foundation models can be combined with game analysis, modeling the dynamic activity information of multiple (or two) game players; kept as a long-term research and tool-evolution note for follow-up.
