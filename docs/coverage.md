# How to read the survey

[Reading list](../README.md) · [Catalog](catalog.md) · [Systems](systems.md) · [References](references.md) · [Scope](coverage.md) · [Applications](applications.md)

## Scope

This narrative survey covers forecasting, classification, anomaly detection and imputation. It also cites foundational methods, datasets and evaluations that help readers interpret the results. The bibliography lists 150 references. The broader reading list includes 134 additional papers and resources.

The [model table](systems.md) describes 33 systems whose published workflows identify the language model's role. We first ask whether the language model controls another module or a sequence of actions. If it does, the primary role is a dynamic task controller. If the task output is decoded from the language model, the primary role is a direct inference engine. A language model that supports a separate predictor acts as a static feature enhancer. A secondary role records a distinct additional function.

For numerical comparisons, check the task, dataset or benchmark, training regime and comparator together. A change in access to external text can change the task. Results collected under different conditions do not establish a common ranking.

## December 2026 update

For the targeted update we searched arXiv records on the web. We paired each of Time-MoE, Moirai-MoE and ChatTS with “time series” and TradingAgents with “financial”. We also checked the two model cards linked below. We applied no publication-year filter. The links below identify the sources for this part of the update.

| Model | Source | What to look for |
| --- | --- | --- |
| Time-MoE | [Paper](https://arxiv.org/abs/2409.16040) | Sparse mixture-of-experts forecasting |
| Moirai-MoE | [Paper](https://arxiv.org/abs/2410.10469) | Expert routing in a time series foundation model |
| Chronos-Bolt | [Amazon model card](https://huggingface.co/amazon/chronos-bolt-base) | Direct multi-step quantile forecasts |
| TimesFM 2.0 | [Google model card](https://huggingface.co/google/timesfm-2.0-500m-pytorch) | The 500M-parameter forecasting checkpoint |
| ChatTS | [Preprint](https://arxiv.org/abs/2412.03104) · [Paper](https://doi.org/10.14778/3742728.3742735) | Answering questions about a time series |
| TradingAgents | [Paper](https://arxiv.org/abs/2412.20138) | Coordinating financial decision tasks across agents |

## Application studies

For [Figure 4](applications.md) we checked the role, input and output of each language model. All 18 rows include at least two studies that use an LLM in training, inference or evaluation. The guide links 39 publication records. The broader survey also cites numerical baselines, technical reports, preprints and original model releases. These do not count toward the minimum.

For [CNFinBench](https://doi.org/10.1145/3770855.3817482) the title and authors follow the KDD paper. The [earlier preprint](https://doi.org/10.1145/3770855.3817482) uses a different title and author list.

## Checking explanations

[SEP](https://arxiv.org/abs/2402.03659) generates stock predictions and explanations from financial text. A readable explanation can suggest a test. If the explanation attributes a higher forecast to a favorable report, withhold that report, keep the remaining inputs fixed and check whether the forecast falls. A change in the predicted direction supports that specific attribution. It does not establish a causal effect on the market or validate the entire explanation.

## Versions and dates

Journal names are given in full. Conference acronyms refer to the cited proceedings. [FinMamba](https://doi.org/10.1145/3799682.3840638) appeared at CIKM 2026, pp. 1652–1663. The February 2025 date in the reading list identifies the [preprint](https://arxiv.org/abs/2502.06707).

[Chung et al.](https://arxiv.org/abs/1412.3555) identify their presentation at the NIPS 2014 Deep Learning and Representation Learning Workshop. The [WaveNet record](https://www.isca-archive.org/ssw_2016/vandenoord16_ssw.html) is the SSW demo. [GIFT-Eval](https://mlanthology.org/neuripsw/2024/aksu2024neuripsw-gifteval/) and [TradingAgents](https://github.com/TradingAgents-AI/TradingAgents-AI.github.io) are workshop contributions. The later [Lag-Llama manuscript](https://arxiv.org/abs/2310.08278) has a different title and author list from its [workshop version](https://mlanthology.org/neuripsw/2023/rasul2023neuripsw-lagllama/). The stock prediction study by [Ding et al.](https://arxiv.org/abs/2310.05627) remains a preprint in this bibliography because the available records do not establish main-track publication.

The date attached to a reading-list item can precede the publication year of the cited edition. For instance, the [survey by Ye et al.](https://arxiv.org/abs/2405.02358) first appeared in 2024 and has a [2027 journal issue](https://doi.org/10.1016/j.inffus.2026.104601). The numbered references follow the cited edition.

For [reference 101](references.md#ref-101) we cite [Ma et al., Applied Soft Computing, 2025](https://www.sciencedirect.com/science/article/pii/S1568494625011536). The authors of the [same-titled 2024 preprint](https://arxiv.org/abs/2403.02221) differ. The description of TPLLM here follows the journal article, which combines sequence and graph embeddings with low-rank adaptation.


## Reading Table 4

Each row pairs results from the same study. For a model result *m* and a comparator result *c*, the relative gain is 100 × (*c* − *m*) / *c* for MSE and MAE, and 100 × (*m* − *c*) / *c* for accuracy and F1. Positive values favor the model. These calculations use the published, rounded numbers.

| Task | Dataset | Metric | Method | Result | Comparator | Result | Gain (%) |
| --- | --- | --- | --- | ---: | --- | ---: | ---: |
| Forecasting | [ETTh1](references.md#ref-15) | MSE | Time-LLM | 0.417 | Without LLM | **0.405** | -2.96 |
| Forecasting | [Electricity](references.md#ref-15) | MSE | Time-LLM | **0.164** | Without LLM | 0.171 | +4.09 |
| Forecasting | [ETTh1](references.md#ref-39) | MSE | Time-MoE Large | **0.394** | Chronos Base | 0.591 | +33.33 |
| Classification | [PTB-XL](references.md#ref-53) | Accuracy | MedualTime | **0.83** | PatchTST | 0.78 | +6.41 |
| Classification | [PTB-XL](references.md#ref-53) | F1 | MedualTime | **0.76** | PatchTST | 0.62 | +22.58 |
| Classification | [UEA (10)](references.md#ref-59) | Accuracy | TableTime | **0.8026** | MiniRocket | 0.7475 | +7.37 |
| Detection | [Five datasets](references.md#ref-46) | F1 (%) | OFA (GPT-2) | **86.72** | TimesNet | 85.24 | +1.74 |
| Detection | [PSM](references.md#ref-46) | F1 (%) | OFA (GPT-2) | 97.13 | TimesNet | **97.34** | -0.22 |
| Diagnosis | [RATs40K](references.md#ref-62) | Weighted F1 | Llama-3-8B (LoRA) | **0.8061** | Zero-shot | 0.4678 | +72.32 |
| Diagnosis | [RATs40K](references.md#ref-62) | Weighted F1 | Qwen2.5-3B (LoRA) | 0.8974 | Zero-shot | **0.9000** | -0.29 |
| Imputation | [ETTm1](references.md#ref-46) | MSE | OFA (GPT-2) | 0.028 | TimesNet | **0.027** | -3.70 |
| Imputation | [ETTm1](references.md#ref-46) | MAE | OFA (GPT-2) | **0.105** | TimesNet | 0.107 | +1.87 |

[Tan et al.](https://arxiv.org/pdf/2406.16964#page=6) averaged MSE over 96, 192, 336 and 720 steps. For 96-step forecasting on ETTh1, training with LLaMA-7B took 181 minutes on an A100. Removing it reduced this to 0.99 minutes. [Time-MMD](https://arxiv.org/pdf/2406.08627#page=8) reports lower MSE with text in 95% of more than 1,000 comparisons across nine domains, with a mean reduction above 15%. That aggregate is discussed separately in Section 3.4.

[MedualTime](https://www.ijcai.org/proceedings/2025/0880.pdf#page=5) uses four PTB-XL classes and clinical notes in addition to ECG signals. The [TableTime](https://arxiv.org/pdf/2411.15737#page=5) result is a mean over ten UEA datasets. [OFA](https://arxiv.org/pdf/2302.11939) uses six GPT-2 layers for detection on SMD, MSL, SMAP, SWaT and PSM, and three for imputation at four masking rates from 12.5% to 50%. PSM is part of the five-dataset mean. [Time-RA](https://aclanthology.org/2026.findings-acl.562/) compares each adapted backbone with its own zero-shot performance on binary labels.

[Time-MoE, Table 3](https://arxiv.org/pdf/2409.16040#page=7) reports mean zero-shot MSE on ETTh1 of 0.394 for Time-MoE (large) and 0.591 for Chronos (base) over 96, 192, 336 and 720 steps. The table provides no matched timing comparison. The separate [Chronos study](https://arxiv.org/pdf/2403.07815) omitted LLMTime on some large datasets because of the cost of inference. These results cannot establish a common throughput ranking. [TimeGPT](https://arxiv.org/pdf/2310.03589) reports observations in its training corpus. This count does not specify tokens per forecast.
