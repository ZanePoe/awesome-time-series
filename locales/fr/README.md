# Awesome Time Series [![Awesome](https://awesome.re/badge.svg)](https://github.com/sindresorhus/awesome)

> Collection de ressources open source sur les modèles de séries temporelles (v1, intégrant le lot 1 et les décisions de la fenêtre 2 du 2026-11-29, soit **18 entrées vérifiées et incluses · 0 en attente de vérification**).
> Les étoiles, le langage, la licence et la date de push ont été vérifiés mot pour mot à partir des réponses mesurées de l'API REST de GitHub (voir [`data/catalog-audit.json`](data/catalog-audit.json)) ; `[Archived]` = dernier push antérieur au 2024-11-29 (plus de 2 ans). Cette liste est publiée sous CC0-1.0 ; chaque dépôt inclus reste soumis à sa propre licence open source.

🌐 [简体中文](../../README.md) · [English](../en/README.md) · [Español](../es/README.md) · **Français** · [हिन्दी](../hi/README.md)
## Contents

- [Modèles fondamentaux de séries temporelles](#modèles-fondamentaux-de-séries-temporelles)
- [Modèles de prévision à l'ère du Transformer (code officiel des articles)](#modèles-de-prévision-à-lère-du-transformer-code-officiel-des-articles)
- [Baselines classiques d'apprentissage profond et de statistiques](#baselines-classiques-dapprentissage-profond-et-de-statistiques)
- [Boîtes à outils et frameworks matures](#boîtes-à-outils-et-frameworks-matures)
- [Benchmarks d'évaluation](#benchmarks-dévaluation)
- [Corrections des biais de mémoire et candidats clos](#corrections-des-biais-de-mémoire-et-candidats-clos)
- [Notes d'exploration](#notes-dexploration)
- [Notes de vérification](#notes-de-vérification)

## Modèles fondamentaux de séries temporelles

- [google-research/timesfm](https://github.com/google-research/timesfm) — TimesFM : modèle fondamental de séries temporelles pré-entraîné de Google Research ([Hugging Face: google/timesfm-3.0-pytorch](https://huggingface.co/google/timesfm-3.0-pytorch)) — ⭐ 35945 · `Python` · `Apache-2.0` · push 2026-11-13
- [amazon-science/chronos-forecasting](https://github.com/amazon-science/chronos-forecasting) — Chronos : modèle de prévision de séries temporelles pré-entraîné (meilleur résultat réel en recherche, biais du hint d'origine `amazon/` corrigé) — ⭐ 6392 · `Python` · `Apache-2.0` · push 2026-11-30
- [KimMeen/Time-LLM](https://github.com/KimMeen/Time-LLM) — Time-LLM (ICLR 2024) : implémentation officielle de la prévision de séries temporelles par reprogrammation de grands modèles de langage (vérifiée et incluse lors de la fenêtre 2, biais du hint d'origine `KimJangmin/` corrigé) — ⭐ 2724 · `Python` · `Apache-2.0` · push 2025-10-15
- [SalesforceAIResearch/uni2ts](https://github.com/SalesforceAIResearch/uni2ts) — Unified Training of Universal Time Series Forecasting Transformers (implémentation officielle de Moirai par Salesforce) — ⭐ 1635 · `Jupyter Notebook` · `Apache-2.0` · push 2026-06-02
- [time-series-foundation-models/lag-llama](https://github.com/time-series-foundation-models/lag-llama) — Lag-Llama : modèle fondamental pour la prévision probabiliste de séries temporelles (meilleur résultat réel en recherche, biais du hint d'origine corrigé) — ⭐ 1605 · `Python` · `Apache-2.0` · push 2025-06-06
- [Time-MoE/Time-MoE](https://github.com/Time-MoE/Time-MoE) — Time-MoE : modèle fondamental de séries temporelles Mixture of Experts de plusieurs dizaines de milliards de paramètres, ICLR 2025 Spotlight, implémentation officielle — ⭐ 1013 · `Python` · `Apache-2.0` · push 2026-03-21
- [moment-timeseries-foundation-model/moment](https://github.com/moment-timeseries-foundation-model/moment) — MOMENT, famille ouverte de modèles fondamentaux pour séries temporelles, ICML'24 — ⭐ 886 · `TypeScript` · `MIT` · push 2026-02-10

## Modèles de prévision à l'ère du Transformer (code officiel des articles)

- [thuml/iTransformer](https://github.com/thuml/iTransformer) — iTransformer : Inverted Transformers Are Effective for Time Series Forecasting, ICLR 2024 Spotlight, implémentation officielle — ⭐ 2255 · `Python` · `MIT` · push 2025-07-17
- [MAZiqing/FEDformer](https://github.com/MAZiqing/FEDformer) — FEDformer : Frequency Enhanced Decomposed Transformer (implémentation officielle ICML 2022, vérifiée et incluse lors de la fenêtre 2, biais du hint d'origine `Liyuming0620/` corrigé) — ⭐ 818 · `Python` · `MIT` · push 2023-08-16 **[Archived]**
- [Thinklab-SJTU/Crossformer](https://github.com/Thinklab-SJTU/Crossformer) — Crossformer : Transformer de prévision multivariée pour séries temporelles exploitant les dépendances inter-dimensionnelles (implémentation officielle ICLR 2023, vérifiée et incluse lors de la fenêtre 2, biais du hint d'origine `Elrickczz/` corrigé) — ⭐ 717 · `Python` · `Apache-2.0` · push 2023-12-01 **[Archived]**

## Baselines classiques d'apprentissage profond et de statistiques

- [ServiceNow/N-BEATS](https://github.com/ServiceNow/N-BEATS) — N-BEATS (initié par ServiceNow Research issu de Element AI) : implémentation officielle du modèle neuronal de référence pour la prévision univariée de séries temporelles (confirmé par test ciblé du cœur de l'API lors de la fenêtre 2, biais du hint d'origine `service-now-research/` corrigé) — ⭐ 614 · `Python` · `NOASSERTION` · push 2022-08-08 **[Archived]**
- Note : `awslabs/deepar` n'existe pas, vérification faite, sous forme de dépôt officiel indépendant ; l'implémentation officielle de DeepAR se trouve historiquement dans `awslabs/gluonts` ci-dessous, sans entrée distincte.

## Boîtes à outils et frameworks matures

- [thuml/Time-Series-Library](https://github.com/thuml/Time-Series-Library) — Bibliothèque complète de modèles avancés de séries temporelles profondes (TSlib) — ⭐ 13145 · `Python` · `MIT` · push 2026-04-18
- [sktime/sktime](https://github.com/sktime/sktime) — Framework unifié d'apprentissage automatique pour séries temporelles — ⭐ 10114 · `Python` · `BSD-3-Clause` · push 2026-12-02
- [unit8co/darts](https://github.com/unit8co/darts) — Bibliothèque conviviale de prévision de séries temporelles et de détection d'anomalies — ⭐ 9612 · `Python` · `Apache-2.0` · push 2026-11-24
- [awslabs/gluonts](https://github.com/awslabs/gluonts) — Probabilistic time series modeling in Python (avec les implémentations officielles DeepAR et autres) — ⭐ 5268 · `Python` · `Apache-2.0` · push 2026-10-13
- [Nixtla/statsforecast](https://github.com/Nixtla/statsforecast) — Bibliothèque rapide de prévision par modèles statistiques et économétriques — ⭐ 5004 · `Python` · `Apache-2.0` · push 2026-11-23
- [Nixtla/neuralforecast](https://github.com/Nixtla/neuralforecast) — Bibliothèque évolutive et conviviale d'algorithmes de prévision par réseaux de neurones — ⭐ 4332 · `Python` · `Apache-2.0` · push 2026-12-02

## Benchmarks d'évaluation

- [SalesforceAIResearch/gift-eval](https://github.com/SalesforceAIResearch/gift-eval) — GIFT-Eval : dépôt officiel du benchmark général d'évaluation de la prévision de séries temporelles de Salesforce AI Research (vérifié et inclus lors de la fenêtre 2, biais du hint d'origine `SalesforceResearch/` corrigé) — ⭐ 286 · `Jupyter Notebook` · `Apache-2.0` · push 2026-12-02

## Corrections des biais de mémoire et candidats clos

Les entrées ci-dessous ont toutes été soumises, lors de deux tours (lot 1 du 2026-11-27 et fenêtre 2 du 2026-11-29), à une double vérification par deux canaux indépendants et à un test direct du cœur de l'API ; elles sont toutes résolues ou écartées et clôturées (en attente de vérification = 0) :

| Hint mémoire d'origine | Décision | Dépôt canonique mesuré / description |
| --- | --- | --- |
| `amazon/chronos-forecasting` | Corrigé et inclus | `amazon-science/chronos-forecasting` |
| `TimeSeriesFoundation/Lag-Llama` | Corrigé et inclus | `time-series-foundation-models/lag-llama` |
| `Gemma?/moment` | Corrigé et inclus | `moment-timeseries-foundation-model/moment` |
| `aion-ai/TSlib` | Corrigé et inclus | `thuml/Time-Series-Library` |
| `unit8company/darts` | Corrigé et inclus | `unit8co/darts` |
| `KimJangmin/Time-LLM` | Corrigé et inclus | `KimMeen/Time-LLM` (fenêtre 2) |
| `Elrickczz/Crossformer` | Corrigé et inclus | `Thinklab-SJTU/Crossformer` (fenêtre 2) |
| `Liyuming0620/FEDformer` | Corrigé et inclus | `MAZiqing/FEDformer` (fenêtre 2) |
| `service-now-research/N-BEATS` | Corrigé et inclus | `ServiceNow/N-BEATS` (fenêtre 2) |
| `SalesforceResearch/GIFT-Eval` | Corrigé et inclus | `SalesforceAIResearch/gift-eval` (fenêtre 2) |
| `awslabs/deepar` | Fusionné dans l'entrée existante | Implémentation officielle dans `awslabs/gluonts`, pas d'entrée distincte (fenêtre 2) |
| `yitschn/nettransformer` | Écarté et clôturé | Cœur de l'API : 404, la recherche ne renvoie que des projets non pertinents (fenêtre 2) |
| `Nixtla/time-fm` | Écarté et clôturé | Cœur de l'API : 404, `Nixtla/timefm` renvoie aussi 404 (fenêtre 2) |
| `blue-yeti/proft` | Écarté et clôturé | Cœur de l'API : 404, la recherche ne renvoie que des projets FTP tels que ProFTPD (fenêtre 2) |

## Notes d'exploration

- **Direction séries temporelles × modélisation informationnelle des jeux à plusieurs joueurs** : suivre la question « les modèles fondamentaux de séries temporelles peuvent-ils être combinés à l'analyse des jeux pour modéliser l'activité dynamique des multiples joueurs ou des deux parties », consignée comme note de recherche à long terme et d'évolution des outils.

## Notes de vérification

- Total cumulé du tableau : **18 entrées vérifiées et incluses · 0 en attente de vérification · 0 URL dupliquée** (13 incluses au lot 1 + 5 supplémentaires collectées et incluses en fenêtre 2 ; parmi elles, `FEDformer`, `Crossformer` et `N-BEATS`, sans nouveau push depuis près de deux ans, sont marqués `**[Archived]**` selon la règle et conservés comme implémentations historiques officielles majeures des articles).
- Tournée d'inspection du 2026-12-03 (tests scriptés du responsable, test direct anonyme du cœur de l'API de GitHub, 18/18 en retour 200) : aucun lien mort, aucun renommage, aucun changement de licence ; les étoiles et les dates de push ont été actualisées aux valeurs mesurées lors de cette tournée. Le booléen `archived` officiel de GitHub pour `FEDformer`/`Crossformer`/`N-BEATS` est désormais false, mais leurs derniers push restent antérieurs au 2024-11-29, si bien que la mention est maintenue selon la règle énoncée en première ligne de cette liste (push > 2 ans, marquer `[Archived]`) ; le champ `archived` du JSON d'audit enregistre la règle de cette liste et non le booléen de GitHub, les deux sémantiques étant distinguées dans `patrol_20261203.archive_semantics_note` de l'audit.
- Entrée Hugging Face `google/timesfm-3.0-pytorch` : la connexion directe à huggingface.co depuis cet hôte d'exécution expire à cause d'une pollution DNS (pas de 4xx, non jugé mort) ; son existence a été constatée par test réel via l'API du miroir hf-mirror.com (public, time-series-forecasting, downloads 324815, license:other), l'instantané est archivé dans le répertoire des preuves d'inspection.
- Les métadonnées mesurées via l'API REST de GitHub pour toutes les entrées incluses, la comparaison croisée par deux canaux et les décisions de rendu figurent dans [`data/catalog-audit.json`](data/catalog-audit.json).
