# Awesome Time Series [![Awesome](https://awesome.re/badge.svg)](https://github.com/sindresorhus/awesome)

> टाइम सीरीज़ मॉडलों के ओपन-सोर्स संसाधनों का संग्रह: फ़ाउंडेशन मॉडल, Transformer-युग पूर्वानुमान मॉडल, क्लासिक डीप व सांख्यिकीय बेसलाइन, परिपक्व टूलबॉक्स व फ़्रेमवर्क, मूल्यांकन बेंचमार्क और अन्वेषण नोट्स।
> `[Archived]` = दीर्घकालिक अनदेखी। यह सूची CC0-1.0 के तहत प्रकाशित है; प्रत्येक शामिल रिपॉज़िटरी अपनी स्वयं की ओपन-सोर्स लाइसेंस का पालन करता है।

🌐 [简体中文](../../README.md) · [English](../en/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · **हिन्दी**
## Contents

- [समय-श्रेणी आधार मॉडल](#समय-श्रेणी-आधार-मॉडल)
- [Transformer युग के पूर्वानुमान मॉडल (पेपर का आधिकारिक कोड)](#transformer-युग-के-पूर्वानुमान-मॉडल-पेपर-का-आधिकारिक-कोड)
- [क्लासिक डीप लर्निंग और सांख्यिकीय बेसलाइन](#क्लासिक-डीप-लर्निंग-और-सांख्यिकीय-बेसलाइन)
- [परिपक्व टूलकिट और फ्रेमवर्क](#परिपक्व-टूलकिट-और-फ्रेमवर्क)
- [मूल्यांकन बेचमार्क](#मूल्यांकन-बेचमार्क)
- [अन्वेषण नोट](#अन्वेषण-नोट)

## समय-श्रेणी आधार मॉडल

- [google-research/timesfm](https://github.com/google-research/timesfm) — TimesFM: Google Research का पूर्व-प्रशिक्षित समय-श्रेणी आधार मॉडल ([Hugging Face: google/timesfm-3.0-pytorch](https://huggingface.co/google/timesfm-3.0-pytorch)) — ⭐ 35945 · `Python` · `Apache-2.0` · push 2026-11-13
- [amazon-science/chronos-forecasting](https://github.com/amazon-science/chronos-forecasting) — Chronos पूर्व-प्रशिक्षित समय-श्रेणी पूर्वानुमान मॉडल (खोज में वास्तविक शीर्ष HIT, मूल hint `amazon/` का पूर्वाग्रह सुधारा गया) — ⭐ 6392 · `Python` · `Apache-2.0` · push 2026-11-30
- [KimMeen/Time-LLM](https://github.com/KimMeen/Time-LLM) — Time-LLM (ICLR 2024): बड़े भाषा मॉडलों के reprogramming से समय-श्रेणी पूर्वानुमान का आधिकारिक कार्यान्वयन (विंडो 2 में सत्यापित कर शामिल किया गया, मूल hint `KimJangmin/` का पूर्वाग्रह सुधारा गया) — ⭐ 2724 · `Python` · `Apache-2.0` · push 2025-10-15
- [SalesforceAIResearch/uni2ts](https://github.com/SalesforceAIResearch/uni2ts) — Unified Training of Universal Time Series Forecasting Transformers (Salesforce Moirai का आधिकारिक कार्यान्वयन) — ⭐ 1635 · `Jupyter Notebook` · `Apache-2.0` · push 2026-06-02
- [time-series-foundation-models/lag-llama](https://github.com/time-series-foundation-models/lag-llama) — Lag-Llama: प्रायिकतापूर्ण समय-श्रेणी पूर्वानुमान के लिए आधार मॉडल (खोज में वास्तविक शीर्ष HIT, मूल hint का पूर्वाग्रह सुधारा गया) — ⭐ 1605 · `Python` · `Apache-2.0` · push 2025-06-06
- [Time-MoE/Time-MoE](https://github.com/Time-MoE/Time-MoE) — Time-MoE: दसों अरब मापदंडों वाला Mixture of Experts समय-श्रेणी आधार मॉडल, ICLR 2025 Spotlight का आधिकारिक कार्यान्वयन — ⭐ 1013 · `Python` · `Apache-2.0` · push 2026-03-21
- [moment-timeseries-foundation-model/moment](https://github.com/moment-timeseries-foundation-model/moment) — MOMENT खुले समय-श्रेणी आधार मॉडलों का परिवार, ICML'24 — ⭐ 886 · `TypeScript` · `MIT` · push 2026-02-10

## Transformer युग के पूर्वानुमान मॉडल (पेपर का आधिकारिक कोड)

- [thuml/iTransformer](https://github.com/thuml/iTransformer) — iTransformer: Inverted Transformers Are Effective for Time Series Forecasting, ICLR 2024 Spotlight का आधिकारिक कार्यान्वयन — ⭐ 2255 · `Python` · `MIT` · push 2025-07-17
- [MAZiqing/FEDformer](https://github.com/MAZiqing/FEDformer) — FEDformer: Frequency Enhanced Decomposed Transformer (ICML 2022 का आधिकारिक कार्यान्वयन, विंडो 2 में सत्यापित कर शामिल किया गया, मूल hint `Liyuming0620/` का पूर्वाग्रह सुधारा गया) — ⭐ 818 · `Python` · `MIT` · push 2023-08-16 **[Archived]**
- [Thinklab-SJTU/Crossformer](https://github.com/Thinklab-SJTU/Crossformer) — Crossformer: आयामों के पार की निर्भरताओं का उपयोग करने वाला बहुचर समय-श्रेणी पूर्वानुमान Transformer (ICLR 2023 का आधिकारिक कार्यान्वयन, विंडो 2 में सत्यापित कर शामिल किया गया, मूल hint `Elrickczz/` का पूर्वाग्रह सुधारा गया) — ⭐ 717 · `Python` · `Apache-2.0` · push 2023-12-01 **[Archived]**

## क्लासिक डीप लर्निंग और सांख्यिकीय बेसलाइन

- [ServiceNow/N-BEATS](https://github.com/ServiceNow/N-BEATS) — N-BEATS (Element AI से आरंभ हुई ServiceNow Research द्वारा): एकचर समय-श्रेणी पूर्वानुमान के लिए न्यूरल बेसलाइन मॉडल का आधिकारिक कार्यान्वयन (विंडो 2 में कोर API के लक्षित वास्तविक परीक्षण से पुष्टि, मूल hint `service-now-research/` का पूर्वाग्रह सुधारा गया) — ⭐ 614 · `Python` · `NOASSERTION` · push 2022-08-08 **[Archived]**
- नोट: सत्यापन पर `awslabs/deepar` का कोई स्वतंत्र आधिकारिक रिपॉज़िटरी मौजूद नहीं पाया गया; DeepAR का आधिकारिक कार्यान्वयन पारंपरिक रूप से नीचे `awslabs/gluonts` में है, इसलिए अलग प्रविष्टि नहीं दी गई।

## परिपक्व टूलकिट और फ्रेमवर्क

- [thuml/Time-Series-Library](https://github.com/thuml/Time-Series-Library) — उन्नत गहन समय-श्रेणी मॉडलों की समग्र लाइब्रेरी (TSlib) — ⭐ 13145 · `Python` · `MIT` · push 2026-04-18
- [sktime/sktime](https://github.com/sktime/sktime) — समय-श्रेणी मशीन लर्निंग के लिए एकीकृत framework — ⭐ 10114 · `Python` · `BSD-3-Clause` · push 2026-12-02
- [unit8co/darts](https://github.com/unit8co/darts) — उपयोग में आसान समय-श्रेणी पूर्वानुमान और विसंगति पहचान लाइब्रेरी — ⭐ 9612 · `Python` · `Apache-2.0` · push 2026-11-24
- [awslabs/gluonts](https://github.com/awslabs/gluonts) — Probabilistic time series modeling in Python (आधिकारिक DeepAR आदि कार्यान्वयन शामिल) — ⭐ 5268 · `Python` · `Apache-2.0` · push 2026-10-13
- [Nixtla/statsforecast](https://github.com/Nixtla/statsforecast) — सांख्यिकीय एवं परिमाणात्मक-अर्थशास्त्र मॉडलों की तेज़ पूर्वानुमान लाइब्रेरी — ⭐ 5004 · `Python` · `Apache-2.0` · push 2026-11-23
- [Nixtla/neuralforecast](https://github.com/Nixtla/neuralforecast) — विस्तार-योग्य, उपयोग में आसान न्यूरल नेटवर्क पूर्वानुमान एल्गोरिदम लाइब्रेरी — ⭐ 4332 · `Python` · `Apache-2.0` · push 2026-12-02

## मूल्यांकन बेचमार्क

- [SalesforceAIResearch/gift-eval](https://github.com/SalesforceAIResearch/gift-eval) — GIFT-Eval: Salesforce AI Research के सार्वभौमिक समय-श्रेणी पूर्वानुमान मूल्यांकन बेचमार्क का आधिकारिक रिपॉज़िटरी (विंडो 2 में सत्यापित कर शामिल किया गया, मूल hint `SalesforceResearch/` का पूर्वाग्रह सुधारा गया) — ⭐ 286 · `Jupyter Notebook` · `Apache-2.0` · push 2026-12-02

## अन्वेषण नोट

- **समय-श्रेणी × बहु-खिलाड़ी गेम सूचना मॉडलिंग दिशा**: « क्या समय-श्रेणी आधार मॉडलों को गेम विश्लेषण से जोड़ा जा सकता है, ताकि गेम के पक्षकारों/दोनों पक्षों की गतिशील गतिविधि जानकारी के आधार पर मॉडलिंग की जा सके » पर नज़र रखें; इसे दीर्घकालिक अनुसंधान और टूल विकास की अन्वेषण-नोट दिशा के रूप में सूचीबद्ध किया गया है।
