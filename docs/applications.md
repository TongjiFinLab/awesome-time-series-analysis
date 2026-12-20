# Figure 4 by application

[Reading list](../README.md) · [Catalog](catalog.md) · [Systems](systems.md) · [References](references.md) · [Scope](coverage.md)

Every row links at least two studies that directly use an LLM in training, inference or evaluation. A benchmark qualifies here when its authors actually run LLMs. The [39 publication records](#publication-records) identify the venue and the criterion used for each paper. Numerical baselines and methods that only reuse a tokenizer or embedding table are excluded from the figure.

For this figure we used full conference papers and journal articles in categories A or B of the [2026 CCF list](https://www.ccf.org.cn/Academic_Evaluation/By_category/2026-03-31/870181.shtml), or articles in broad-category tiers 1 or 2 of the 2025 Chinese Academy of Sciences (CAS) journal ranking. We excluded preprint-only records, workshops, demonstrations, short papers and Findings from this selection. CAS links below point to public listings for the March 2025 edition. They are separate from JCR quartiles.

## Finance

| Task | Focus | Studies | What the studies address |
| --- | --- | --- | --- |
| Information-Driven Market Prediction | Semantic-Numerical Alignment | [Zhang et al. (88)](references.md#ref-88), [Officioso et al. (87)](references.md#ref-87) | Zhang et al. compress news with an LLM and align it with price patches. Officioso et al. extract news sentiment with LLMs and combine it with market data. |
| Information-Driven Market Prediction | Broad-Coverage Financial Evaluation | [InvestorBench (90)](references.md#ref-90), [CNFinBench (95)](references.md#ref-95) | InvestorBench tests LLM agents on financial decisions. CNFinBench evaluates expertise, autonomy and integrity in financial tasks. |
| Agentic Investment Decision | Alpha Mining and Strategy Generation | [FinCon (81)](references.md#ref-81), [R&D-Agent-Quant (92)](references.md#ref-92) | FinCon assigns analysis and portfolio decisions to different LLM agents. R&D-Agent-Quant coordinates the search for factors and models. |
| Agentic Investment Decision | Forecast Explanations | [SEP (93)](references.md#ref-93), [AgentPEN (94)](references.md#ref-94) | SEP generates stock forecasts with explanations. AgentPEN uses an LLM agent to fuse text with prices and explains sequential predictions. |

## Traffic and mobility

| Task | Focus | Studies | What the studies address |
| --- | --- | --- | --- |
| Traffic Flow Forecasting | Unified Spatiotemporal Representation Learning | [UrbanGPT (96)](references.md#ref-96), [ST-LLM+ (98)](references.md#ref-98), [STGLLM-E (100)](references.md#ref-100), [TPLLM (101)](references.md#ref-101), [GPT4TFP (102)](references.md#ref-102) | UrbanGPT transfers across cities. ST-LLM+ and STGLLM-E encode road and sensor relationships. TPLLM adapts a language model with LoRA and GPT4TFP fuses spatial and temporal information. |
| Traffic Flow Forecasting | Traffic Tool Coordination | [TrafficGPT (105)](references.md#ref-105), [ChatSUMO Agent (106)](references.md#ref-106) | TrafficGPT selects traffic models through dialogue. ChatSUMO Agent calls tools for network construction, routing, calibration and analysis. |
| Traffic Flow Forecasting | Forecast Explanations | [xTP-LLM (107)](references.md#ref-107), [LLM4PT (108)](references.md#ref-108) | xTP-LLM explains road flow forecasts from traffic and external data. LLM4PT explains public transit demand using event context. |
| Human Mobility Forecasting | Heterogeneous Contextual Synthesis | [LLM-MPE (109)](references.md#ref-109), [SeMob (110)](references.md#ref-110) | LLM-MPE infers demand changes from events and past flows. SeMob uses LLMs to synthesize event information about disruptions. |
| Human Mobility Forecasting | Semantic Intention Inference | [Mobility-LLM (111)](references.md#ref-111), [ROS (112)](references.md#ref-112) | Mobility-LLM models visiting intentions. ROS uses geographic and semantic reasoning to narrow the next destinations. |
| Human Mobility Forecasting | Trajectory Anomalies | [FOTraj (114)](references.md#ref-114), [IMDM-PC (115)](references.md#ref-115) | FOTraj connects a spatiotemporal graph to an LLM to detect anomalous paths. IMDM-PC prompts an LLM to forecast aircraft tracks and checks physical consistency. |

## Energy and climate

| Task | Focus | Studies | What the studies address |
| --- | --- | --- | --- |
| Power Load Forecasting | Load and Context | [MMGPT4LF (118)](references.md#ref-118), [RSynLLM (119)](references.md#ref-119) | MMGPT4LF uses cross-attention with GPT-2. RSynLLM routes information across experts to forecast coupled energy demand. |
| Power Load Forecasting | Zero-Shot Transfer | [BlackInter (121)](references.md#ref-121), [TSLLM-Load (122)](references.md#ref-122) | BlackInter uses a pretrained language model for unseen buildings. TSLLM-Load transfers a pretrained LLM across energy systems. |
| Power Load Forecasting | Forecasting Agents | [ITA-LF (124)](references.md#ref-124), [AutoLFM (125)](references.md#ref-125) | ITA-LF uses an agent to select relevant news. AutoLFM uses agents to build and validate forecasting models. |
| Climate Forecasting | Weather Reasoning | [RadarQA (126)](references.md#ref-126), [Weather-R1 (127)](references.md#ref-127) | RadarQA uses a multimodal language model to assess radar forecasts. Weather-R1 examines whether the reasoning supports the answer. |
| Climate Forecasting | Spatiotemporal Forecasting | [STELLM (130)](references.md#ref-130), [GLALLM (131)](references.md#ref-131) | STELLM processes seasonal and trend components with a pretrained language model. GLALLM couples a global LLM branch to a local spatial hypergraph. |

## Healthcare and industry

| Task | Focus | Studies | What the studies address |
| --- | --- | --- | --- |
| Healthcare Analysis | Physiological-Linguistic Alignment | [MedualTime (53)](references.md#ref-53), [anyECG-chat (134)](references.md#ref-134) | MedualTime combines GPT-2 and clinical text for classification. In anyECG-chat a connector feeds ECG features to LLaMA for question answering and reporting. |
| Healthcare Analysis | Clinical Prediction | [Hopkins LLM (137)](references.md#ref-137), [Hegselmann et al. (138)](references.md#ref-138) | Hopkins LLM fine-tunes LLaMA to predict outcomes including readmission. Hegselmann et al. use LLM embeddings of EHR text as inputs to downstream predictors. |
| Industrial & IoT Monitoring | Log-Metric Correlation for Root Cause Analysis | [AnomalyLLM (69)](references.md#ref-69), [ChatTS (56)](references.md#ref-56) | AnomalyLLM distills a language model teacher into an anomaly detector. ChatTS aligns time series with an LLM for question answering. |

## Publication records

The CCF links lead to the official release. Page numbers refer to the PDF linked there. The CAS links identify the journal. Each publication is counted once, even if it meets multiple criteria.

| Ref. | Study | Venue | Year | Criterion |
| ---: | --- | --- | ---: | --- |
| [53](references.md#ref-53) | [MedualTime](https://ijcai.org/proceedings/2025/880) | IJCAI | 2025 | [CCF B · p. 58](https://www.ccf.org.cn/Academic_Evaluation/By_category/2026-03-31/870181.shtml) |
| [56](references.md#ref-56) | [ChatTS](https://doi.org/10.14778/3742728.3742735) | Proceedings of the VLDB Endowment (VLDB research paper) | 2025 | [CCF A · p. 35](https://www.ccf.org.cn/Academic_Evaluation/By_category/2026-03-31/870181.shtml) |
| [69](references.md#ref-69) | [AnomalyLLM](https://ijcai.org/proceedings/2024/239) | IJCAI | 2024 | [CCF B · p. 58](https://www.ccf.org.cn/Academic_Evaluation/By_category/2026-03-31/870181.shtml) |
| [81](references.md#ref-81) | [FinCon](https://proceedings.neurips.cc/paper_files/paper/2024/hash/f7ae4fe91d96f50abc2211f09b6a7e49-Abstract-Conference.html) | NeurIPS | 2024 | [CCF A · p. 57](https://www.ccf.org.cn/Academic_Evaluation/By_category/2026-03-31/870181.shtml) |
| [87](references.md#ref-87) | [Officioso et al.](https://doi.org/10.1016/j.ins.2026.123711) | Information Sciences | 2026 | [CCF B · p. 33](https://www.ccf.org.cn/Academic_Evaluation/By_category/2026-03-31/870181.shtml) |
| [88](references.md#ref-88) | [Zhang et al.](https://doi.org/10.1016/j.eswa.2025.130441) | Expert Systems with Applications | 2026 | [CAS 1 · 2025](https://www.ablesci.com/journal/detail?id=pB2jEp) |
| [90](references.md#ref-90) | [InvestorBench](https://aclanthology.org/2025.acl-long.126/) | ACL | 2025 | [CCF A · p. 57](https://www.ccf.org.cn/Academic_Evaluation/By_category/2026-03-31/870181.shtml) |
| [92](references.md#ref-92) | [R&D-Agent-Quant](https://proceedings.neurips.cc/paper_files/paper/2025/hash/ac5c2b6e423883cbcacbcccf88491b78-Abstract-Datasets_and_Benchmarks_Track.html) | NeurIPS (Datasets and Benchmarks, full paper) | 2025 | [CCF A · p. 57](https://www.ccf.org.cn/Academic_Evaluation/By_category/2026-03-31/870181.shtml) |
| [93](references.md#ref-93) | [SEP](https://doi.org/10.1145/3589334.3645611) | WWW | 2024 | [CCF A · p. 70](https://www.ccf.org.cn/Academic_Evaluation/By_category/2026-03-31/870181.shtml) |
| [94](references.md#ref-94) | [AgentPEN](https://www.jmlr.org/papers/v27/25-2175.html) | Journal of Machine Learning Research | 2026 | [CCF A · p. 51](https://www.ccf.org.cn/Academic_Evaluation/By_category/2026-03-31/870181.shtml) |
| [95](references.md#ref-95) | [CNFinBench](https://doi.org/10.1145/3770855.3817482) | KDD (Datasets and Benchmarks) | 2026 | [CCF A · p. 35](https://www.ccf.org.cn/Academic_Evaluation/By_category/2026-03-31/870181.shtml) |
| [96](references.md#ref-96) | [UrbanGPT](https://doi.org/10.1145/3637528.3671578) | KDD | 2024 | [CCF A · p. 35](https://www.ccf.org.cn/Academic_Evaluation/By_category/2026-03-31/870181.shtml) |
| [98](references.md#ref-98) | [ST-LLM+](https://ieeexplore.ieee.org/document/11005661) | IEEE Transactions on Knowledge and Data Engineering | 2025 | [CCF A · p. 32](https://www.ccf.org.cn/Academic_Evaluation/By_category/2026-03-31/870181.shtml) |
| [100](references.md#ref-100) | [STGLLM-E](https://ieeexplore.ieee.org/document/10682107) | IEEE Transactions on Intelligent Transportation Systems | 2025 | [CCF B · p. 68](https://www.ccf.org.cn/Academic_Evaluation/By_category/2026-03-31/870181.shtml) |
| [101](references.md#ref-101) | [TPLLM](https://doi.org/10.1016/j.asoc.2025.113840) | Applied Soft Computing | 2025 | [CAS 2 · 2025](https://www.ablesci.com/journal/detail?id=yp1WdD) |
| [102](references.md#ref-102) | [GPT4TFP](https://www.sciencedirect.com/science/article/pii/S0925231225002346) | Neurocomputing | 2025 | [CAS 2 · 2025](https://www.ablesci.com/journal/detail?id=5mNKeD) |
| [105](references.md#ref-105) | [TrafficGPT](https://www.sciencedirect.com/science/article/pii/S0967070X24000726) | Transport Policy | 2024 | [CAS 1 · 2025](https://www.ablesci.com/journal/detail?id=pLgOar) |
| [106](references.md#ref-106) | [ChatSUMO Agent](https://doi.org/10.1016/j.trc.2026.105759) | Transportation Research Part C: Emerging Technologies | 2026 | [CAS 1 · 2025](https://www.ais.cn/journal/database/7895) |
| [107](references.md#ref-107) | [xTP-LLM](https://doi.org/10.1016/j.commtr.2024.100150) | Communications in Transportation Research | 2024 | [CAS 1 · 2025](https://www.ais.cn/journal/database/47016) |
| [108](references.md#ref-108) | [LLM4PT](https://doi.org/10.1016/j.cie.2025.111449) | Computers & Industrial Engineering | 2025 | [CAS 2 · 2025](https://www.ais.cn/journal/database/2004) |
| [109](references.md#ref-109) | [LLM-MPE](https://www.sciencedirect.com/science/article/pii/S0198971524000826) | Computers, Environment and Urban Systems | 2024 | [CAS 1 · 2025](https://www.ais.cn/journal/database/11314) |
| [110](references.md#ref-110) | [SeMob](https://aclanthology.org/2025.emnlp-main.775/) | EMNLP | 2025 | [CCF B · p. 58](https://www.ccf.org.cn/Academic_Evaluation/By_category/2026-03-31/870181.shtml) |
| [111](references.md#ref-111) | [Mobility-LLM](https://proceedings.neurips.cc/paper_files/paper/2024/hash/3fb6c52aeb11e09053c16eabee74dd7b-Abstract-Conference.html) | NeurIPS | 2024 | [CCF A · p. 57](https://www.ccf.org.cn/Academic_Evaluation/By_category/2026-03-31/870181.shtml) |
| [112](references.md#ref-112) | [ROS](https://aclanthology.org/2026.acl-long.332/) | ACL | 2026 | [CCF A · p. 57](https://www.ccf.org.cn/Academic_Evaluation/By_category/2026-03-31/870181.shtml) |
| [114](references.md#ref-114) | [FOTraj](https://doi.org/10.1145/3711896.3737164) | KDD | 2025 | [CCF A · p. 35](https://www.ccf.org.cn/Academic_Evaluation/By_category/2026-03-31/870181.shtml) |
| [115](references.md#ref-115) | [IMDM-PC](https://doi.org/10.1016/j.comnet.2026.112476) | Computer Networks | 2026 | [CCF B · p. 11](https://www.ccf.org.cn/Academic_Evaluation/By_category/2026-03-31/870181.shtml) |
| [118](references.md#ref-118) | [MMGPT4LF](https://www.sciencedirect.com/science/article/pii/S0306261925006956) | Applied Energy | 2025 | [CAS 1 · 2025](https://www.ais.cn/journal/database/725) |
| [119](references.md#ref-119) | [RSynLLM](https://doi.org/10.1016/j.apenergy.2025.127227) | Applied Energy | 2026 | [CAS 1 · 2025](https://www.ais.cn/journal/database/725) |
| [121](references.md#ref-121) | [BlackInter](https://ieeexplore.ieee.org/document/10917006) | IEEE Transactions on Power Systems | 2025 | [CAS 1 · 2025](https://www.ablesci.com/journal/detail?id=p6na1p) |
| [122](references.md#ref-122) | [TSLLM-Load](https://doi.org/10.1016/j.neucom.2025.131288) | Neurocomputing | 2025 | [CAS 2 · 2025](https://www.ablesci.com/journal/detail?id=5mNKeD) |
| [124](references.md#ref-124) | [ITA-LF](https://doi.org/10.1016/j.eng.2026.02.031) | Engineering | 2026 | [CAS 2 · 2025](https://www.ablesci.com/journal/detail?id=Dl3YA5) |
| [125](references.md#ref-125) | [AutoLFM](https://link.springer.com/article/10.1007/s12273-025-1385-7) | Building Simulation | 2026 | [CAS 1 · 2025](https://www.ais.cn/journal/database/8450) |
| [126](references.md#ref-126) | [RadarQA](https://proceedings.neurips.cc/paper_files/paper/2025/hash/beb667eee2fecb594dc3154950ef7aa4-Abstract-Conference.html) | NeurIPS | 2025 | [CCF A · p. 57](https://www.ccf.org.cn/Academic_Evaluation/By_category/2026-03-31/870181.shtml) |
| [127](references.md#ref-127) | [Weather-R1](https://doi.org/10.1109/icassp55912.2026.11462851) | ICASSP | 2026 | [CCF B · p. 48](https://www.ccf.org.cn/Academic_Evaluation/By_category/2026-03-31/870181.shtml) |
| [130](references.md#ref-130) | [STELLM](https://www.sciencedirect.com/science/article/pii/S030626192401417X) | Applied Energy | 2024 | [CAS 1 · 2025](https://www.ais.cn/journal/database/725) |
| [131](references.md#ref-131) | [GLALLM](https://www.sciencedirect.com/science/article/pii/S0950705125007853) | Knowledge-Based Systems | 2025 | [CAS 1 · 2025](https://www.ais.cn/journal/database/5488) |
| [134](references.md#ref-134) | [anyECG-chat](https://doi.org/10.1609/aaai.v40i1.37024) | AAAI | 2026 | [CCF A · p. 57](https://www.ccf.org.cn/Academic_Evaluation/By_category/2026-03-31/870181.shtml) |
| [137](references.md#ref-137) | [Hopkins LLM](https://doi.org/10.1038/s41746-026-02572-y) | npj Digital Medicine | 2026 | [CAS 1 · 2025](https://www.ablesci.com/journal/detail?id=5Og1a5) |
| [138](references.md#ref-138) | [Hegselmann et al.](https://doi.org/10.1038/s41746-026-02915-9) | npj Digital Medicine | 2026 | [CAS 1 · 2025](https://www.ablesci.com/journal/detail?id=5Og1a5) |
