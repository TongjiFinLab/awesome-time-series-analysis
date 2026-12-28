# Awesome Time Series Analysis

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![License: Apache 2.0](https://img.shields.io/badge/License-Apache%202.0-green.svg)](LICENSE)
[![Contributions welcome](https://img.shields.io/badge/Contributions-welcome-green?logo=mercadopago&logoColor=white)](https://github.com/TongjiFinLab/awesome-time-series-analysis/pulls)
[![Entries](https://img.shields.io/badge/Entries-284-blue.svg)](#-paper-list)

A curated list of papers on **large language models for time series analysis**, covering forecasting, classification, anomaly detection, and imputation.

[Browse all 284 entries](docs/catalog.md) · [Download CSV](docs/catalog.csv) · [Compare models](docs/systems.md) · [Look up references](docs/references.md) · [BibTeX](docs/references.bib)

## 📢 News

🚩 **2026-12** - [Table 4](docs/coverage.md#reading-table-4) presents 12 paired results for forecasting, classification, anomaly detection and imputation. [FinMamba](docs/references.md#ref-30) now links to the CIKM 2026 proceedings.

🚩 **2026-12** - The [Figure 4 guide](docs/applications.md) lists 39 studies across 18 rows. Each row links at least two papers and explains how each uses an LLM.

🚩 **2026-12** - The [model index](docs/systems.md) groups systems by the role of the language model. Each entry links to the paper and distinguishes code, scripts and independent implementations. See [scope and source notes](docs/coverage.md).

🚩 **2026-01** - 📄 Read our [TechRxiv preprint (v2)](https://doi.org/10.36227/techrxiv.176703979.99494698/v2) (or the [earlier October 2025 PDF](papers/Large_Language_Models_for_Time_Series_Analysis__Methodologies__Applications__and_Emerging_Challenges.pdf)), **Large Language Models for Time Series Analysis: Methodologies, Applications, and Emerging Challenges**. The figures below follow the updated taxonomy and use the [new reference numbers](docs/references.md). The earlier PDF retains its original numbering.

🚩 Contributions are welcome. Please [open an issue](https://github.com/TongjiFinLab/awesome-time-series-analysis/issues) or submit a pull request to suggest a paper or correct a classification.

<div align="center">
  <img src="./figs/framework.png" alt="Survey overview of time series tasks, model families, LLM roles, applications, and open challenges." width="100%" />
  <p><em><strong>Figure 1.</strong> Section 2 gives the four task equations. Section 3 groups workflows by the role of the language model. Sections 4 and 5 cover applications and open challenges.</em></p>
</div>

## 💡 Introduction

- [Paper list](#-paper-list)
  - [Surveys and Position Papers](#surveys-and-position-papers)
  - [Benchmarks and Datasets](#benchmarks-and-datasets)
  - [Time Series Foundation Models](#time-series-foundation-models)
  - [LLM4TS](#llm4ts)
    - [Direct Inference Engines](#direct-inference-engines)
    - [Static Feature Enhancers](#static-feature-enhancers)
    - [Dynamic Task Controllers](#dynamic-task-controllers)
    - [Time Series Agents and Reasoning](#time-series-agents-and-reasoning)
    - [Language and Multimodal Models](#language-and-multimodal-models)
  - [Applications](#applications)
    - [Finance](#finance)
    - [Traffic and Mobility](#traffic-and-mobility)
    - [Energy and Climate](#energy-and-climate)
    - [Healthcare and Industry](#healthcare-and-industry)
  - [Reliability and Evaluation](#reliability-and-evaluation)
  - [Related Methods and Tools](#related-methods-and-tools)
    - [Time Series Models and Learning Methods](#time-series-models-and-learning-methods)
    - [Graphs and Financial Networks](#graphs-and-financial-networks)
    - [Reinforcement Learning](#reinforcement-learning)
    - [Generative Models](#generative-models)
    - [Quantitative Research Tools](#quantitative-research-tools)
- [Citation](#-citation)

<div align="center">
  <img src="./figs/role_arch.png" alt="Architectures for direct inference, static feature enhancement, and dynamic task control." width="100%" />
  <p><em><strong>Figure 3.</strong> An LLM can generate predictions directly, supply features to a separate predictor, or construct a graph or select tools in a feedback loop.</em></p>
</div>

[Technical pipelines](#time-series-foundation-models) · [Applications](#applications) · [References by number](docs/references.md)

## 📚 Paper list

This list includes the [150 survey references](docs/references.md) and 134 additional papers and resources. The dates in brackets follow the reading list. When the bibliography uses a different year, the cited edition is linked separately.

### Surveys and Position Papers

- [2026/06] The Landscape of Agentic Time Series Systems: Architectures, Reliability, and Frontiers. [[paper](https://github.com/TROUBADOUR000/Awesome-Agentic-Time-Series/blob/main/The%20Landscape%20of%20Agentic%20Time%20Series%20Systems.pdf)] [[list](https://github.com/TROUBADOUR000/Awesome-Agentic-Time-Series)]
- [2025/09] A Survey of Reasoning and Agentic Systems in Time Series with Large Language Models. [[paper](https://arxiv.org/abs/2509.11575)] [[list](https://github.com/blacksnail789521/Time-Series-Reasoning-Survey)]
- [2025/08] Harnessing Vision Models for Time Series Analysis: A Survey. [[paper](https://www.ijcai.org/proceedings/2025/1178.pdf)] [[list](https://github.com/D2I-Group/awesome-vision-time-series)]
- [2025/07] Graph Deep Learning for Time Series Forecasting. [[paper](https://doi.org/10.1145/3742784)] [[metadata](https://api.crossref.org/works/10.1145/3742784)]
- [2025/05] A Survey of Explainable Artificial Intelligence (XAI) in Financial Time Series Forecasting. [[paper](https://doi.org/10.1145/3729531)] [[metadata](https://api.crossref.org/works/10.1145/3729531)]
- [2025/04] Foundation Models for Time Series: A Survey. [[paper](https://arxiv.org/abs/2504.04011)] [[PDF](https://arxiv.org/pdf/2504.04011)]
- [2025/03] Empowering Time Series Analysis with Synthetic Data: A Survey. [[paper](https://arxiv.org/abs/2503.11411)] [[PDF](https://arxiv.org/pdf/2503.11411)]
- [2025/03] From Deep Learning to LLMs: A survey of AI in Quantitative Investment. [[paper](https://arxiv.org/abs/2503.21422)] [[PDF](https://arxiv.org/pdf/2503.21422)]
- [2025/01] Data-Driven Stock Forecasting Models Based on Neural Networks: A Review. [[paper](https://doi.org/10.1016/j.inffus.2024.102616)] [[metadata](https://api.crossref.org/works/10.1016/j.inffus.2024.102616)]
- [2025/01] Graph Neural Networks for Financial Fraud Detection: A Review. [[paper](https://doi.org/10.1007/s11704-024-40474-y)] [[metadata](https://api.crossref.org/works/10.1007/s11704-024-40474-y)]
- [2024/08] Empowering time series analysis with large language models: a survey. [[paper](https://doi.org/10.24963/ijcai.2024/895)] [[list](https://github.com/UConn-DSIS/Empowering-Time-Series-Analysis-with-LLM)]
- [2024/08] Foundation Models for Time Series Analysis: A Tutorial and Survey. [[paper](https://doi.org/10.1145/3637528.3671451)] [[reference](docs/references.md#ref-18)]
- [2024/08] Large Language Model Agent in Financial Trading: A Survey. [[paper](https://arxiv.org/abs/2408.06361)] [[PDF](https://arxiv.org/pdf/2408.06361)]
- [2024/05] Empowering Time Series Analysis with Foundation Models: A Comprehensive Survey. [[paper](https://arxiv.org/abs/2405.02358)] [[PDF](https://arxiv.org/pdf/2405.02358)] · [Cited edition 2027](docs/references.md#ref-16)
- [2023/11] A Survey on Hallucination in Large Language Models: Principles, Taxonomy, Challenges, and Open Questions. [[paper](https://arxiv.org/abs/2311.05232)] [[PDF](https://arxiv.org/pdf/2311.05232)] · [Cited edition 2025](docs/references.md#ref-146)
- [2023/10] Large Models for Time Series and Spatio-Temporal Data: A Survey and Outlook. [[paper](https://arxiv.org/abs/2310.10196)] [[list](https://github.com/qingsongedu/Awesome-TimeSeries-SpatioTemporal-LM-LLM)] · [Cited edition 2026](docs/references.md#ref-17)
- [2023/02] Generative Adversarial Networks in Time Series: A Systematic Literature Review. [[paper](https://doi.org/10.1145/3559540)] [[metadata](https://api.crossref.org/works/10.1145/3559540)]
- [2023/02] Time Series Compression Survey. [[paper](https://doi.org/10.1145/3560814)] [[metadata](https://api.crossref.org/works/10.1145/3560814)]
- [2022/12] Deep Learning for Time Series Forecasting: Tutorial and Literature Survey. [[paper](https://doi.org/10.1145/3533382)] [[metadata](https://api.crossref.org/works/10.1145/3533382)]
- [2022/12] Stock Market Prediction via Deep Learning Techniques: A Survey. [[paper](https://arxiv.org/abs/2212.12717)] [[PDF](https://arxiv.org/pdf/2212.12717)]

### Benchmarks and Datasets

- [2026/09] A Comprehensive and Practical Benchmark for Financial Time Series Forecasting. [[paper](https://doi.org/10.1007/s11704-026-51064-5)] [[arXiv](https://arxiv.org/abs/2502.18834)] [[benchmark](https://github.com/TongjiFinLab/FinTSB)]
- [2026/08] FinVerse: Financial Time-Series Benchmark Toward A More Realistic Evaluation for Financial Time-series Forecasting. [[paper](https://arxiv.org/abs/2608.03259)] [[leaderboard](https://huggingface.co/spaces/LG-AI-Research/FinVerse)]
- [2026/01] TSRBench: A Comprehensive Multi-Task Multi-Modal Time Series Reasoning Benchmark for Generalist Models. [[paper](https://arxiv.org/abs/2601.18744)] [[benchmark](https://github.com/tianyi-lab/TSRBench)]
- [2025/12] Beyond Knowledge to Agency: Evaluating Expertise, Autonomy, and Integrity in Finance with CNFinBench. [[paper](https://doi.org/10.1145/3770855.3817482)] [[benchmark](https://github.com/open-compass/CNFinBench)] · [Cited edition 2026](docs/references.md#ref-95)
- [2024/12] FinBen: A holistic financial benchmark for large language models. [[paper](https://proceedings.neurips.cc/paper_files/paper/2024/hash/adb1d9fa8be4576d28703b396b82ba1b-Abstract-Datasets_and_Benchmarks_Track.html)] [[benchmark](https://github.com/The-FinAI/FinBen)]
- [2024/12] TaskBench: Benchmarking Large Language Models for Task Automation. [[paper](https://proceedings.neurips.cc/paper_files/paper/2024/hash/085185ea97db31ae6dcac7497616fd3e-Abstract.html)] [[benchmark](https://github.com/microsoft/JARVIS/tree/main/taskbench)]
- [2024/10] GIFT-Eval: A Benchmark for General Time Series Forecasting Model Evaluation. [[paper](https://arxiv.org/abs/2410.10393)] [[benchmark](https://github.com/SalesforceAIResearch/gift-eval)]
- [2024/06] LTSM-Bundle: A Toolbox and Benchmark on Large Language Models for Time Series Forecasting. [[paper](https://arxiv.org/abs/2406.14045)] [[code](https://github.com/datamllab/ltsm)]
- [2024/06] Time-MMD: Multi-Domain Multimodal Dataset for Time Series Analysis. [[paper](https://arxiv.org/abs/2406.08627)] [[data](https://github.com/AdityaLab/Time-MMD)]
- [2024/03] TFB: Towards Comprehensive and Fair Benchmarking of Time Series Forecasting Methods. [[paper](https://arxiv.org/abs/2403.20150)] [[benchmark](https://github.com/decisionintelligence/TFB)]

### Time Series Foundation Models

<div align="center">
  <img src="./figs/technical_pipeline.png" alt="How lightweight models, time series foundation models and language models process the same input." width="100%" />
  <p><em><strong>Figure 2.</strong> How lightweight models, time series foundation models and language models process the same input.</em></p>
</div>

- [2026/09] Bridging Distribution Gaps in Time Series Foundation Model Pretraining With Prototype-Guided Normalization. [[paper](https://doi.org/10.1109/TNNLS.2026.3673975)] [[metadata](https://api.crossref.org/works/10.1109/tnnls.2026.3673975)]
- [2026/03] Timer-S1: A Billion-Scale Time Series Foundation Model with Serial Scaling. [[paper](https://arxiv.org/abs/2603.04791)] [[model](https://huggingface.co/bytedance-research/Timer-S1)]
- [2026/02] Reverso: Efficient Time Series Foundation Models for Zero-shot Forecasting. [[paper](https://arxiv.org/abs/2602.17634)] [[code](https://github.com/shinfxh/reverso)]
- [2025/11] Moirai 2.0: When Less Is More for Time Series Forecasting. [[paper](https://arxiv.org/abs/2511.11698)] [[code](https://github.com/SalesforceAIResearch/uni2ts)] [[model](https://huggingface.co/Salesforce/moirai-2.0-R-small)]
- [2025/10] Chronos-2: From Univariate to Universal Forecasting. [[paper](https://arxiv.org/abs/2510.15821)] [[code](https://github.com/amazon-science/chronos-forecasting)]
- [2025/10] MetaIndux-TS: Frequency-Aware AIGC Foundation Model for Industrial Time Series. [[paper](https://doi.org/10.1109/TNNLS.2025.3577203)] [[metadata](https://api.crossref.org/works/10.1109/tnnls.2025.3577203)]
- [2025/10] Xihe: Scalable Zero-Shot Time Series Learner via Hierarchical Interleaved Block Attention. [[paper](https://arxiv.org/abs/2510.21795)] [[PDF](https://arxiv.org/pdf/2510.21795)]
- [2025/09] Aurora: Towards Universal Generative Multimodal Time Series Forecasting. [[paper](https://arxiv.org/abs/2509.22295)] [[code](https://github.com/decisionintelligence/Aurora)]
- [2025/09] KAIROS: Toward Adaptive and Parameter-Efficient Time Series Foundation Models. [[paper](https://arxiv.org/abs/2509.25826)] [[code](https://github.com/foundation-model-research/Kairos)]
- [2025/09] TimeRAF: Retrieval-Augmented Foundation Model for Zero-Shot Time Series Forecasting. [[paper](https://doi.org/10.1109/TKDE.2025.3579137)] [[code](https://github.com/hwanyu112/TimeRAF)]
- [2025/07] AdaPTS: Adapting Univariate Foundation Models to Probabilistic Multivariate Time Series Forecasting. [[paper](https://icml.cc/virtual/2025/poster/43518)] [[code](https://github.com/abenechehab/AdaPTS)]
- [2025/07] Are Time Series Foundation Models Ready for Zero-Shot Forecasting? [[paper](https://icml.cc/virtual/2025/47480)] [[record](docs/catalog.md#item-42)]
- [2025/07] ELF: Lightweight Online Adaptation for Time Series Foundation Model Forecasts. [[paper](https://icml.cc/virtual/2025/poster/44485)] [[record](docs/catalog.md#item-43)]
- [2025/07] In-Context Fine-Tuning for Time-Series Foundation Models. [[paper](https://icml.cc/virtual/2025/poster/43707)] [[reference](docs/references.md#ref-42)]
- [2025/07] WaveToken: Enhancing Foundation Models for Time Series Forecasting via Wavelet-based Tokenization. [[paper](https://icml.cc/virtual/2025/poster/46131)] [[record](docs/catalog.md#item-45)]
- [2025/05] Toto: Time Series Optimized Transformer for Observability. [[paper](https://arxiv.org/abs/2505.14766)] [[code](https://github.com/DataDog/toto)]
- [2025/03] ChronosX: Adapting Pretrained Time Series Models with Exogenous Variables. [[paper](https://arxiv.org/abs/2503.12107)] [[code](https://github.com/amazon-science/chronos-forecasting/tree/chronosx)]
- [2025/01] TimeHF: Billion-Scale Time Series Models Guided by Human Feedback. [[paper](https://arxiv.org/abs/2501.15942)] [[PDF](https://arxiv.org/pdf/2501.15942)]
- [2024/11] TimeGPT in load forecasting: A large time series model perspective. [[paper](https://www.sciencedirect.com/science/article/pii/S0306261924023572)] [[reference](docs/references.md#ref-123)] · [Cited edition 2025](docs/references.md#ref-123)
- [2024/10] Moirai-MoE: Empowering Time Series Foundation Models with Sparse Mixture of Experts. [[paper](https://arxiv.org/abs/2410.10469)] [[code](https://github.com/SalesforceAIResearch/uni2ts)] · [Cited edition 2025](docs/references.md#ref-40)
- [2024/09] Time-MoE: Billion-Scale Time Series Foundation Models with Mixture of Experts. [[paper](https://arxiv.org/abs/2409.16040)] [[code](https://github.com/Time-MoE/Time-MoE)] · [Cited edition 2025](docs/references.md#ref-39)
- [2024/09] TimeDiT: General-purpose Diffusion Transformers for Time Series Foundation Model. [[paper](https://arxiv.org/abs/2409.02322)] [[PDF](https://arxiv.org/pdf/2409.02322)]
- [2024/07] Timer: Generative Pre-Trained Transformers Are Large Time Series Models. [[paper](https://proceedings.mlr.press/v235/liu24cb.html)] [[code](https://github.com/thuml/Large-Time-Series-Model)]
- [2024/03] Chronos: Learning the Language of Time Series. [[paper](https://openreview.net/forum?id=gerNCVqqtR)] [[arXiv](https://arxiv.org/abs/2403.07815)] [[code](https://github.com/amazon-science/chronos-forecasting)] [[Chronos-Bolt](https://huggingface.co/amazon/chronos-bolt-base)]
- [2024/02] MOMENT: A Family of Open Time-Series Foundation Models. [[paper](https://arxiv.org/abs/2402.03885)] [[code](https://github.com/moment-timeseries-foundation-model/moment)]
- [2024/02] Unified Training of Universal Time Series Forecasting Transformers. [[paper](https://arxiv.org/abs/2402.02592)] [[code](https://github.com/SalesforceAIResearch/uni2ts)]
- [2023/10] A decoder-only foundation model for time-series forecasting. [[paper](https://openreview.net/forum?id=jn2iTJas6h)] [[arXiv](https://arxiv.org/abs/2310.10688)] [[code](https://github.com/google-research/timesfm/)] [[TimesFM 2.0](https://huggingface.co/google/timesfm-2.0-500m-pytorch)] · [Cited edition 2024](docs/references.md#ref-36)
- [2023/10] Lag-Llama: Towards Foundation Models for Probabilistic Time Series Forecasting. [[paper](https://arxiv.org/abs/2310.08278)] [[workshop](https://mlanthology.org/neuripsw/2023/rasul2023neuripsw-lagllama/)] [[code](https://github.com/time-series-foundation-models/lag-llama)]
- [2023/10] TimeGPT-1. [[paper](https://arxiv.org/abs/2310.03589)] [[code](https://github.com/Nixtla/nixtla)]
- [2023/07] ClimaX: A foundation model for weather and climate. [[paper](https://proceedings.mlr.press/v202/nguyen23a.html)] [[code](https://github.com/microsoft/ClimaX)]

### LLM4TS

#### Direct Inference Engines

- [2025/12] Delving into Large Language Models for Effective Time-Series Anomaly Detection. [[paper](https://proceedings.neurips.cc/paper_files/paper/2025/hash/950a34c7b107111570077078e1b5b8ef-Abstract-Conference.html)] [[code](https://github.com/junwoopark92/LLM-TSAD)]
- [2025/07] LAST SToP for Modeling Asynchronous Time Series. [[paper](https://proceedings.mlr.press/v267/gupta25a.html)] [[status](docs/systems.md#model-57)]
- [2025/07] Time-RA: Towards Time Series Reasoning for Anomaly Diagnosis with LLM Feedback. [[paper](https://arxiv.org/abs/2507.15066)] [[code](https://github.com/yyysjz1997/Time-RA)] · [Cited edition 2026](docs/references.md#ref-62)
- [2025/04] Can LLMs Understand Time Series Anomalies? [[paper](https://proceedings.iclr.cc/paper_files/paper/2025/hash/05774fb74e863308c4b460c9f49f6918-Abstract-Conference.html)] [[code](https://github.com/Rose-STL-Lab/AnomLLM)]
- [2024/12] ChatTS: Aligning Time Series with LLMs via Synthetic Data for Enhanced Understanding and Reasoning. [[paper](https://doi.org/10.14778/3742728.3742735)] [[code](https://github.com/NetManAIOps/ChatTS)] · [Cited edition 2025](docs/references.md#ref-56)
- [2024/11] TableTime: Reformulating Time Series Classification as Training-Free Table Understanding with Large Language Models. [[paper](https://arxiv.org/abs/2411.15737)] [[code](https://github.com/realwangjiahao/TableTime)] · [Cited edition 2025](docs/references.md#ref-59)
- [2024/07] Multi-Patch Prediction: Adapting Language Models for Time Series Representation Learning. [[paper](https://proceedings.mlr.press/v235/bian24a.html)] [[code](https://github.com/yxbian23/aLLM4TS)]
- [2024/07] S²IP-LLM: Semantic Space Informed Prompt Learning with LLM for Time Series Forecasting. [[paper](https://proceedings.mlr.press/v235/pan24c.html)] [[code](https://github.com/panzijie825/S2IP-LLM)]
- [2024/06] MedualTime: A Dual-Adapter Language Model for Medical Time Series-Text Multimodal Learning. [[paper](https://ijcai.org/proceedings/2025/880)] [[code](https://github.com/start2020/MedualTime)] · [Cited edition 2025](docs/references.md#ref-53)
- [2024/02] AutoTimes: Autoregressive time series forecasters via large language models. [[paper](https://arxiv.org/abs/2402.02370)] [[code](https://github.com/thuml/AutoTimes)]
- [2023/11] GATGPT: A Pre-trained Large Language Model with Graph Attention Network for Spatiotemporal Imputation. [[paper](https://arxiv.org/abs/2311.14332)] [[PDF](https://arxiv.org/pdf/2311.14332)] [[status](docs/systems.md#model-55)]
- [2023/10] Large Language Models Are Zero-Shot Time Series Forecasters. [[paper](https://arxiv.org/abs/2310.07820)] [[code](https://github.com/ngruver/llmtime)]
- [2023/10] TEMPO: Prompt-Based Generative Pre-Trained Transformer for Time Series Forecasting. [[paper](https://arxiv.org/abs/2310.04948)] [[code](https://github.com/DC-research/TEMPO)] · [Cited edition 2024](docs/references.md#ref-51)
- [2023/10] Time-LLM: Time Series Forecasting by Reprogramming Large Language Models. [[paper](https://arxiv.org/abs/2310.01728)] [[code](https://github.com/KimMeen/Time-LLM)] · [Cited edition 2024](docs/references.md#ref-13)
- [2023/10] UniTime: A Language-Empowered Unified Model for Cross-Domain Time Series Forecasting. [[paper](https://arxiv.org/abs/2310.09751)] [[code](https://github.com/liuxu77/UniTime)] · [Cited edition 2024](docs/references.md#ref-48)
- [2023/08] LLM4TS: Aligning Pre-Trained LLMs as Data-Efficient Time-Series Forecasters. [[paper](https://arxiv.org/abs/2308.08469)] [[code](https://github.com/blacksnail789521/LLM4TS)] · [Cited edition 2025](docs/references.md#ref-45)
- [2023/08] TEST: Text Prototype Aligned Embedding to Activate LLM's Ability for Time Series. [[paper](https://arxiv.org/abs/2308.08241)] [[code](https://github.com/SCXsunchenxi/TEST)] · [Cited edition 2024](docs/references.md#ref-52)
- [2023/08] Where Would I Go Next? Large Language Models as Human Mobility Predictors. [[paper](https://arxiv.org/abs/2308.15197)] [[code](https://github.com/xlwang233/LLM-Mob)]
- [2023/02] One fits all: Power general time series analysis by pretrained LM. [[paper](https://arxiv.org/abs/2302.11939)] [[code](https://github.com/DAMO-DI-ML/NeurIPS2023-One-Fits-All)]
- [2023/01] Transfer Knowledge from Natural Language to Electrocardiography: Can We Detect Cardiovascular Disease Through Language Models? [[paper](https://arxiv.org/abs/2301.09017)] [[code](https://github.com/Jielin-Qiu/Transfer_Knowledge_from_Language_to_ECG)]

#### Static Feature Enhancers

- [2025/12] TRACE: Grounding Time Series in Context for Multimodal Embedding and Retrieval. [[paper](https://proceedings.neurips.cc/paper_files/paper/2025/hash/03adea6231459e2aab0a68d0aa19793a-Abstract-Conference.html)] [[code](https://github.com/Graph-and-Geometric-Learning/TRACE-Multimodal-TSEncoder)]
- [2025/05] Forging Time Series with Language: A Large Language Model Approach to Synthetic Data Generation. [[paper](https://arxiv.org/abs/2505.17103)] [[PDF](https://arxiv.org/pdf/2505.17103)] [[code](https://research.ibm.com/publications/forging-time-series-with-language-a-large-language-model-approach-to-synthetic-data-generation)]
- [2024/08] Large Language Model Guided Knowledge Distillation for Time Series Anomaly Detection. [[paper](https://ijcai.org/proceedings/2024/239)] [[status](docs/systems.md#model-69)]
- [2024/06] TimeCMA: Towards LLM-Empowered Multivariate Time Series Forecasting via Cross-Modality Alignment. [[paper](https://arxiv.org/abs/2406.01638)] [[code](https://github.com/ChenxiLiu-HNU/TimeCMA)] · [Cited edition 2025](docs/references.md#ref-68)
- [2023/12] Can brain signals reveal inner alignment with human languages? [[paper](https://aclanthology.org/2023.findings-emnlp.120/)] [[code](https://github.com/Jielin-Qiu/EEG_Language_Alignment)]
- [2023/11] TENT: Connect Language Models with IoT Sensors for Zero-Shot Activity Recognition. [[paper](https://doi.org/10.1109/TMC.2025.3650710)] [[PDF](https://arxiv.org/pdf/2311.08245)] [[status](docs/systems.md#model-65)] · [Cited edition 2026](docs/references.md#ref-65)
- [2023/09] ETP: Learning Transferable ECG Representations via ECG-Text Pre-Training. [[paper](https://doi.org/10.1109/ICASSP48485.2024.10446742)] [[PDF](https://arxiv.org/pdf/2309.07145)] [[status](docs/systems.md#model-64)] · [Cited edition 2024](docs/references.md#ref-64)
- [2023/03] Frozen Language Model Helps ECG Zero-Shot Learning. [[paper](https://proceedings.mlr.press/v227/li24a.html)] [[arXiv](https://arxiv.org/abs/2303.12311)] [[unofficial](https://github.com/ranxiao/METS)] [[status](docs/systems.md#model-63)] · [Cited edition 2024](docs/references.md#ref-63)

#### Dynamic Task Controllers

- [2025/12] TimeXL: Explainable Multi-modal Time Series Prediction with LLM-in-the-Loop. [[paper](https://proceedings.neurips.cc/paper_files/paper/2025/hash/c5433ab4056ca58db67be4578c384cba-Abstract-Conference.html)] [[status](docs/systems.md#model-74)]
- [2025/07] DualSG: A Dual-Stream Explicit Semantic-Guided Multivariate Time Series Forecasting Framework. [[paper](https://arxiv.org/abs/2507.21830)] [[code](https://github.com/BenchCouncil/DualSG)]
- [2024/12] TradingAgents: Multi-Agents LLM Financial Trading Framework. [[paper](https://arxiv.org/abs/2412.20138)] [[code](https://github.com/TauricResearch/TradingAgents)] · [Cited edition 2025](docs/references.md#ref-75)
- [2024/10] TS-Reasoner: Domain-Oriented Time Series Inference Agents for Reasoning and Automated Analysis. [[paper](https://arxiv.org/abs/2410.04047)] [[code](https://github.com/wen-ye-xwz/TS-Reasoner)] · [Cited edition 2026](docs/references.md#ref-73)
- [2024/03] Graph Generation Powered with LLMs for Boosting Multivariate Time-Series Representation Learning. [[paper](https://arxiv.org/abs/2403.03645)] [[PDF](https://arxiv.org/pdf/2403.03645)] [[status](docs/systems.md#model-71)]

#### Time Series Agents and Reasoning

- [2026/09] Self-Evolving Time-Series Forecasting Agents with Episodic Memory and Online Policy Learning. [[paper](https://arxiv.org/abs/2609.32689)] [[PDF](https://arxiv.org/pdf/2609.32689)]
- [2026/09] When Tomorrow Becomes Today: Self-Evolving Policies for Agentic Time-Series Forecasting. [[paper](https://arxiv.org/abs/2609.24862)] [[PDF](https://arxiv.org/pdf/2609.24862)]
- [2026/07] LLM as Forecasting Planner: Training-Free Text Conditioning for Time-Series Foundation Models. [[paper](https://arxiv.org/abs/2607.24892)] [[PDF](https://arxiv.org/pdf/2607.24892)]
- [2026/05] FinSTaR: Towards Financial Reasoning with Time Series Reasoning Models. [[paper](https://arxiv.org/abs/2605.03460)] [[code](https://github.com/seunghan96/FinSTaR)]
- [2026/05] KairosAgent: Agentic Time Series Forecasting with Fused Semantic Reasoning. [[paper](https://arxiv.org/abs/2605.30002)] [[PDF](https://arxiv.org/pdf/2605.30002)]
- [2025/05] Can Slow-thinking LLMs Reason Over Time? Empirical Studies in Time Series Forecasting. [[paper](https://arxiv.org/abs/2505.24511)] [[code](https://github.com/ustc-time-series/TimeReasoner)]
- [2025/05] Time-R1: Towards Comprehensive Temporal Reasoning in LLMs. [[paper](https://arxiv.org/abs/2505.13508)] [[code](https://github.com/ulab-uiuc/Time-R1)]
- [2024/12] FinCon: A Synthesized LLM Multi-Agent System with Conceptual Verbal Reinforcement for Enhanced Financial Decision Making. [[paper](https://proceedings.neurips.cc/paper_files/paper/2024/hash/f7ae4fe91d96f50abc2211f09b6a7e49-Abstract-Conference.html)] [[code](https://github.com/The-FinAI/FinCon)]
- [2024/03] Enhancing Anomaly Detection in Financial Markets with an LLM-based Multi-Agent Framework. [[paper](https://arxiv.org/abs/2403.19735)] [[PDF](https://arxiv.org/pdf/2403.19735)]
- [2023/12] Language models can improve event prediction by few-shot abductive reasoning. [[paper](https://proceedings.neurips.cc/paper_files/paper/2023/file/5e5fd18f863cbe6d8ae392a93fd271c9-Paper-Conference.pdf)] [[record](docs/catalog.md#item-103)]

#### Language and Multimodal Models

- [2026/12] Adapting LLMs to Time Series Forecasting via Temporal Heterogeneity Modeling and Representation Alignment. [[paper](https://ieeexplore.ieee.org/document/11826336/)]
- [2026/10] ChronoScribe: Semantic-Numerical Specialization for Instruction-Driven Time Series Forecasting. [[paper](https://arxiv.org/abs/2610.16345)] [[code](https://github.com/Thekigs/ChronoScribe)]
- [2026/09] CTRL: Control-Based Time Series Forecasting with LLM-Guided Residual Learning. [[paper](https://arxiv.org/abs/2609.23257)] [[project](https://github.com/mfriendly/CTRL)]
- [2026/09] OpenTSLM TeeMoE: A Unified Time-Series Language Model for Forecasting, Contextual Prediction, and Reasoning. [[paper](https://arxiv.org/abs/2609.40265)] [[code](https://github.com/OpenTSLM/OpenTSLM-TeeMoE)]
- [2026/09] TimeBraid: Unifying Time Series and Language for Understanding and Forecasting. [[paper](https://arxiv.org/abs/2609.29792)] [[code](https://github.com/CharonWangg/TimeBraid)]
- [2026/05] Rethinking Post-Training Recipes for Multimodal Time-Series Forecasting. [[paper](https://arxiv.org/abs/2605.29401)] [[PDF](https://arxiv.org/pdf/2605.29401)]
- [2026/02] Rethinking the Role of LLMs in Time Series Forecasting. [[paper](https://arxiv.org/abs/2602.14744)] [[code](https://github.com/EIT-NLP/LLM4TSF)]
- [2026/01] AV2TS: A Multivariate Time Series Modeling Framework for Audio-Visual Segmentation. [[paper](https://doi.org/10.1109/TMM.2026.3654457)] [[metadata](https://api.crossref.org/works/10.1109/tmm.2026.3654457)]
- [2025/08] FreqLLM: Frequency-Aware Large Language Models for Time Series Forecasting. [[paper](https://www.ijcai.org/proceedings/2025/377)] [[code](https://github.com/biya0105/FreqLLM)]
- [2025/08] LLM-TPF: Multiscale Temporal Periodicity-Semantic Fusion LLMs for Time Series Forecasting. [[paper](https://www.ijcai.org/proceedings/2025/671)] [[code](https://github.com/switchsky/LLM-TPF)]
- [2025/08] OccamVTS: Distilling Vision Models to 1% Parameters for Time Series Forecasting. [[paper](https://arxiv.org/abs/2508.01727)] [[code](https://github.com/sisuolv/OccamVTS)]
- [2025/08] SE-LLM: Semantic-Enhanced Time-Series Forecasting via Large Language Models. [[paper](https://arxiv.org/abs/2508.07697)] [[weights](https://github.com/LH325/SE-LLM)]
- [2025/08] UniCast: A Unified Framework for Instance-Conditioned Multimodal Time-Series Forecasting. [[paper](https://arxiv.org/abs/2508.11954)] [[PDF](https://arxiv.org/pdf/2508.11954)]
- [2025/07] LangTime: A Language-Guided Unified Model for Time Series Forecasting with Proximal Policy Optimization. [[paper](https://proceedings.mlr.press/v267/niu25e.html)] [[code](https://github.com/niuwz/LangTime)]
- [2025/06] VLM4TS: Harnessing Vision-Language Models for Time Series Anomaly Detection. [[paper](https://arxiv.org/abs/2506.06836)] [[code](https://github.com/ZLHe0/VLM4TS)]
- [2025/04] TimeCAP: Learning to contextualize, augment, and predict time series events with large language model agents. [[paper](https://ojs.aaai.org/index.php/AAAI/article/view/33989/36144)] [[code](https://github.com/geon0325/TimeCAP)]
- [2025/02] Language knowledge-assisted representation learning for skeleton-based action recognition. [[paper](https://ieeexplore.ieee.org/document/10891636)] [[metadata](https://api.crossref.org/works/10.1109/tmm.2025.3543034)]
- [2024/11] LLM-ABBA: Understanding Time Series via Symbolic Approximation. [[paper](https://doi.org/10.1109/TSP.2026.3662011)] [[arXiv](https://arxiv.org/abs/2411.18506)]
- [2024/08] LST-Prompt: Large Language Models as Zero-Shot Time Series Forecasters by Long-Short-Term Prompting. [[paper](https://aclanthology.org/2024.findings-acl.466.pdf)] [[code](https://github.com/AdityaLab/lstprompt)]
- [2024/03] GPT4MTS: Prompt-based Large Language Model for Multimodal Time-series Forecasting. [[paper](https://ojs.aaai.org/index.php/AAAI/article/view/30383)] [[record](docs/catalog.md#item-123)]
- [2023/12] PromptCast: A New Prompt-based Learning Paradigm for Time Series Forecasting. [[paper](https://doi.org/10.1109/TKDE.2023.3342137)] [[code](https://github.com/cruiseresearchgroup/PISA-PromptCast)] · [Cited edition 2024](docs/references.md#ref-143)

### Applications

<div align="center">
  <img src="./figs/application.png" alt="The 18 rows group 39 studies that directly use LLMs by the questions they address in finance, traffic, energy, healthcare and industry." width="100%" />
  <p><em><strong>Figure 4.</strong> The 18 rows group 39 studies that directly use LLMs by the questions they address in finance, traffic, energy, healthcare and industry.</em></p>
</div>

[Explore Figure 4 by task and follow each citation](docs/applications.md)

#### Finance

- [2026/10] Financial news sentiment meets market data: A large language model-based approach to stock price prediction. [[paper](https://doi.org/10.1016/j.ins.2026.123711)] [[reference](docs/references.md#ref-87)]
- [2026/07] Cognitive Alpha Mining via LLM-Driven Code-Based Evolution. [[paper](https://aclanthology.org/2026.acl-long.538/)]
- [2026/06] AgentPEN: A Prediction-Explanation Network for Sequential Stock Movement via LLMs and Recurrent Generation. [[paper](https://www.jmlr.org/papers/v27/25-2175.html)] [[data](https://github.com/Shuqi-li/AgentPEN-US)]
- [2026/05] A hybrid framework of large language models and transformer networks for multimodal stock movement prediction. [[paper](https://doi.org/10.1016/j.engappai.2026.115736)]
- [2026/04] ExPred: Explainable stock movement prediction via hybrid reflection and direct preference hierarchical optimization. [[paper](https://doi.org/10.1016/j.artint.2026.104539)]
- [2026/03] Integrative stock price trend prediction via hierarchical LLM text processing and patch-based transformer with co-attention. [[paper](https://doi.org/10.1016/j.eswa.2025.130441)] [[reference](docs/references.md#ref-88)]
- [2025/12] FinMem: A Performance-Enhanced LLM Trading Agent With Layered Memory and Character Design. [[paper](https://ieeexplore.ieee.org/document/11112648/)] [[reference](docs/references.md#ref-91)]
- [2025/11] Enhancing large language models for bitcoin time series forecasting. [[paper](https://www.sciencedirect.com/science/article/pii/S0950705125014881)]
- [2025/07] Dual Adaptation of Time-Series Foundation Models for Financial Forecasting. [[paper](https://icml.cc/virtual/2025/47503)] [[record](docs/catalog.md#item-133)]
- [2025/07] INVESTORBENCH: A Benchmark for Financial Decision-Making Tasks with LLM-based Agent. [[paper](https://aclanthology.org/2025.acl-long.126/)] [[reference](docs/references.md#ref-90)]
- [2025/05] R&D-Agent-Quant: A Multi-Agent Framework for Data-Centric Factors and Model Joint Optimization. [[paper](https://proceedings.neurips.cc/paper_files/paper/2025/hash/ac5c2b6e423883cbcacbcccf88491b78-Abstract-Datasets_and_Benchmarks_Track.html)] [[arXiv](https://arxiv.org/abs/2505.15155)] [[code](https://github.com/microsoft/RD-Agent)]
- [2025/02] Retrieval-augmented Large Language Models for Financial Time Series Forecasting. [[paper](https://arxiv.org/abs/2502.05878)] [[PDF](https://arxiv.org/pdf/2502.05878)]
- [2024/12] CausalStock: Deep End-to-end Causal Discovery for News-driven Multi-stock Movement Prediction. [[paper](https://proceedings.neurips.cc/paper_files/paper/2024/hash/54d689d58fe54c92aee2d732fc49fca8-Abstract-Conference.html)]
- [2024/09] StockTime: A Time Series Specialized Large Language Model Architecture for Stock Price Prediction. [[paper](https://arxiv.org/abs/2409.08281)] [[PDF](https://arxiv.org/pdf/2409.08281)]
- [2024/07] Fine-Tuning Large Language Models for Stock Return Prediction Using Newsflow. [[paper](https://arxiv.org/abs/2407.18103)] [[PDF](https://arxiv.org/pdf/2407.18103)]
- [2024/05] Learning to generate explainable stock predictions using self-reflective large language models. [[paper](https://doi.org/10.1145/3589334.3645611)] [[code](https://github.com/koa-fin/sep)]
- [2024/03] Ploutos: Towards Interpretable Stock Movement Prediction with Financial Large Language Model. [[paper](https://arxiv.org/abs/2403.00782)] [[PDF](https://arxiv.org/pdf/2403.00782)]
- [2023/10] Integrating stock features and global information via large language models for enhanced stock return prediction. [[paper](https://arxiv.org/abs/2310.05627)] [[PDF](https://arxiv.org/pdf/2310.05627)]
- [2023/06] ChatGPT Informed Graph Neural Network for Stock Movement Prediction. [[paper](https://arxiv.org/abs/2306.03763)] [[code](https://github.com/ZihanChen1995/ChatGPT-GNN-StockPredict)]
- [2023/06] Temporal Data Meets LLM -- Explainable Financial Time Series Forecasting. [[paper](https://arxiv.org/abs/2306.11025)] [[PDF](https://arxiv.org/pdf/2306.11025)]
- [2023/04] Can ChatGPT Forecast Stock Price Movements? Return Predictability and Large Language Models. [[paper](https://arxiv.org/abs/2304.07619)] [[PDF](https://arxiv.org/pdf/2304.07619)]
- [2023/04] The Wall Street Neophyte: A Zero-Shot Analysis of ChatGPT Over MultiModal Stock Movement Prediction Challenges. [[paper](https://arxiv.org/abs/2304.05351)] [[PDF](https://arxiv.org/pdf/2304.05351)]
- [2023/01] Leveraging Vision-Language Models for Granular Market Change Prediction. [[paper](https://arxiv.org/abs/2301.10166)] [[PDF](https://arxiv.org/pdf/2301.10166)]

#### Traffic and Mobility

- [2026/12] A hybrid framework fusing large language models and kinematic trajectory model for physically plausible lane change trajectory prediction. [[paper](https://doi.org/10.1016/j.trc.2026.106215)]
- [2026/10] HiFTLLM-Rail: A Hierarchical Fine-Tuned LLM for Spatio-Temporal Forecasting in Urban Railway Transit Systems. [[paper](https://ieeexplore.ieee.org/document/11640895/)]
- [2026/09] ChatSUMO Agent: An LLM-Based Agent for Conversational Traffic Simulation in SUMO. [[paper](https://doi.org/10.1016/j.trc.2026.105759)] [[reference](docs/references.md#ref-106)]
- [2026/08] IMDM-PC: Incremental Multi-Scale Decomposition--Mixing with Physics Consistency for LLM-based ADS-B trajectory anomaly detection. [[paper](https://doi.org/10.1016/j.comnet.2026.112476)] [[reference](docs/references.md#ref-115)]
- [2026/07] Emergency Events Traffic Flow Forecasting Using Text-Prompt-Guided Multimodal Large Language Models. [[paper](https://doi.org/10.1109/TITS.2026.3672914)] [[metadata](https://api.crossref.org/works/10.1109/tits.2026.3672914)]
- [2026/07] Reasoning Over Space: Enabling Geographic Reasoning for LLM-Based Generative Next POI Recommendation. [[paper](https://aclanthology.org/2026.acl-long.332/)] [[reference](docs/references.md#ref-112)]
- [2026/06] Social Reasoning-Aware Trajectory Prediction via Multimodal Language Model. [[paper](https://ieeexplore.ieee.org/document/11045841/)] [[reference](docs/references.md#ref-113)]
- [2025/12] TPLLM: A Traffic Prediction Framework Based on Pretrained Large Language Models. [[paper](https://doi.org/10.1016/j.asoc.2025.113840)] [[reference](docs/references.md#ref-101)]
- [2025/11] LLM4PT: A large language model-based system for flexible and explainable public transit demand prediction. [[paper](https://doi.org/10.1016/j.cie.2025.111449)] [[reference](docs/references.md#ref-108)]
- [2025/11] SeMob: Semantic Synthesis for Dynamic Urban Mobility Prediction. [[paper](https://aclanthology.org/2025.emnlp-main.775/)] [[reference](docs/references.md#ref-110)]
- [2025/10] Edge Computing Enabled Large-Scale Traffic Flow Prediction with GPT in Intelligent Autonomous Transport System for 6G Network. [[paper](https://ieeexplore.ieee.org/document/10682107)] [[reference](docs/references.md#ref-100)]
- [2025/08] ST-LLM+: Graph Enhanced Spatio-Temporal Large Language Models for Traffic Prediction. [[paper](https://ieeexplore.ieee.org/document/11005661)] [[reference](docs/references.md#ref-98)]
- [2025/08] Towards Trajectory Anomaly Detection: a Fine-Grained and Noise-Resilient Framework. [[paper](https://doi.org/10.1145/3711896.3737164)] [[reference](docs/references.md#ref-114)]
- [2025/06] LLM-TFP: Integrating Large Language Models with Spatio-Temporal Features for Urban Traffic Flow Prediction. [[paper](https://www.sciencedirect.com/science/article/pii/S1568494625004855)] [[reference](docs/references.md#ref-99)]
- [2025/01] GPT4TFP: Spatio-temporal fusion large language model for traffic flow prediction. [[paper](https://www.sciencedirect.com/science/article/pii/S0925231225002346)] [[reference](docs/references.md#ref-102)]
- [2024/12] Embracing large language models in traffic flow forecasting. [[paper](https://arxiv.org/abs/2412.12201)] [[PDF](https://arxiv.org/pdf/2412.12201)]
- [2024/12] Towards explainable traffic flow prediction with large language models. [[paper](https://doi.org/10.1016/j.commtr.2024.100150)] [[code](https://github.com/Guoxs/xTP-LLM)]
- [2024/11] Mobility-LLM: Learning visiting intentions and travel preference from human mobility data with large language models. [[paper](https://proceedings.neurips.cc/paper_files/paper/2024/hash/3fb6c52aeb11e09053c16eabee74dd7b-Abstract-Conference.html)] [[PDF](https://arxiv.org/pdf/2411.00823)]
- [2024/09] Exploring large language models for human mobility prediction under public events. [[paper](https://www.sciencedirect.com/science/article/pii/S0198971524000826)] [[reference](docs/references.md#ref-109)]
- [2024/06] UrbanLLM: Autonomous Urban Activity Planning and Management with Large Language Models. [[paper](https://arxiv.org/abs/2406.12360)] [[code](https://github.com/JIANGYUE61610306/UrbanLLM/tree/main)]
- [2024/05] TrafficGPT: Viewing, processing and interacting with traffic foundation models. [[paper](https://www.sciencedirect.com/science/article/pii/S0967070X24000726)] [[code](https://github.com/lijlansg/TrafficGPT)]
- [2024/03] UrbanGPT: Spatio-Temporal Large Language Models. [[paper](https://doi.org/10.1145/3637528.3671578)] [[code](https://github.com/HKUDS/UrbanGPT)]
- [2024/02] UniST: A Prompt-Empowered Universal Model for Urban Spatio-Temporal Prediction. [[paper](https://arxiv.org/abs/2402.11838)] [[code](https://github.com/tsinghua-fib-lab/UniST)]
- [2024/01] How can large language models understand spatial-temporal data? [[paper](https://arxiv.org/abs/2401.14192)] [[PDF](https://arxiv.org/pdf/2401.14192)]
- [2024/01] Spatial-Temporal Large Language Model for Traffic Prediction. [[paper](https://arxiv.org/abs/2401.10134)] [[code](https://github.com/ChenxiLiu-HNU/ST-LLM)]
- [2022/11] Leveraging language foundation models for human mobility forecasting. [[paper](https://doi.org/10.1145/3557915.3561026)] [[reference](docs/references.md#ref-77)]
- [2021/08] TrafficBERT: Pre-trained model with large-scale data for long-range traffic flow forecasting. [[paper](https://www.sciencedirect.com/science/article/pii/S0957417421011179)] [[reference](docs/references.md#ref-104)]

#### Energy and Climate

- [2026/07] WeatherSyn: An Instruction Tuning MLLM For Weather Forecasting Report Generation. [[paper](https://proceedings.mlr.press/v306/zheng26j.html)]
- [2026/07] Explanation-Enhanced Federated Fine-Tuning of Large Language Models for Photovoltaic Power Forecasting. [[paper](https://ieeexplore.ieee.org/document/11359056/)]
- [2026/06] Counterfactual load forecasting with LLM-structured events and representation learning. [[paper](https://doi.org/10.1016/j.apenergy.2026.128554)]
- [2026/06] MeteorPred: A Meteorological Multimodal Large Model and Dataset for Severe Weather Event Prediction. [[paper](https://openaccess.thecvf.com/content/CVPR2026/html/Tang_MeteorPred_A_Meteorological_Multimodal_Large_Model_and_Dataset_for_Severe_CVPR_2026_paper.html)]
- [2026/05] PeakFocus: Bridging Peak Localization and Intensity Regression via a Unified Multi-Scale Framework for Electricity Load Forecasting. [[paper](https://arxiv.org/abs/2605.21550)] [[PDF](https://arxiv.org/pdf/2605.21550)] [[status](docs/catalog.md#item-178)]
- [2026/05] Weather-R1: Logically Consistent Reinforcement Fine-Tuning for Multimodal Reasoning in Meteorology. [[paper](https://doi.org/10.1109/icassp55912.2026.11462851)] [[code](https://github.com/Marcowky/Weather-R1)]
- [2026/05] OKG-LLM: Aligning Ocean Knowledge Graph With Observation Data via LLMs for Global Sea Surface Temperature Prediction. [[paper](https://ieeexplore.ieee.org/document/11434915/)] [[reference](docs/references.md#ref-129)]
- [2026/03] RSynLLM: A risk-aware routing mixture-of-experts large language model for multi-energy load forecasting in large-scale distribution networks. [[paper](https://doi.org/10.1016/j.apenergy.2025.127227)] [[reference](docs/references.md#ref-119)]
- [2026/03] News-Driven Load Forecasting: Generative Agents and Large Language Models for Unstructured Data and Event Analysis. [[paper](https://doi.org/10.1016/j.eng.2026.02.031)] [[reference](docs/references.md#ref-124)]
- [2026/03] Satellite-Text-Prompted Large Language Model for Photovoltaic Power Forecasting. [[paper](https://doi.org/10.1609/aaai.v40i45.41207)]
- [2026/02] Spatio-temporal data fusion framework based on large language model for enhanced prediction of electric vehicle charging demand in smart grid management. [[paper](https://www.sciencedirect.com/science/article/pii/S156625352500764X)] [[reference](docs/references.md#ref-120)]
- [2026/01] AutoLFM: A multi-agent LLM framework for automated building load forecasting. [[paper](https://link.springer.com/article/10.1007/s12273-025-1385-7)] [[reference](docs/references.md#ref-125)]
- [2025/12] RadarQA: Multi-modal Quality Analysis of Weather Radar Forecasts. [[paper](https://proceedings.neurips.cc/paper_files/paper/2025/hash/beb667eee2fecb594dc3154950ef7aa4-Abstract-Conference.html)] [[reference](docs/references.md#ref-126)]
- [2025/11] Zero-shot load forecasting for integrated energy systems: A large language model-based framework with multi-task learning. [[paper](https://doi.org/10.1016/j.neucom.2025.131288)] [[reference](docs/references.md#ref-122)]
- [2025/11] CLLMate: A Multimodal Benchmark for Weather and Climate Events Forecasting. [[paper](https://aclanthology.org/2025.emnlp-main.886/)]
- [2025/09] Empower pre-trained large language models for building-level load forecasting. [[paper](https://ieeexplore.ieee.org/document/10917006)] [[reference](docs/references.md#ref-121)]
- [2025/08] MMGPT4LF: Leveraging an optimized pre-trained GPT-2 model with multi-modal cross-attention for load forecasting. [[paper](https://www.sciencedirect.com/science/article/pii/S0306261925006956)] [[reference](docs/references.md#ref-118)]
- [2025/07] GLALLM: Adapting LLMs for spatio-temporal wind speed forecasting via global-local aware modeling. [[paper](https://www.sciencedirect.com/science/article/pii/S0950705125007853)] [[reference](docs/references.md#ref-131)]
- [2024/12] STELLM: Spatio-temporal enhanced pre-trained large language model for wind speed forecasting. [[paper](https://www.sciencedirect.com/science/article/pii/S030626192401417X)] [[reference](docs/references.md#ref-130)]
- [2024/12] From News to Forecast: Integrating Event Analysis in LLM-Based Time Series Forecasting with Reflection. [[paper](https://proceedings.neurips.cc/paper_files/paper/2024/hash/6aef8bffb372096ee73d98da30119f89-Abstract-Conference.html)]
- [2024/12] Personalized Adapter for Large Meteorology Model on Devices: Towards Weather Foundation Models. [[paper](https://proceedings.neurips.cc/paper_files/paper/2024/hash/9a2b834905136e2b67136df3183a9032-Abstract-Conference.html)]
- [2024/11] EF-LLM: Energy forecasting LLM with AI-assisted automation, enhanced sparse prediction, hallucination detection. [[paper](https://arxiv.org/abs/2411.00852)] [[PDF](https://arxiv.org/pdf/2411.00852)]
- [2024/06] A general framework for load forecasting based on pre-trained large language model. [[paper](https://arxiv.org/abs/2406.11336)] [[PDF](https://arxiv.org/pdf/2406.11336)]

#### Healthcare and Industry

- [2026/10] CausalDX: Diagnosing Long-Tail and Cascading Cloud Incidents With LLM-Guided Causal Reasoning. [[paper](https://ieeexplore.ieee.org/document/11646974/)] [[reference](docs/references.md#ref-140)]
- [2026/09] DTAgent: Dynamic Time-Series Agent for Industrial Anomaly Detection. [[paper](https://ieeexplore.ieee.org/document/11702802/)] [[reference](docs/references.md#ref-139)]
- [2026/09] Toward In-Depth Root Cause Localization for Microservices With Multi-Agent Recursion-of-Thought. [[paper](https://ieeexplore.ieee.org/document/11575089/)]
- [2026/07] Large language models are powerful electronic health record encoders. [[paper](https://doi.org/10.1038/s41746-026-02915-9)] [[reference](docs/references.md#ref-138)]
- [2026/05] TS-MLLM: A Multi-Modal Large Language Model-based Framework for Industrial Time-Series Big Data Analysis. [[paper](https://ieeexplore.ieee.org/document/11527082/)]
- [2026/05] LLM-Enhanced Failure Localization in Microservices: Integrating Multi-Modal Data and Expert Interpretation. [[paper](https://ieeexplore.ieee.org/document/11449471/)]
- [2026/04] Integrating large language models for enhanced predictive analytics in healthcare. [[paper](https://doi.org/10.1038/s41746-026-02572-y)] [[reference](docs/references.md#ref-137)]
- [2026/03] anyECG-chat: A Generalist ECG-MLLM for Flexible ECG Input and Multi-Task Understanding. [[paper](https://doi.org/10.1609/aaai.v40i1.37024)] [[reference](docs/references.md#ref-134)]
- [2026/03] Generalizable Seizure Prediction With LLMs: Converting EEG to Textual Representations. [[paper](https://ieeexplore.ieee.org/document/11098656/)]
- [2025/09] Recognizing Natural Images From EEG With Language-Guided Contrastive Learning. [[paper](https://ieeexplore.ieee.org/document/11015337/)] [[reference](docs/references.md#ref-133)]
- [2025/06] Large Language Model-Informed ECG Dual Attention Network for Heart Failure Risk Prediction. [[paper](https://ieeexplore.ieee.org/document/10858425/)] [[reference](docs/references.md#ref-132)]
- [2024/04] Foresight—a generative pretrained transformer for modelling of patient timelines using electronic health records: a retrospective modelling study. [[paper](https://pubmed.ncbi.nlm.nih.gov/38519155/)] [[reference](docs/references.md#ref-136)]
- [2023/06] Health system-scale language models are all-purpose prediction engines. [[paper](https://www.nature.com/articles/s41586-023-06160-y)] [[reference](docs/references.md#ref-135)]

### Reliability and Evaluation

A generated explanation can guide human review. To test its faithfulness, remove a cited input and check whether the prediction changes in the direction the explanation suggests. [Example and limitations](docs/coverage.md#checking-explanations)

- [2025/09] Bridging Past and Future: Distribution-Aware Alignment for Time Series Forecasting. [[paper](https://openreview.net/forum?id=pQzQfslqlD)] [[arXiv](https://arxiv.org/abs/2509.14181)] · [Cited edition 2026](docs/references.md#ref-141)
- [2025/06] Federated Reasoning LLMs: A Survey. [[paper](https://link.springer.com/article/10.1007/s11704-025-50480-3)] [[reference](docs/references.md#ref-144)]
- [2024/12] The Elephant in the Room: Towards a Reliable Time-Series Anomaly Detection Benchmark. [[paper](https://proceedings.neurips.cc/paper_files/paper/2024/hash/c3f3c690b7a99fba16d0efd35cb83b2c-Abstract-Datasets_and_Benchmarks_Track.html)] [[benchmark](https://github.com/TheDatumOrg/TSB-AD)]
- [2024/12] Time-FFM: Towards LM-empowered federated foundation model for time series forecasting. [[paper](https://proceedings.neurips.cc/paper_files/paper/2024/hash/abc1943857a42935ceacff03c524bb44-Abstract-Conference.html)] [[code](https://github.com/CityMind-Lab/NeurIPS24-Time-FFM)]
- [2024/06] Are language models actually useful for time series forecasting? [[paper](https://arxiv.org/abs/2406.16964)] [[PDF](https://arxiv.org/pdf/2406.16964)]
- [2024/05] CRITIC: Large Language Models Can Self-Correct with Tool-Interactive Critiquing. [[paper](https://proceedings.iclr.cc/paper_files/paper/2024/hash/fef126561bbf9d4467dbb8d27334b8fe-Abstract-Conference.html)] [[code](https://github.com/microsoft/ProphetNet/tree/master/CRITIC)]
- [2023/12] FActScore: Fine-grained Atomic Evaluation of Factual Precision in Long Form Text Generation. [[paper](https://aclanthology.org/2023.emnlp-main.741/)] [[code](https://github.com/shmsw25/FActScore)]
- [2021/09] Towards a Rigorous Evaluation of Time-Series Anomaly Detection. [[paper](https://arxiv.org/abs/2109.05257)] [[PDF](https://arxiv.org/pdf/2109.05257)] · [Cited edition 2022](docs/references.md#ref-84)

### Related Methods and Tools

#### Time Series Models and Learning Methods

- [2026/02] AdaWaveNet: Adaptive Wavelet Network for Non-stationary Time Series Forecasting via End-to-End Learning. [[paper](https://link.springer.com/article/10.1007/s44443-026-00537-5)] [[record](docs/catalog.md#item-218)]
- [2025/12] TFPS: Learning Pattern-Specific Experts for Time Series Forecasting Under Patch-level Distribution Shift. [[paper](https://neurips.cc/virtual/2025/poster/119258)] [[code](https://github.com/syrGitHub/TFPS)]
- [2025/04] Adaptive Multi-Scale Decomposition Framework for Time Series Forecasting. [[paper](https://ojs.aaai.org/index.php/AAAI/article/view/33908)] [[code](https://github.com/TROUBADOUR000/AMD)]
- [2025/04] MCI-GRU: Stock Prediction Model Based on Multi-Head Cross-Attention and Improved GRU. [[paper](https://doi.org/10.1016/j.neucom.2025.130168)] [[reference](docs/references.md#ref-22)]
- [2025/02] TimeDistill: Efficient Long-Term Time Series Forecasting with MLP via Cross-Architecture Distillation. [[paper](https://arxiv.org/abs/2502.15016)] [[code](https://github.com/LingFengGold/TimeDistill)]
- [2025/01] TimeFilter: Patch-Specific Spatial-Temporal Graph Filtration for Time Series Forecasting. [[paper](https://openreview.net/forum?id=490VcNtjh7)] [[arXiv](https://arxiv.org/abs/2501.13041)] [[code](https://github.com/TROUBADOUR000/TimeFilter)]
- [2024/12] DUET: Dual Clustering Enhanced Multivariate Time Series Forecasting. [[paper](https://arxiv.org/abs/2412.10859)] [[code](https://github.com/decisionintelligence/DUET)]
- [2024/10] TimeBridge: Non-Stationarity Matters for Long-term Time Series Forecasting. [[paper](https://arxiv.org/abs/2410.04442)] [[code](https://github.com/Hank0626/TimeBridge)] · [Cited edition 2025](docs/references.md#ref-142)
- [2024/09] LSR-IGRU: Stock Trend Prediction Based on Long Short-Term Relationships and Improved GRU. [[paper](https://arxiv.org/abs/2409.08282)] [[code](https://github.com/ZP1481616577/Baselines_LSR-IGRU)]
- [2024/03] CI-STHPAN: Pre-trained Attention Network for Stock Selection with Channel-Independent Spatio-Temporal Hypergraph. [[paper](https://ojs.aaai.org/index.php/AAAI/article/view/28770)] [[code](https://github.com/Harryx2019/CI-STHPAN)]
- [2024/03] MASTER: Market-Guided Stock Transformer for Stock Price Forecasting. [[paper](https://ojs.aaai.org/index.php/AAAI/article/view/27767)] [[code](https://github.com/SJTU-DMTai/MASTER)]
- [2024/02] Predicting stock market trends with self-supervised learning. [[paper](https://www.sciencedirect.com/science/article/pii/S0925231223011566)] [[metadata](https://api.crossref.org/works/10.1016/j.neucom.2023.127033)]
- [2023/10] iTransformer: Inverted Transformers Are Effective for Time Series Forecasting. [[paper](https://openreview.net/forum?id=JePfAI8fah)] [[arXiv](https://arxiv.org/abs/2310.06625)] [[code](https://github.com/thuml/iTransformer)] · [Cited edition 2024](docs/references.md#ref-8)
- [2023/07] Llama 2: Open foundation and fine-tuned chat models. [[paper](https://arxiv.org/abs/2307.09288)] [[model](https://huggingface.co/meta-llama/Llama-2-7b-hf)]
- [2023/03] GPT-4 technical report. [[paper](https://arxiv.org/abs/2303.08774)] [[project](https://openai.com/index/gpt-4-research/)]
- [2022/11] A Time Series is Worth 64 Words: Long-term Forecasting with Transformers. [[paper](https://openreview.net/forum?id=Jbdc0vTOcol)] [[arXiv](https://arxiv.org/abs/2211.14730)] [[code](https://github.com/yuqinie98/PatchTST)] · [Cited edition 2023](docs/references.md#ref-7)
- [2022/07] Deep Variational Graph Convolutional Recurrent Network for Multivariate Time Series Anomaly Detection. [[paper](https://proceedings.mlr.press/v162/chen22x.html)] [[reference](docs/references.md#ref-32)]
- [2022/05] Are transformers effective for time series forecasting? [[paper](https://arxiv.org/abs/2205.13504)] [[code](https://github.com/cure-lab/LTSF-Linear)] · [Cited edition 2023](docs/references.md#ref-4)
- [2022/04] Multi-scale Time Based Stock Appreciation Ranking Prediction via Price Co-movement Discrimination. [[paper](https://link.springer.com/chapter/10.1007/978-3-031-00129-1_39)] [[code](https://github.com/ECNU-CILAB/MPS)]
- [2022/04] Reversible Instance Normalization for Accurate Time-Series Forecasting Against Distribution Shift. [[paper](https://openreview.net/forum?id=cGDAkQo1C0p)] [[reference](docs/references.md#ref-34)]
- [2021/10] Graph-Guided Network for Irregularly Sampled Multivariate Time Series. [[paper](https://arxiv.org/abs/2110.05357)] [[code](https://github.com/mims-harvard/Raindrop)] · [Cited edition 2022](docs/references.md#ref-31)
- [2021/08] Filling the Gaps: Multivariate Time Series Imputation by Graph Neural Networks. [[paper](https://openreview.net/forum?id=kOu3-S3wJ7)] [[arXiv](https://arxiv.org/abs/2108.00298)] · [Cited edition 2022](docs/references.md#ref-33)
- [2021/06] LoRA: Low-Rank Adaptation of Large Language Models. [[paper](https://arxiv.org/abs/2106.09685)] [[code](https://github.com/microsoft/LoRA)] · [Cited edition 2022](docs/references.md#ref-78)
- [2021/06] SCINet: Time series modeling and forecasting with sample convolution and interaction. [[paper](https://arxiv.org/abs/2106.09305)] [[code](https://github.com/cure-lab/SCINet)] · [Cited edition 2022](docs/references.md#ref-6)
- [2021/05] Informer: Beyond efficient transformer for long sequence time-series forecasting. [[paper](https://ojs.aaai.org/index.php/AAAI/article/view/17325/17132)] [[code](https://github.com/zhouhaoyi/Informer2020)]
- [2019/06] BERT: Pre-training of Deep Bidirectional Transformers for Language Understanding. [[paper](https://aclanthology.org/N19-1423/)] [[code](https://github.com/google-research/bert)]
- [2017/06] Attention is all you need. [[paper](https://arxiv.org/abs/1706.03762)] [[PDF](https://arxiv.org/pdf/1706.03762)]
- [2016/09] WaveNet: A Generative Model for Raw Audio. [[paper](https://www.isca-archive.org/ssw_2016/vandenoord16_ssw.html)] [[full text](https://arxiv.org/pdf/1609.03499)]
- [2015/06] Time Series Analysis: Forecasting and Control. [[book](https://www.wiley.com/en-us/shop/general-introductory-statistics/time-series-analysis-forecasting-and-control-5th-edition-p-9781118675021)] [[reference](docs/references.md#ref-2)]
- [2014/12] Empirical evaluation of gated recurrent neural networks on sequence modeling. [[paper](https://arxiv.org/abs/1412.3555)] [[PDF](https://arxiv.org/pdf/1412.3555)]
- [1997/11] Long short-term memory. [[paper](https://pubmed.ncbi.nlm.nih.gov/9377276/)] [[reference](docs/references.md#ref-23)]
- [1995/08] Random decision forests. [[paper](https://doi.org/10.1109/ICDAR.1995.598994)] [[reference](docs/references.md#ref-3)]

#### Graphs and Financial Networks

- [2026/04] Credit and Power Co-evolution Modeling with Dynamic Graph Learning. [[paper](https://doi.org/10.1145/3774904.3792989)] [[reference](docs/references.md#ref-116)]
- [2025/09] Financial Time Series Prediction With Multi-Granularity Graph Augmented Learning. [[paper](https://www.computer.org/csdl/journal/tk/2025/11/11153061/29Qz685TuAU)] [[reference](docs/references.md#ref-29)]
- [2025/02] FinMamba: Market-Aware Graph Enhanced Multi-Level Mamba for Stock Movement Prediction. [[paper](https://doi.org/10.1145/3799682.3840638)] [[code](https://github.com/TROUBADOUR000/FinMamba)] [[preprint](https://arxiv.org/abs/2502.06707)] · [Cited edition 2026](docs/references.md#ref-30)
- [2024/08] Automatic De-Biased Temporal-Relational Modeling for Stock Investment Recommendation. [[paper](https://www.ijcai.org/proceedings/2024/221)] [[record](docs/catalog.md#item-253)]
- [2024/07] TCGPN: Temporal-Correlation Graph Pre-trained Network for Stock Forecasting. [[paper](https://arxiv.org/abs/2407.18519)] [[PDF](https://arxiv.org/pdf/2407.18519)]
- [2024/03] ECHO-GL: Earnings Calls-Driven Heterogeneous Graph Learning for Stock Movement Prediction. [[paper](https://ojs.aaai.org/index.php/AAAI/article/view/29305)] [[code](https://github.com/pupu0302/ECHOGL)]
- [2024/03] MDGNN: Multi-Relational Dynamic Graph Neural Network for Comprehensive and Dynamic Stock Investment Prediction. [[paper](https://ojs.aaai.org/index.php/AAAI/article/view/29381)] [[record](docs/catalog.md#item-256)]
- [2023/06] Temporal-Relational hypergraph tri-Attention networks for stock trend prediction. [[paper](https://www.sciencedirect.com/science/article/abs/pii/S0031320323004570)] [[code](https://github.com/lixiaojieff/HGTAN)]
- [2023/05] Temporal and Heterogeneous Graph Neural Network for Financial Time Series Prediction. [[paper](https://arxiv.org/abs/2305.08740)] [[code](https://github.com/TongjiFinLab/THGNN)] · [Cited edition 2022](docs/references.md#ref-28)
- [2023/04] Relational Temporal Graph Convolutional Networks for Ranking-Based Stock Prediction. [[paper](https://ieeexplore.ieee.org/document/10184655)] [[code](https://github.com/zhengzetao/RTGCN)]
- [2021/08] Accurate Multivariate Stock Movement Prediction via Data-Axis Transformer with Multi-Level Contexts. [[paper](https://doi.org/10.1145/3447548.3467297)] [[code](https://github.com/simonjisu/DTML-pytorch)]
- [2021/08] Financial Time Series Forecasting with Multi-Modality Graph Neural Network. [[paper](https://www.sciencedirect.com/science/article/pii/S003132032100399X)] [[code](https://github.com/finint/MAGNN)] · [Cited edition 2022](docs/references.md#ref-27)
- [2021/08] Hierarchical Adaptive Temporal-Relational Modeling for Stock Trend Prediction. [[paper](https://www.ijcai.org/proceedings/2021/508)] [[code](https://github.com/lixiaojieff/HGTAN)]
- [2021/02] REST: Relational Event-driven Stock Trend Forecasting. [[paper](https://arxiv.org/abs/2102.07372)] [[PDF](https://arxiv.org/pdf/2102.07372)]
- [2020/07] Knowledge Graph-based Event Embedding Framework for Financial Quantitative Investments. [[paper](https://dl.acm.org/doi/abs/10.1145/3397271.3401427)] [[metadata](https://api.crossref.org/works/10.1145/3397271.3401427)]
- [2013/06] Learning connections in financial time series. [[paper](https://proceedings.mlr.press/v28/ganeshapillai13.pdf)] [[abstract](https://proceedings.mlr.press/v28/ganeshapillai13.html)]

#### Reinforcement Learning

- [2024/10] Cross-contextual Sequential Optimization via Deep Reinforcement Learning for Algorithmic Trading. [[paper](https://dl.acm.org/doi/10.1145/3627673.3680101)] [[metadata](https://api.crossref.org/works/10.1145/3627673.3680101)]
- [2024/08] Asymmetric Graph-Based Deep Reinforcement Learning for Portfolio Optimization. [[paper](https://link.springer.com/chapter/10.1007/978-3-031-70378-2_11)] [[record](docs/catalog.md#item-267)]
- [2024/08] FreQuant: A Reinforcement-Learning based Adaptive Portfolio Optimization with Multi-frequency Decomposition. [[paper](https://dl.acm.org/doi/10.1145/3637528.3671668)] [[metadata](https://api.crossref.org/works/10.1145/3637528.3671668)]
- [2024/08] MacMic: Executing Iceberg Orders via Hierarchical Reinforcement Learning. [[paper](https://www.ijcai.org/proceedings/2024/0664.pdf)] [[record](docs/catalog.md#item-269)]
- [2024/08] NGDRL: A Dynamic News Graph-Based Deep Reinforcement Learning Framework for Portfolio Optimization. [[paper](https://link.springer.com/chapter/10.1007/978-981-97-5572-1_29)] [[record](docs/catalog.md#item-270)]
- [2024/06] MacroHFT: Memory Augmented Context-aware Reinforcement Learning On High Frequency Trading. [[paper](https://arxiv.org/abs/2406.14537)] [[code](https://github.com/ZONG0004/MacroHFT)]
- [2023/11] Reinforcement Learning with Maskable Stock Representation for Portfolio Management in Customizable Stock Pools. [[paper](https://arxiv.org/abs/2311.10801)] [[code](https://github.com/DVampire/EarnMore)]
- [2023/08] Efficient Continuous Space Policy Optimization for High-frequency Trading. [[paper](https://dl.acm.org/doi/abs/10.1145/3580305.3599813)] [[metadata](https://api.crossref.org/works/10.1145/3580305.3599813)]
- [2022/10] Optimal Action Space Search: An Effective Deep Reinforcement Learning Method for Algorithmic Trading. [[paper](https://dl.acm.org/doi/abs/10.1145/3511808.3557412)] [[code](https://github.com/ECNU-CILAB/OASS)]
- [2021/06] Learning Multiple Stock Trading Patterns with Temporal Routing Adaptor and Optimal Transport. [[paper](https://arxiv.org/abs/2106.12950)] [[code](https://github.com/microsoft/qlib/tree/main/examples/benchmarks/TRA)]

#### Generative Models

- [2025/04] DHMoE: Diffusion Generated Hierarchical Multi-Granular Expertise for Stock Prediction. [[paper](https://ojs.aaai.org/index.php/AAAI/article/view/33250)] [[record](docs/catalog.md#item-276)]
- [2024/08] RSAP-DFM: Regime-Shifting Adaptive Posterior Dynamic Factor Model for Stock Returns Prediction. [[paper](https://www.ijcai.org/proceedings/2024/0676.pdf)] [[record](docs/catalog.md#item-277)]
- [2024/05] Generative Learning for Financial Time Series with Irregular and Scale-Invariant Patterns. [[paper](https://openreview.net/forum?id=CdjnzWsQax)] [[proceedings](https://proceedings.iclr.cc/paper_files/paper/2024/hash/f90fc76b199fe6b0ec2a51aaf72c3277-Abstract-Conference.html)]
- [2024/02] DiffsFormer: A Diffusion Transformer on Stock Factor Augmentation. [[paper](https://arxiv.org/abs/2402.06656)] [[PDF](https://arxiv.org/pdf/2402.06656)]
- [2023/09] Market-GAN: Adding Control to Financial Market Data Generation with Semantic Context. [[paper](https://arxiv.org/abs/2309.07708)] [[code](https://github.com/XiaHaochong98/Market-GAN)]
- [2022/06] FactorVAE: A Probabilistic Dynamic Factor Model Based on Variational Autoencoder for Predicting Cross-Sectional Stock Returns. [[paper](https://ojs.aaai.org/index.php/AAAI/article/view/20369)] [[code](https://github.com/harrishe1999/FactorVAE)]

#### Quantitative Research Tools

- [2024/09] RD-Agent: Autonomous evolving agents for industrial data-driven R&D. [[project](https://github.com/microsoft/RD-Agent)] [[related paper](https://proceedings.neurips.cc/paper_files/paper/2025/hash/ac5c2b6e423883cbcacbcccf88491b78-Abstract-Datasets_and_Benchmarks_Track.html)]
- [2024/06] AlphaForge: A Framework to Mine and Dynamically Combine Formulaic Alpha Factors. [[paper](https://arxiv.org/abs/2406.18394)] [[code](https://github.com/DulyHao/AlphaForge)]
- [2020/09] Qlib: An AI-oriented Quantitative Investment Platform. [[paper](https://arxiv.org/abs/2009.11189)] [[code](https://github.com/microsoft/qlib)]

## 📖 Citation

If you find this survey or curated list helpful, please consider citing our TechRxiv preprint:

```bibtex
@article{yu2026llm4tsa,
  title = {Large Language Models for Time Series Analysis: Methodologies, Applications, and Emerging Challenges},
  author = {Yu, Wangzhi and Cheng, Dawei and Zhu, Lizhao and Jiang, Changjun},
  journal = {TechRxiv},
  year = {2026},
  month = {January},
  doi = {10.36227/techrxiv.176703979.99494698/v2},
  url = {https://doi.org/10.36227/techrxiv.176703979.99494698/v2}
}
```

<details>
<summary>📋 <strong>Related Works from Our Lab (Click to Expand BibTeX)</strong></summary>

If you also find our lab's related works on time series analysis and financial modeling helpful, you are welcome to cite them:

```bibtex
@inproceedings{li2025r,
  title = {R&D-Agent-Quant: A Multi-Agent Framework for Data-Centric Factors and Model Joint Optimization},
  author = {Li, Yuante and Yang, Xu and Yang, Xiao and Xu, Minrui and Wang, Xisen and Liu, Weiqing and Bian, Jiang},
  booktitle = {NeurIPS},
  year = {2025}
}

@article{zhu2025financial,
  title = {Financial Time Series Prediction With Multi-Granularity Graph Augmented Learning},
  author = {Zhu, Peng and Li, Yuante and Liu, Qinyuan and Cheng, Dawei and Jiang, Changjun},
  journal = {IEEE Transactions on Knowledge and Data Engineering},
  volume = {37},
  number = {11},
  pages = {6436--6449},
  year = {2025}
}

@article{hu2026fintsb,
  title = {FinTSB: A Comprehensive and Practical Benchmark for Financial Time Series Forecasting},
  author = {Hu, Yifan and Li, Yuante and Liu, Peiyuan and Zhu, Yuxia and Li, Naiqi and Dai, Tao and Xia, Shu-tao and Cheng, Dawei and Jiang, Changjun},
  journal = {Frontiers of Computer Science},
  volume = {20},
  number = {10},
  pages = {2010629},
  year = {2026},
  doi = {10.1007/s11704-026-51064-5}
}

@inproceedings{hu2025finmamba,
  title = {FinMamba: Market-Aware Graph Enhanced Multi-Level Mamba for Stock Movement Prediction},
  author = {Hu, Yifan and Liu, Peiyuan and Li, Yuante and Cheng, Dawei and Li, Naiqi and Dai, Tao and Bao, Jigang and Xia, Shu-Tao},
  booktitle = {CIKM},
  pages = {1652--1663},
  year = {2026},
  doi = {10.1145/3799682.3840638}
}

@inproceedings{hu2025timefilter,
  title = {TimeFilter: Patch-Specific Spatial-Temporal Graph Filtration for Time Series Forecasting},
  author = {Hu, Yifan and Zhang, Guibin and Liu, Peiyuan and Lan, Disen and Li, Naiqi and Cheng, Dawei and Dai, Tao and Xia, Shu-Tao and Pan, Shirui},
  booktitle = {ICML},
  year = {2025}
}

@inproceedings{hu2025adaptive,
  title = {Adaptive Multi-Scale Decomposition Framework for Time Series Forecasting},
  author = {Hu, Yifan and Liu, Peiyuan and Zhu, Peng and Cheng, Dawei and Dai, Tao},
  booktitle = {AAAI},
  year = {2025}
}

@inproceedings{bian2024multi,
  title = {Multi-patch prediction: adapting language models for time series representation learning},
  author = {Bian, Yuxuan and Ju, Xuan and Li, Jiangtong and Xu, Zhijian and Cheng, Dawei and Xu, Qiang},
  booktitle = {ICML},
  year = {2024}
}

@inproceedings{hu2026bridging,
  title = {Bridging Past and Future: Distribution-Aware Alignment for Time Series Forecasting},
  author = {Hu, Yifan and Yang, Jie and Zhou, Tian and Liu, Peiyuan and Tang, Yujin and Jin, Rong and Sun, Liang},
  booktitle = {ICLR},
  year = {2026}
}

@inproceedings{liu2025timebridge,
  title = {TimeBridge: Non-Stationarity Matters for Long-term Time Series Forecasting},
  author = {Liu, Peiyuan and Wu, Beiliang and Hu, Yifan and Li, Naiqi and Dai, Tao and Bao, Jigang and Xia, Shu-Tao},
  booktitle = {ICML},
  year = {2025}
}

@article{liu2025llm4fts,
  title = {LLM4FTS: Enhancing Large Language Models for Financial Time Series Prediction},
  author = {Liu, Zian and Jia, Renjun},
  journal = {arXiv preprint arXiv:2505.02880},
  year = {2025}
}

@article{yu2026peakfocus,
  title = {PeakFocus: Bridging Peak Localization and Intensity Regression via a Unified Multi-Scale Framework for Electricity Load Forecasting},
  author = {Yu, Wangzhi and Zhu, Peng and Zhao, Qing and Jiang, Yiwen and Cheng, Dawei},
  journal = {arXiv preprint arXiv:2605.21550},
  year = {2026}
}
```

</details>

## 📄 License

This repository uses the [Apache License 2.0](LICENSE).

## ⭐️ Star History

[![Star History Chart](https://api.star-history.com/svg?repos=TongjiFinLab/awesome-time-series-analysis&type=date&legend=top-left)](https://www.star-history.com/#TongjiFinLab/awesome-time-series-analysis&Date)
