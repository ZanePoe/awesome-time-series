# Awesome Time Series [![Awesome](https://awesome.re/badge.svg)](https://github.com/sindresorhus/awesome)

> Colección curada de recursos de código abierto para modelos de series temporales (v1, consolidando el Lote 1 y la adjudicación de la Ventana 2 del 2026-11-29, **18 entradas verificadas incluidas · 0 pendientes de verificación**).
> stars/idioma/licencia/fechas de push fueron verificados literalmente contra respuestas reales de la API REST de GitHub (ver [`data/catalog-audit.json`](data/catalog-audit.json)); `[Archived]` = último push anterior al 2024-11-29 (más de 2 años). Esta lista se publica bajo CC0-1.0; cada repositorio incluido sigue su propia licencia de código abierto.

🌐 [简体中文](../../README.md) · [English](../en/README.md) · **Español** · [Français](../fr/README.md) · [हिन्दी](../hi/README.md)
## Contents

- [Modelos base para series temporales](#modelos-base-para-series-temporales)
- [Modelos de predicción de la era Transformer (código oficial de los papers)](#modelos-de-predicción-de-la-era-transformer-código-oficial-de-los-papers)
- [Líneas base clásicas profundas y estadísticas](#líneas-base-clásicas-profundas-y-estadísticas)
- [Cajas de herramientas y frameworks maduros](#cajas-de-herramientas-y-frameworks-maduros)
- [Benchmarks de evaluación](#benchmarks-de-evaluación)
- [Correcciones de sesgos de memoria y candidatos cerrados](#correcciones-de-sesgos-de-memoria-y-candidatos-cerrados)
- [Notas de exploración](#notas-de-exploración)
- [Notas de verificación](#notas-de-verificación)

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

## Correcciones de sesgos de memoria y candidatos cerrados

Cada entrada siguiente pasó por dos rondas de verificación independiente por doble canal con pruebas en vivo de la API core (Lote 1 el 2026-11-27 y Ventana 2 el 2026-11-29) y queda totalmente resuelta o descartada (pendientes de verificación actuales = 0):

| Hint de memoria original | Resultado | Repositorio canónico verificado / notas |
| --- | --- | --- |
| `amazon/chronos-forecasting` | Corregido e incluido | `amazon-science/chronos-forecasting` |
| `TimeSeriesFoundation/Lag-Llama` | Corregido e incluido | `time-series-foundation-models/lag-llama` |
| `Gemma?/moment` | Corregido e incluido | `moment-timeseries-foundation-model/moment` |
| `aion-ai/TSlib` | Corregido e incluido | `thuml/Time-Series-Library` |
| `unit8company/darts` | Corregido e incluido | `unit8co/darts` |
| `KimJangmin/Time-LLM` | Corregido e incluido | `KimMeen/Time-LLM` (Ventana 2) |
| `Elrickczz/Crossformer` | Corregido e incluido | `Thinklab-SJTU/Crossformer` (Ventana 2) |
| `Liyuming0620/FEDformer` | Corregido e incluido | `MAZiqing/FEDformer` (Ventana 2) |
| `service-now-research/N-BEATS` | Corregido e incluido | `ServiceNow/N-BEATS` (Ventana 2) |
| `SalesforceResearch/GIFT-Eval` | Corregido e incluido | `SalesforceAIResearch/gift-eval` (Ventana 2) |
| `awslabs/deepar` | Fusionado con entrada existente | La implementación oficial vive dentro de `awslabs/gluonts`; sin entrada propia (Ventana 2) |
| `yitschn/nettransformer` | Descartado y cerrado | API core 404; la búsqueda solo arroja proyectos no relacionados (Ventana 2) |
| `Nixtla/time-fm` | Descartado y cerrado | API core 404; `Nixtla/timefm` también 404 (Ventana 2) |
| `blue-yeti/proft` | Descartado y cerrado | API core 404; la búsqueda solo arroja proyectos FTP como ProFTPD (Ventana 2) |

## Notas de exploración

- **Series temporales x juegos de múltiples jugadores y modelado de información**: seguir si los modelos base de series temporales podrían combinarse con el análisis de juegos, modelando la información de actividad dinámica de múltiples (o dos) jugadores; queda como nota de investigación a largo plazo y de evolución de herramientas.

## Notas de verificación

- Totales de la tabla completa: **18 entradas verificadas incluidas · 0 pendientes de verificación · 0 URLs duplicadas** (13 incluidas del Lote 1 + 5 añadidas en la recolección complementaria de la Ventana 2; `FEDformer`, `Crossformer` y `N-BEATS` se etiquetan `**[Archived]**` según la regla por no tener push nuevo en los últimos dos años, conservados como implementaciones oficiales históricamente importantes de sus papers).
- Ronda de inspección del 2026-12-03 (pruebas en vivo con script del responsable; pruebas anónimas directas a la API core de GitHub devolvieron 200 para 18/18): sin enlaces rotos, sin renombres, sin cambios de licencia; los contadores de estrellas y las fechas de push se actualizaron a los valores medidos en esta ronda. El booleano `archived` oficial de GitHub para `FEDformer`/`Crossformer`/`N-BEATS` es ahora false, pero los tres siguen con último push anterior al 2024-11-29, por lo que según la regla de la primera línea de esta lista (push con más de 2 años -> marcar `[Archived]`) las etiquetas se mantienen; el campo `archived` del audit JSON registra la semántica de esta lista y no el booleano de GitHub, y ambos significados se distinguen en `patrol_20261203.archive_semantics_note` del audit.
- Entrada de Hugging Face `google/timesfm-3.0-pytorch`: la conexión directa desde este host de ejecución a huggingface.co agotó el tiempo por contaminación DNS (no es un 4xx, no se juzga roto); su existencia se verificó en vivo mediante la API del espejo hf-mirror.com (public, time-series-forecasting, downloads 324815, license:other), y la instantánea se guardó en el directorio de evidencias de la inspección.
- Los metadatos medidos vía GitHub REST API, la comparación cruzada por doble canal y los registros de adjudicación de todas las entradas incluidas están en [`data/catalog-audit.json`](data/catalog-audit.json).
