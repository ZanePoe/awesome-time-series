# Awesome Time Series [![Awesome](https://awesome.re/badge.svg)](https://github.com/sindresorhus/awesome)

> Colección de modelos open source para series temporales: modelos base, modelos de pronóstico de la era Transformer, líneas base clásicas profundas y estadísticas, herramientas y frameworks maduros, benchmarks de evaluación y notas de exploración.
> `[Archived]` = sin mantenimiento prolongado. Esta lista se publica bajo CC0-1.0; cada repositorio incluido sigue su propia licencia de código abierto.

🌐 [简体中文](../../README.md) · [English](../en/README.md) · **Español** · [Français](../fr/README.md) · [हिन्दी](../hi/README.md)
## Contents

- [Modelos base para series temporales](#modelos-base-para-series-temporales)
- [Modelos de predicción de la era Transformer (código oficial de los papers)](#modelos-de-predicción-de-la-era-transformer-código-oficial-de-los-papers)
- [Líneas base clásicas profundas y estadísticas](#líneas-base-clásicas-profundas-y-estadísticas)
- [Cajas de herramientas y frameworks maduros](#cajas-de-herramientas-y-frameworks-maduros)
- [Benchmarks de evaluación](#benchmarks-de-evaluación)
- [Notas de exploración](#notas-de-exploración)

## Modelos base para series temporales

- [google-research/timesfm](https://github.com/google-research/timesfm) — TimesFM: modelo base de series temporales preentrenado de Google Research ([Hugging Face: google/timesfm-3.0-pytorch](https://huggingface.co/google/timesfm-3.0-pytorch)) — ⭐ 35945 · `Python` · `Apache-2.0` · push 2026-11-13
- [amazon-science/chronos-forecasting](https://github.com/amazon-science/chronos-forecasting) — Chronos: modelos preentrenados de predicción de series temporales (primer resultado real de búsqueda; sesgo del hint original `amazon/` corregido) — ⭐ 6392 · `Python` · `Apache-2.0` · push 2026-11-30
- [KimMeen/Time-LLM](https://github.com/KimMeen/Time-LLM) — Time-LLM (ICLR 2024): implementación oficial de la predicción de series temporales reprogramando grandes modelos de lenguaje (verificada e incluida en la Ventana 2; sesgo del hint original `KimJangmin/` corregido) — ⭐ 2724 · `Python` · `Apache-2.0` · push 2025-10-15
- [SalesforceAIResearch/uni2ts](https://github.com/SalesforceAIResearch/uni2ts) — Unified Training of Universal Time Series Forecasting Transformers (implementación oficial de Salesforce Moirai) — ⭐ 1635 · `Jupyter Notebook` · `Apache-2.0` · push 2026-06-02
- [time-series-foundation-models/lag-llama](https://github.com/time-series-foundation-models/lag-llama) — Lag-Llama: modelo base para predicción probabilística de series temporales (primer resultado real de búsqueda; sesgo del hint original corregido) — ⭐ 1605 · `Python` · `Apache-2.0` · push 2025-06-06
- [Time-MoE/Time-MoE](https://github.com/Time-MoE/Time-MoE) — Time-MoE: modelo base de series temporales Mixture-of-Experts con decenas de miles de millones de parámetros, implementación oficial Spotlight de ICLR 2025 — ⭐ 1013 · `Python` · `Apache-2.0` · push 2026-03-21
- [moment-timeseries-foundation-model/moment](https://github.com/moment-timeseries-foundation-model/moment) — MOMENT, familia abierta de modelos base de series temporales, ICML'24 — ⭐ 886 · `TypeScript` · `MIT` · push 2026-02-10

## Modelos de predicción de la era Transformer (código oficial de los papers)

- [thuml/iTransformer](https://github.com/thuml/iTransformer) — iTransformer: Inverted Transformers Are Effective for Time Series Forecasting, implementación oficial Spotlight de ICLR 2024 — ⭐ 2255 · `Python` · `MIT` · push 2025-07-17
- [MAZiqing/FEDformer](https://github.com/MAZiqing/FEDformer) — FEDformer: Frequency Enhanced Decomposed Transformer (implementación oficial de ICML 2022, verificada e incluida en la Ventana 2; sesgo del hint original `Liyuming0620/` corregido) — ⭐ 818 · `Python` · `MIT` · push 2023-08-16 **[Archived]**
- [Thinklab-SJTU/Crossformer](https://github.com/Thinklab-SJTU/Crossformer) — Crossformer: Transformer que aprovecha la dependencia entre dimensiones para la predicción multivariante de series temporales (implementación oficial de ICLR 2023, verificada e incluida en la Ventana 2; sesgo del hint original `Elrickczz/` corregido) — ⭐ 717 · `Python` · `Apache-2.0` · push 2023-12-01 **[Archived]**

## Líneas base clásicas profundas y estadísticas

- [ServiceNow/N-BEATS](https://github.com/ServiceNow/N-BEATS) — N-BEATS (iniciado por ServiceNow Research en Element AI): implementación oficial del modelo de red neuronal de referencia para predicción univariante de series temporales (confirmado mediante pruebas dirigidas en vivo de la API core en la Ventana 2; sesgo del hint original `service-now-research/` corregido) — ⭐ 614 · `Python` · `NOASSERTION` · push 2022-08-08 **[Archived]**
- Nota: se verificó que `awslabs/deepar` no tiene un repositorio oficial independiente; la implementación oficial de DeepAR siempre ha estado dentro de `awslabs/gluonts`, más abajo, por lo que no lleva entrada propia.

## Cajas de herramientas y frameworks maduros

- [thuml/Time-Series-Library](https://github.com/thuml/Time-Series-Library) — Biblioteca integral de modelos profundos avanzados de series temporales (TSlib) — ⭐ 13145 · `Python` · `MIT` · push 2026-04-18
- [sktime/sktime](https://github.com/sktime/sktime) — Framework unificado para aprendizaje automático con series temporales — ⭐ 10114 · `Python` · `BSD-3-Clause` · push 2026-12-02
- [unit8co/darts](https://github.com/unit8co/darts) — Biblioteca fácil de usar para predicción de series temporales y detección de anomalías — ⭐ 9612 · `Python` · `Apache-2.0` · push 2026-11-24
- [awslabs/gluonts](https://github.com/awslabs/gluonts) — Probabilistic time series modeling in Python (incluye las implementaciones oficiales de DeepAR y otras) — ⭐ 5268 · `Python` · `Apache-2.0` · push 2026-10-13
- [Nixtla/statsforecast](https://github.com/Nixtla/statsforecast) — Biblioteca ultraveloz de predicción con modelos estadísticos y econométricos — ⭐ 5004 · `Python` · `Apache-2.0` · push 2026-11-23
- [Nixtla/neuralforecast](https://github.com/Nixtla/neuralforecast) — Biblioteca escalable y fácil de usar de algoritmos de predicción con redes neuronales — ⭐ 4332 · `Python` · `Apache-2.0` · push 2026-12-02

## Benchmarks de evaluación

- [SalesforceAIResearch/gift-eval](https://github.com/SalesforceAIResearch/gift-eval) — GIFT-Eval: repositorio oficial del benchmark general de evaluación de predicción de series temporales de Salesforce AI Research (verificado e incluido en la Ventana 2; sesgo del hint original `SalesforceResearch/` corregido) — ⭐ 286 · `Jupyter Notebook` · `Apache-2.0` · push 2026-12-02

## Notas de exploración

- **Series temporales x juegos de múltiples jugadores y modelado de información**: seguir si los modelos base de series temporales podrían combinarse con el análisis de juegos, modelando la información de actividad dinámica de múltiples (o dos) jugadores; queda como nota de investigación a largo plazo y de evolución de herramientas.
