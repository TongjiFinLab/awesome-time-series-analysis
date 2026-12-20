# Systems by LLM role

[Reading list](../README.md) · [Catalog](catalog.md) · [Systems](systems.md) · [References](references.md) · [Scope](coverage.md) · [Applications](applications.md)

[Download the comparison table](systems.csv) · [How roles are assigned](coverage.md#scope)

The primary role describes how the language model contributes to the task. A second role appears only when the workflow has another distinct function. The code column distinguishes author releases, scripts and external implementations. The source links document what the paper reports.

[Direct inference engines](#direct-inference-engines) · [Static feature enhancers](#static-feature-enhancers) · [Dynamic task controllers](#dynamic-task-controllers)

## Direct Inference Engines

The language model produces the task output.

| System | Task | Other role | Paper | Code and notes |
| --- | --- | --- | --- | --- |
| <a name="model-46"></a>[OFA](https://arxiv.org/abs/2302.11939) | General | None | [46 · 2023](references.md#ref-46) | [Code](https://github.com/DAMO-DI-ML/NeurIPS2023-One-Fits-All) |
| <a name="model-47"></a>[aLLM4TS (MPP)](https://proceedings.mlr.press/v235/bian24a.html) | General | None | [47 · 2024](references.md#ref-47) | [Code](https://github.com/yxbian23/aLLM4TS) |
| <a name="model-13"></a>[Time-LLM](https://arxiv.org/abs/2310.01728) | Forecasting | None | [13 · 2024](references.md#ref-13) | [Code](https://github.com/KimMeen/Time-LLM) |
| <a name="model-48"></a>[UniTime](https://arxiv.org/abs/2310.09751) | Forecasting | None | [48 · 2024](references.md#ref-48) | [Code](https://github.com/liuxu77/UniTime) |
| <a name="model-49"></a>[AutoTimes](https://arxiv.org/abs/2402.02370) | Forecasting | None | [49 · 2024](references.md#ref-49) | [Code](https://github.com/thuml/AutoTimes) |
| <a name="model-50"></a>[S²IP-LLM](https://proceedings.mlr.press/v235/pan24c.html) | Forecasting | None | [50 · 2024](references.md#ref-50) | [Code](https://github.com/panzijie825/S2IP-LLM) |
| <a name="model-51"></a>[TEMPO](https://arxiv.org/abs/2310.04948) | Forecasting | None | [51 · 2024](references.md#ref-51) | [Code](https://github.com/DC-research/TEMPO) |
| <a name="model-45"></a>[LLM4TS (Chang)](https://arxiv.org/abs/2308.08469) | Forecasting | None | [45 · 2025](references.md#ref-45) | [Code](https://github.com/blacksnail789521/LLM4TS) |
| <a name="model-52"></a>[TEST](https://arxiv.org/abs/2308.08241) | Forecasting / classification | None | [52 · 2024](references.md#ref-52) | [Code](https://github.com/SCXsunchenxi/TEST) |
| <a name="model-53"></a>[MedualTime](https://ijcai.org/proceedings/2025/880) | Classification | None | [53 · 2025](references.md#ref-53) | [Code](https://github.com/start2020/MedualTime) |
| <a name="model-54"></a>[Qiu et al.](https://arxiv.org/abs/2301.09017) | Classification | None | [54 · 2023](references.md#ref-54) | [Code](https://github.com/Jielin-Qiu/Transfer_Knowledge_from_Language_to_ECG) |
| <a name="model-55"></a>[GATGPT](https://arxiv.org/abs/2311.14332) | Imputation | None | [55 · 2023](references.md#ref-55) | [Paper](https://arxiv.org/abs/2311.14332) · No author code verified |
| <a name="model-56"></a>[ChatTS](https://doi.org/10.14778/3742728.3742735) | Anomaly detection / QA | None | [56 · 2025](references.md#ref-56) | [Code](https://github.com/NetManAIOps/ChatTS) |
| <a name="model-57"></a>[LASTS](https://proceedings.mlr.press/v267/gupta25a.html) | General | None | [57 · 2025](references.md#ref-57) | [PMLR link returned 404](https://proceedings.mlr.press/v267/gupta25a.html) |
| <a name="model-14"></a>[LLMTime](https://arxiv.org/abs/2310.07820) | Forecasting | None | [14 · 2023](references.md#ref-14) | [Code](https://github.com/ngruver/llmtime) |
| <a name="model-58"></a>[LLM-Mob](https://arxiv.org/abs/2308.15197) | Forecasting | None | [58 · 2023](references.md#ref-58) | [Code](https://github.com/xlwang233/LLM-Mob) |
| <a name="model-59"></a>[TableTime](https://arxiv.org/abs/2411.15737) | Classification | None | [59 · 2025](references.md#ref-59) | [Code](https://github.com/realwangjiahao/TableTime) |
| <a name="model-60"></a>[Zhou and Yu](https://proceedings.iclr.cc/paper_files/paper/2025/hash/05774fb74e863308c4b460c9f49f6918-Abstract-Conference.html) | Anomaly detection | None | [60 · 2025](references.md#ref-60) | [Code](https://github.com/Rose-STL-Lab/AnomLLM) |
| <a name="model-61"></a>[Park et al.](https://proceedings.neurips.cc/paper_files/paper/2025/hash/950a34c7b107111570077078e1b5b8ef-Abstract-Conference.html) | Anomaly detection | None | [61 · 2025](references.md#ref-61) | [Code](https://github.com/junwoopark92/LLM-TSAD) |
| <a name="model-62"></a>[Time-RA](https://arxiv.org/abs/2507.15066) | Anomaly detection | None | [62 · 2026](references.md#ref-62) | [Code](https://github.com/yyysjz1997/Time-RA) |

## Static Feature Enhancers

A separate predictor uses features or data supplied by the language model.

| System | Task | Other role | Paper | Code and notes |
| --- | --- | --- | --- | --- |
| <a name="model-63"></a>[METS](https://proceedings.mlr.press/v227/li24a.html) | Classification | None | [63 · 2024](references.md#ref-63) | [Independent reimplementation](https://github.com/ranxiao/METS) |
| <a name="model-64"></a>[ETP](https://doi.org/10.1109/ICASSP48485.2024.10446742) | Classification | None | [64 · 2024](references.md#ref-64) | [Paper](https://doi.org/10.1109/ICASSP48485.2024.10446742) · No author code verified |
| <a name="model-65"></a>[TENT](https://doi.org/10.1109/TMC.2025.3650710) | Classification | None | [65 · 2026](references.md#ref-65) | [Paper](https://doi.org/10.1109/TMC.2025.3650710) · No author code verified |
| <a name="model-66"></a>[MTAM](https://aclanthology.org/2023.findings-emnlp.120/) | Classification | None | [66 · 2023](references.md#ref-66) | [Code](https://github.com/Jielin-Qiu/EEG_Language_Alignment) |
| <a name="model-67"></a>[TRACE](https://proceedings.neurips.cc/paper_files/paper/2025/hash/03adea6231459e2aab0a68d0aa19793a-Abstract-Conference.html) | Forecasting / classification | None | [67 · 2025](references.md#ref-67) | [Code](https://github.com/Graph-and-Geometric-Learning/TRACE-Multimodal-TSEncoder) |
| <a name="model-68"></a>[TimeCMA](https://arxiv.org/abs/2406.01638) | Forecasting | None | [68 · 2025](references.md#ref-68) | [Code](https://github.com/ChenxiLiu-HNU/TimeCMA) |
| <a name="model-69"></a>[AnomalyLLM](https://ijcai.org/proceedings/2024/239) | Anomaly detection | DIE | [69 · 2024](references.md#ref-69) | [Paper](https://ijcai.org/proceedings/2024/239) · No author code verified |
| <a name="model-70"></a>[SDForger](https://arxiv.org/abs/2505.17103) | Forecasting | None | [70 · 2025](references.md#ref-70) | [IBM page](https://research.ibm.com/publications/forging-time-series-with-language-a-large-language-model-approach-to-synthetic-data-generation) |

## Dynamic Task Controllers

The language model controls a graph, a tool call or a sequence of agent decisions.

| System | Task | Other role | Paper | Code and notes |
| --- | --- | --- | --- | --- |
| <a name="model-71"></a>[K-Link](https://arxiv.org/abs/2403.03645) | RUL regression / classification | None | [71 · 2024](references.md#ref-71) | [Paper](https://arxiv.org/abs/2403.03645) · No author code verified |
| <a name="model-72"></a>[DualSG](https://arxiv.org/abs/2507.21830) | Forecasting | DIE | [72 · 2025](references.md#ref-72) | [Code](https://github.com/BenchCouncil/DualSG) |
| <a name="model-73"></a>[TS-Reasoner](https://arxiv.org/abs/2410.04047) | Forecasting / QA | None | [73 · 2026](references.md#ref-73) | [Code](https://github.com/wen-ye-xwz/TS-Reasoner) |
| <a name="model-74"></a>[TimeXL](https://proceedings.neurips.cc/paper_files/paper/2025/hash/c5433ab4056ca58db67be4578c384cba-Abstract-Conference.html) | Classification | SFE | [74 · 2025](references.md#ref-74) | [Paper](https://proceedings.neurips.cc/paper_files/paper/2025/hash/c5433ab4056ca58db67be4578c384cba-Abstract-Conference.html) · No author code verified |
| <a name="model-75"></a>[TradingAgents](https://arxiv.org/abs/2412.20138) | Decision support | None | [75 · 2025](references.md#ref-75) | [Code](https://github.com/TauricResearch/TradingAgents) |

## How to interpret the files

In the CSV, `survey_code` and `link_status` preserve the survey table. “No” means the table lists no author code. “None” means no secondary role was assigned. “Not specified” represents a dash in the table, which covers steps that are absent or inapplicable. “N/A” in `code_url` means there is no usable code URL in that table. The `resource_note` and `resource_url` fields add the public resource or the record used to check it.

## Link notes · 15 December 2026

- The [LAST SToP proceedings page](https://proceedings.mlr.press/v267/gupta25a.html) points to `BorealisAI/last-stop`. That address returned HTTP 404 during the check.
- The [IBM publication record](https://research.ibm.com/publications/forging-time-series-with-language-a-large-language-model-approach-to-synthetic-data-generation) is active and linked from the table (note: automated checks of the cited `IBM/fms-dgt` path returned HTTP 404).
- The [METS implementation](https://github.com/ranxiao/METS) describes itself as unofficial.
