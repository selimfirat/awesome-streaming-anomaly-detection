<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/banner-light.svg">
    <img src="./assets/banner-light.svg" alt="Awesome Streaming Anomaly Detection" width="100%">
  </picture>
</p>

<p align="center">
  <a href="https://awesome.re"><img src="https://img.shields.io/badge/awesome-Streaming%20AD-0F766E?style=flat-square&labelColor=111827" alt="Awesome Streaming Anomaly Detection"></a>
  <a href="#papers"><img src="https://img.shields.io/badge/papers-20-0F766E?style=flat-square&labelColor=111827" alt="Papers"></a>
  <a href="#open-source-repositories"><img src="https://img.shields.io/badge/repos-16-0F766E?style=flat-square&labelColor=111827" alt="Open-Source Repositories"></a>
  <a href="#updates"><img src="https://img.shields.io/badge/updated-2026--12--14-0F766E?style=flat-square&labelColor=111827" alt="Last Updated"></a>
  <a href="https://github.com/selimfirat/awesome-streaming-anomaly-detection/actions/workflows/ci.yml"><img src="https://img.shields.io/github/actions/workflow/status/selimfirat/awesome-streaming-anomaly-detection/ci.yml?branch=main&label=checks&style=flat-square&color=0F766E&labelColor=111827" alt="Repo Integrity Checks"></a>
  <a href="https://selimfirat.github.io/awesome-streaming-anomaly-detection/"><img src="https://img.shields.io/badge/explorer-live-0F766E?style=flat-square&labelColor=111827" alt="Interactive Explorer"></a>
  <a href="./LICENSE"><img src="https://img.shields.io/badge/license-CC0--1.0-0F766E?style=flat-square&labelColor=111827" alt="License: CC0-1.0"></a>
</p>

Curated list of papers, benchmarks, and repositories on **Streaming AD**.

## Contents

- [Papers](#papers)
  - [Tree, Sketch & Ensemble Streaming Detectors](#tree-sketch-ensemble-streaming-detectors) (4)
  - [Time-Series & Subsequence Stream Detectors](#time-series-subsequence-stream-detectors) (8)
  - [Graph & Edge-Stream Anomaly Detection](#graph-edge-stream-anomaly-detection) (3)
  - [Deep Metric, EVT & Framework Foundations](#deep-metric-evt-framework-foundations) (5)
- [Open-Source Repositories](#open-source-repositories) (16)
  - [Paper Implementations](#paper-implementations)
  - [Streaming Anomaly Detection Frameworks](#streaming-anomaly-detection-frameworks)
  - [General Stream Mining & AD Libraries](#general-stream-mining-ad-libraries)
- [Datasets & Benchmarks](#datasets--benchmarks) (3)
- [Scope and Inclusion Criteria](#scope-and-inclusion-criteria)
- [FAQ](#faq)
- [Related Lists](#related-lists)
- [Data Files & AI Agents](#data-files--ai-agents)
- [Updates](#updates)
- [Contributing](#contributing)

## Papers

### Tree, Sketch & Ensemble Streaming Detectors

| Paper | Venue | Focus | Links | Year | Cites |
| :--- | :---: | :--- | :--- | :---: | :---: |
| [**Loda: Lightweight on-line detector of anomalies**](https://doi.org/10.1007/s10994-015-5521-0) | MLJ | Maintains an ensemble of one-dimensional sparse random projection histograms for fast online anomaly scoring and feature explanations. | [![DOI](https://img.shields.io/badge/DOI-1D4ED8?style=flat-square&logo=doi&logoColor=white)](https://doi.org/10.1007/s10994-015-5521-0) [![Code](https://img.shields.io/badge/Code-334155?style=flat-square&logo=github&logoColor=white)](https://github.com/pevnak/LodaAnomaly.jl) | <a><img src="https://img.shields.io/badge/2015-111827?style=flat-square" alt="2015"></a> | <a><img src="https://img.shields.io/badge/538-0F766E?style=flat-square" alt="538"></a> |
| [**xStream: Outlier Detection in Feature-Evolving Data Streams**](https://doi.org/10.1145/3219819.3220107) | KDD | Combines density-estimating half-space chains with streamhash projections to score outliers in high-dimensional, feature-evolving streams. | [![DOI](https://img.shields.io/badge/DOI-1D4ED8?style=flat-square&logo=doi&logoColor=white)](https://doi.org/10.1145/3219819.3220107) | <a><img src="https://img.shields.io/badge/2018-111827?style=flat-square" alt="2018"></a> | <a><img src="https://img.shields.io/badge/145-0F766E?style=flat-square" alt="145"></a> |
| [**rrcf: Implementation of the Robust Random Cut Forest algorithm for anomaly detection on streams**](https://doi.org/10.21105/joss.01336) | JOSS | Provides a Python implementation of Robust Random Cut Trees supporting dynamic point insertion, deletion, and collusive displacement scoring. | [![DOI](https://img.shields.io/badge/DOI-1D4ED8?style=flat-square&logo=doi&logoColor=white)](https://doi.org/10.21105/joss.01336) [![Code](https://img.shields.io/badge/Code-334155?style=flat-square&logo=github&logoColor=white)](https://github.com/kLabUM/rrcf) | <a><img src="https://img.shields.io/badge/2019-111827?style=flat-square" alt="2019"></a> | <a><img src="https://img.shields.io/badge/38-0F766E?style=flat-square" alt="38"></a> |
| [**Robust Anomaly Detection via Sequential Ensemble Learning**](https://doi.org/10.1109/siu49456.2020.9302327) | IEEE SIU | Combines heterogeneous online anomaly detectors through a sequential ensemble to stabilize detection under stream noise. | [![DOI](https://img.shields.io/badge/DOI-1D4ED8?style=flat-square&logo=doi&logoColor=white)](https://doi.org/10.1109/siu49456.2020.9302327) | <a><img src="https://img.shields.io/badge/2020-111827?style=flat-square" alt="2020"></a> | <a><img src="https://img.shields.io/badge/1-0F766E?style=flat-square" alt="1"></a> |

### Time-Series & Subsequence Stream Detectors

| Paper | Venue | Focus | Links | Year | Cites |
| :--- | :---: | :--- | :--- | :---: | :---: |
| [**Unsupervised real-time anomaly detection for streaming data**](https://doi.org/10.1016/j.neucom.2017.04.070) | Neurocomputing | Applies Hierarchical Temporal Memory for real-time streaming anomaly detection and introduces the Numenta Anomaly Benchmark (NAB). | [![DOI](https://img.shields.io/badge/DOI-1D4ED8?style=flat-square&logo=doi&logoColor=white)](https://doi.org/10.1016/j.neucom.2017.04.070) [![Code](https://img.shields.io/badge/Code-334155?style=flat-square&logo=github&logoColor=white)](https://github.com/numenta/NAB) | <a><img src="https://img.shields.io/badge/2017-111827?style=flat-square" alt="2017"></a> | <a><img src="https://img.shields.io/badge/1.3k-0F766E?style=flat-square" alt="1.3k"></a> |
| [**The Elephant in the Room: Towards A Reliable Time-Series Anomaly Detection Benchmark**](https://doi.org/10.52202/079017-3437) | NeurIPS | Audits evaluation flaws in prior time-series anomaly benchmarks and proposes TSB-AD for reliable univariate and multivariate scoring. | [![DOI](https://img.shields.io/badge/DOI-1D4ED8?style=flat-square&logo=doi&logoColor=white)](https://doi.org/10.52202/079017-3437) | <a><img src="https://img.shields.io/badge/2024-111827?style=flat-square" alt="2024"></a> | <a><img src="https://img.shields.io/badge/281-0F766E?style=flat-square" alt="281"></a> |
| [**TSB-UAD: an end-to-end benchmark suite for univariate time-series anomaly detection**](https://doi.org/10.14778/3529337.3529354) | VLDB | Introduces an end-to-end benchmark suite across 18 univariate time-series datasets to compare streaming and batch anomaly detectors. | [![DOI](https://img.shields.io/badge/DOI-1D4ED8?style=flat-square&logo=doi&logoColor=white)](https://doi.org/10.14778/3529337.3529354) [![Code](https://img.shields.io/badge/Code-334155?style=flat-square&logo=github&logoColor=white)](https://github.com/thedatumorg/TSB-UAD) | <a><img src="https://img.shields.io/badge/2022-111827?style=flat-square" alt="2022"></a> | <a><img src="https://img.shields.io/badge/277-0F766E?style=flat-square" alt="277"></a> |
| [**SAND: streaming subsequence anomaly detection**](https://doi.org/10.14778/3467861.3467863) | VLDB | Detects anomalous subsequences in non-stationary time-series streams by incrementally clustering normal shape patterns. | [![DOI](https://img.shields.io/badge/DOI-1D4ED8?style=flat-square&logo=doi&logoColor=white)](https://doi.org/10.14778/3467861.3467863) | <a><img src="https://img.shields.io/badge/2021-111827?style=flat-square" alt="2021"></a> | <a><img src="https://img.shields.io/badge/176-0F766E?style=flat-square" alt="176"></a> |
| [**Advances in Time-Series Anomaly Detection: Algorithms, Benchmarks, and Evaluation Measures**](https://doi.org/10.1145/3711896.3736565) | KDD | Reviews online and batch time-series anomaly detection algorithms, benchmark suites, and range-based evaluation measures. | [![DOI](https://img.shields.io/badge/DOI-1D4ED8?style=flat-square&logo=doi&logoColor=white)](https://doi.org/10.1145/3711896.3736565) | <a><img src="https://img.shields.io/badge/2025-111827?style=flat-square" alt="2025"></a> | <a><img src="https://img.shields.io/badge/69-0F766E?style=flat-square" alt="69"></a> |
| [**KAN-AD: Time Series Anomaly Detection with Kolmogorov-Arnold Networks**](https://arxiv.org/abs/2411.00278) | ICML | Uses lightweight Fourier-basis Kolmogorov-Arnold networks for fast, low-parameter time-series anomaly detection suitable for streaming inference. | [![arXiv](https://img.shields.io/badge/arXiv-B31B1B?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2411.00278) [![PDF](https://img.shields.io/badge/PDF-B45309?style=flat-square&logo=readthedocs&logoColor=white)](https://arxiv.org/pdf/2411.00278) [![Code](https://img.shields.io/badge/Code-334155?style=flat-square&logo=github&logoColor=white)](https://github.com/issaccv/KAN-AD) | <a><img src="https://img.shields.io/badge/2025-111827?style=flat-square" alt="2025"></a> | <a><img src="https://img.shields.io/badge/65-0F766E?style=flat-square" alt="65"></a> |
| [**OneShotSTL: One-Shot Seasonal-Trend Decomposition For Online Time Series Anomaly Detection And Forecasting**](https://doi.org/10.14778/3583140.3583155) | VLDB | Performs constant-time online seasonal-trend decomposition for low-latency streaming time-series anomaly detection and forecasting. | [![DOI](https://img.shields.io/badge/DOI-1D4ED8?style=flat-square&logo=doi&logoColor=white)](https://doi.org/10.14778/3583140.3583155) [![arXiv](https://img.shields.io/badge/arXiv-B31B1B?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2304.01506) [![PDF](https://img.shields.io/badge/PDF-B45309?style=flat-square&logo=readthedocs&logoColor=white)](https://arxiv.org/pdf/2304.01506) [![Code](https://img.shields.io/badge/Code-334155?style=flat-square&logo=github&logoColor=white)](https://github.com/xiao-he/OneShotSTL) | <a><img src="https://img.shields.io/badge/2023-111827?style=flat-square" alt="2023"></a> | <a><img src="https://img.shields.io/badge/64-0F766E?style=flat-square" alt="64"></a> |
| [**DAMP: accurate time series anomaly detection on trillions of datapoints and ultra-fast arriving data streams**](https://doi.org/10.1007/s10618-022-00911-7) | DMKD | Computes exact left-only discord scores in effectively O(1) amortized time per point for high-throughput time-series streams. | [![DOI](https://img.shields.io/badge/DOI-1D4ED8?style=flat-square&logo=doi&logoColor=white)](https://doi.org/10.1007/s10618-022-00911-7) | <a><img src="https://img.shields.io/badge/2023-111827?style=flat-square" alt="2023"></a> | <a><img src="https://img.shields.io/badge/30-0F766E?style=flat-square" alt="30"></a> |

### Graph & Edge-Stream Anomaly Detection

| Paper | Venue | Focus | Links | Year | Cites |
| :--- | :---: | :--- | :--- | :---: | :---: |
| [**Fast Memory-efficient Anomaly Detection in Streaming Heterogeneous Graphs**](https://doi.org/10.1145/2939672.2939783) | KDD | Detects anomalous subgraphs and sudden structural shifts in streaming heterogeneous graphs with bounded memory. | [![DOI](https://img.shields.io/badge/DOI-1D4ED8?style=flat-square&logo=doi&logoColor=white)](https://doi.org/10.1145/2939672.2939783) [![arXiv](https://img.shields.io/badge/arXiv-B31B1B?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/1602.04844) [![PDF](https://img.shields.io/badge/PDF-B45309?style=flat-square&logo=readthedocs&logoColor=white)](https://arxiv.org/pdf/1602.04844) [![Code](https://img.shields.io/badge/Code-334155?style=flat-square&logo=github&logoColor=white)](https://github.com/jun-zeng/Audit-log-analysis) | <a><img src="https://img.shields.io/badge/2016-111827?style=flat-square" alt="2016"></a> | <a><img src="https://img.shields.io/badge/428-0F766E?style=flat-square" alt="428"></a> |
| [**Midas: Microcluster-Based Detector of Anomalies in Edge Streams**](https://doi.org/10.1609/aaai.v34i04.5724) | AAAI | Uses count-min sketches and chi-squared hypothesis testing to detect microcluster anomalies in dynamic edge streams in constant memory. | [![DOI](https://img.shields.io/badge/DOI-1D4ED8?style=flat-square&logo=doi&logoColor=white)](https://doi.org/10.1609/aaai.v34i04.5724) [![arXiv](https://img.shields.io/badge/arXiv-B31B1B?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/1911.04464) [![PDF](https://img.shields.io/badge/PDF-B45309?style=flat-square&logo=readthedocs&logoColor=white)](https://arxiv.org/pdf/1911.04464) [![Code](https://img.shields.io/badge/Code-334155?style=flat-square&logo=github&logoColor=white)](https://github.com/Stream-AD/MIDAS) | <a><img src="https://img.shields.io/badge/2020-111827?style=flat-square" alt="2020"></a> | <a><img src="https://img.shields.io/badge/127-0F766E?style=flat-square" alt="127"></a> |
| [**Sketch-Based Anomaly Detection in Streaming Graphs**](https://doi.org/10.1145/3580305.3599504) | KDD | Extends count-min sketches to higher-order graph matrices for constant-time edge and subgraph anomaly detection on edge streams. | [![DOI](https://img.shields.io/badge/DOI-1D4ED8?style=flat-square&logo=doi&logoColor=white)](https://doi.org/10.1145/3580305.3599504) [![arXiv](https://img.shields.io/badge/arXiv-B31B1B?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2106.04486) [![PDF](https://img.shields.io/badge/PDF-B45309?style=flat-square&logo=readthedocs&logoColor=white)](https://arxiv.org/pdf/2106.04486) [![Code](https://img.shields.io/badge/Code-334155?style=flat-square&logo=github&logoColor=white)](https://github.com/Stream-AD/AnoGraph) | <a><img src="https://img.shields.io/badge/2023-111827?style=flat-square" alt="2023"></a> | <a><img src="https://img.shields.io/badge/56-0F766E?style=flat-square" alt="56"></a> |

### Deep Metric, EVT & Framework Foundations

| Paper | Venue | Focus | Links | Year | Cites |
| :--- | :---: | :--- | :--- | :---: | :---: |
| [**Anomaly Detection in Streams with Extreme Value Theory**](https://doi.org/10.1145/3097983.3098144) | KDD | Uses Peaks-Over-Threshold Extreme Value Theory to set automatic, distribution-free anomaly thresholds on drifting univariate streams. | [![DOI](https://img.shields.io/badge/DOI-1D4ED8?style=flat-square&logo=doi&logoColor=white)](https://doi.org/10.1145/3097983.3098144) | <a><img src="https://img.shields.io/badge/2017-111827?style=flat-square" alt="2017"></a> | <a><img src="https://img.shields.io/badge/830-0F766E?style=flat-square" alt="830"></a> |
| [**Online model-based anomaly detection in multivariate time series: Taxonomy, survey, research challenges and future directions**](https://doi.org/10.1016/j.engappai.2024.109323) | EAAI | Surveys online model-based anomaly detection algorithms for multivariate data streams, organizing methods by drift handling and update strategy. | [![DOI](https://img.shields.io/badge/DOI-1D4ED8?style=flat-square&logo=doi&logoColor=white)](https://doi.org/10.1016/j.engappai.2024.109323) [![arXiv](https://img.shields.io/badge/arXiv-B31B1B?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2408.03747) [![PDF](https://img.shields.io/badge/PDF-B45309?style=flat-square&logo=readthedocs&logoColor=white)](https://arxiv.org/pdf/2408.03747) | <a><img src="https://img.shields.io/badge/2024-111827?style=flat-square" alt="2024"></a> | <a><img src="https://img.shields.io/badge/75-0F766E?style=flat-square" alt="75"></a> |
| [**PySAD: A Streaming Anomaly Detection Framework in Python**](https://arxiv.org/abs/2009.02572) | arXiv | Open-source Python framework providing 50+ online anomaly detectors, streaming transformers, and prequential evaluators. | [![arXiv](https://img.shields.io/badge/arXiv-B31B1B?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2009.02572) [![PDF](https://img.shields.io/badge/PDF-B45309?style=flat-square&logo=readthedocs&logoColor=white)](https://arxiv.org/pdf/2009.02572) [![Code](https://img.shields.io/badge/Code-334155?style=flat-square&logo=github&logoColor=white)](https://github.com/selimfirat/pysad) | <a><img src="https://img.shields.io/badge/2020-111827?style=flat-square" alt="2020"></a> | <a><img src="https://img.shields.io/badge/56-0F766E?style=flat-square" alt="56"></a> |
| [**SALAD: A split active learning based unsupervised network data stream anomaly detection method using autoencoders**](https://doi.org/10.1016/j.eswa.2024.123439) | ESWA | Combines split active learning with autoencoder reconstruction scores to adapt unsupervised anomaly detection on evolving network streams. | [![DOI](https://img.shields.io/badge/DOI-1D4ED8?style=flat-square&logo=doi&logoColor=white)](https://doi.org/10.1016/j.eswa.2024.123439) | <a><img src="https://img.shields.io/badge/2024-111827?style=flat-square" alt="2024"></a> | <a><img src="https://img.shields.io/badge/33-0F766E?style=flat-square" alt="33"></a> |
| [**Unsupervised Anomaly Detection via Deep Metric Learning with End-to-End Optimization**](https://arxiv.org/abs/2005.05865) | arXiv | Trains an end-to-end deep metric learning encoder to separate normal samples from anomalies without label supervision. | [![arXiv](https://img.shields.io/badge/arXiv-B31B1B?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2005.05865) [![PDF](https://img.shields.io/badge/PDF-B45309?style=flat-square&logo=readthedocs&logoColor=white)](https://arxiv.org/pdf/2005.05865) [![Code](https://img.shields.io/badge/Code-334155?style=flat-square&logo=github&logoColor=white)](https://github.com/selimfirat/addml) | <a><img src="https://img.shields.io/badge/2020-111827?style=flat-square" alt="2020"></a> | <a><img src="https://img.shields.io/badge/12-0F766E?style=flat-square" alt="12"></a> |

## Open-Source Repositories

Official paper implementations and core open-source libraries ordered by GitHub stars within each subsection.

### Paper Implementations

| Repository | Paper | Focus | Stars |
| :--- | :--- | :--- | :---: |
| [**numenta/NAB**](https://github.com/numenta/NAB) | [HTM / NAB](https://doi.org/10.1016/j.neucom.2017.04.070) | Applies Hierarchical Temporal Memory for real-time streaming anomaly detection and introduces the Numenta Anomaly Benchmark (NAB). | <a><img src="https://img.shields.io/badge/%E2%98%85-2.1k-0F766E?style=flat-square&labelColor=111827" alt="★ 2.1k"></a> |
| [**Stream-AD/MIDAS**](https://github.com/Stream-AD/MIDAS) | [MIDAS](https://doi.org/10.1609/aaai.v34i04.5724) | Official implementation of MIDAS for real-time microcluster anomaly detection on dynamic edge streams. | <a><img src="https://img.shields.io/badge/%E2%98%85-779-0F766E?style=flat-square&labelColor=111827" alt="★ 779"></a> |
| [**kLabUM/rrcf**](https://github.com/kLabUM/rrcf) | [RRCF](https://doi.org/10.21105/joss.01336) | Python implementation of the Robust Random Cut Forest algorithm for streaming anomaly detection. | <a><img src="https://img.shields.io/badge/%E2%98%85-523-0F766E?style=flat-square&labelColor=111827" alt="★ 523"></a> |
| [**thedatumorg/TSB-UAD**](https://github.com/thedatumorg/TSB-UAD) | [TSB-UAD](https://doi.org/10.14778/3529337.3529354) | Introduces an end-to-end benchmark suite across 18 univariate time-series datasets to compare streaming and batch anomaly detectors. | <a><img src="https://img.shields.io/badge/%E2%98%85-225-0F766E?style=flat-square&labelColor=111827" alt="★ 225"></a> |
| [**jun-zeng/Audit-log-analysis**](https://github.com/jun-zeng/Audit-log-analysis) | [SpotLight](https://doi.org/10.1145/2939672.2939783) | Detects anomalous subgraphs and sudden structural shifts in streaming heterogeneous graphs with bounded memory. | <a><img src="https://img.shields.io/badge/%E2%98%85-154-0F766E?style=flat-square&labelColor=111827" alt="★ 154"></a> |
| [**Stream-AD/AnoGraph**](https://github.com/Stream-AD/AnoGraph) | [AnoEdge](https://doi.org/10.1145/3580305.3599504) | Extends count-min sketches to higher-order graph matrices for constant-time edge and subgraph anomaly detection on edge streams. | <a><img src="https://img.shields.io/badge/%E2%98%85-86-0F766E?style=flat-square&labelColor=111827" alt="★ 86"></a> |
| [**xiao-he/OneShotSTL**](https://github.com/xiao-he/OneShotSTL) | [OneShotSTL](https://doi.org/10.14778/3583140.3583155) | Performs constant-time online seasonal-trend decomposition for low-latency streaming time-series anomaly detection and forecasting. | <a><img src="https://img.shields.io/badge/%E2%98%85-42-0F766E?style=flat-square&labelColor=111827" alt="★ 42"></a> |
| [**issaccv/KAN-AD**](https://github.com/issaccv/KAN-AD) | [KAN-AD](https://arxiv.org/abs/2411.00278) | Uses lightweight Fourier-basis Kolmogorov-Arnold networks for fast, low-parameter time-series anomaly detection suitable for streaming inference. | <a><img src="https://img.shields.io/badge/%E2%98%85-21-0F766E?style=flat-square&labelColor=111827" alt="★ 21"></a> |
| [**selimfirat/addml**](https://github.com/selimfirat/addml) | [ADDML](https://arxiv.org/abs/2005.05865) | Official code for Unsupervised Anomaly Detection via Deep Metric Learning with End-to-End Optimization. | <a><img src="https://img.shields.io/badge/%E2%98%85-12-0F766E?style=flat-square&labelColor=111827" alt="★ 12"></a> |
| [**pevnak/LodaAnomaly.jl**](https://github.com/pevnak/LodaAnomaly.jl) | [LODA](https://doi.org/10.1007/s10994-015-5521-0) | Maintains an ensemble of one-dimensional sparse random projection histograms for fast online anomaly scoring and feature explanations. | <a><img src="https://img.shields.io/badge/%E2%98%85-2-0F766E?style=flat-square&labelColor=111827" alt="★ 2"></a> |

### Streaming Anomaly Detection Frameworks

| Repository | Description | Stars |
| :--- | :--- | :---: |
| [**selimfirat/pysad**](https://github.com/selimfirat/pysad) | Python framework for streaming anomaly detection with 50+ online detectors, transformers, and prequential evaluators. | <a><img src="https://img.shields.io/badge/%E2%98%85-328-0F766E?style=flat-square&labelColor=111827" alt="★ 328"></a> |
| [**aws/random-cut-forest-by-aws**](https://github.com/aws/random-cut-forest-by-aws) | AWS Random Cut Forest library for sketching streaming data, anomaly scoring, and density estimation. | <a><img src="https://img.shields.io/badge/%E2%98%85-244-0F766E?style=flat-square&labelColor=111827" alt="★ 244"></a> |

### General Stream Mining & AD Libraries

| Repository | Description | Stars |
| :--- | :--- | :---: |
| [**yzhao062/pyod**](https://github.com/yzhao062/pyod) | Python outlier detection library frequently wrapped for windowed and hybrid streaming baselines. | <a><img src="https://img.shields.io/badge/%E2%98%85-10.1k-0F766E?style=flat-square&labelColor=111827" alt="★ 10.1k"></a> |
| [**online-ml/river**](https://github.com/online-ml/river) | Python library for online machine learning including Half-Space Trees and drift detectors. | <a><img src="https://img.shields.io/badge/%E2%98%85-6.2k-0F766E?style=flat-square&labelColor=111827" alt="★ 6.2k"></a> |
| [**Waikato/moa**](https://github.com/Waikato/moa) | Open-source framework for data stream mining, drift detection, and streaming outlier evaluation. | <a><img src="https://img.shields.io/badge/%E2%98%85-671-0F766E?style=flat-square&labelColor=111827" alt="★ 671"></a> |
| [**adaptive-machine-learning/CapyMOA**](https://github.com/adaptive-machine-learning/CapyMOA) | Python interface to MOA and native streaming ML and anomaly detection algorithms. | <a><img src="https://img.shields.io/badge/%E2%98%85-154-0F766E?style=flat-square&labelColor=111827" alt="★ 154"></a> |

## Datasets & Benchmarks

| Benchmark | Type | Focus |
| :--- | :--- | :--- |
| [**Numenta Anomaly Benchmark (NAB)**](https://github.com/numenta/NAB) | Streaming Benchmark | 58 labeled real-world and artificial time-series streams with an online scoring metric rewarding early detection. |
| [**UCR Time Series Anomaly Archive**](https://www.cs.ucr.edu/~eamonn/time_series_data_2018/) | Univariate Benchmark | 250 single-anomaly benchmark series designed to expose trivial flaws and evaluation biases in time-series detectors. |
| [**TSB-UAD**](https://github.com/TheDatumOrg/TSB-UAD) | Benchmark Suite | End-to-end evaluation suite aggregating 18 public univariate anomaly detection datasets with standardized accuracy metrics. |

## Scope and Inclusion Criteria

Included entries directly study at least one of the following areas:
- Online or streaming anomaly and outlier detection with bounded memory or constant-time updates
- Subsequence and time-series anomaly detection on high-velocity streams
- Anomaly detection on dynamic graphs, edge streams, and feature-evolving streams
- Concept-drift-aware anomaly detectors, streaming evaluators, and open-source frameworks

Purely offline batch anomaly detection methods without incremental or bounded-memory updates are excluded from the paper tables.

## FAQ

**What distinguishes streaming anomaly detection from batch anomaly detection?**  
Streaming anomaly detectors score each incoming observation in a single pass under bounded memory and latency budgets while adapting to non-stationary distributions and concept drift.

**Which open-source Python frameworks support streaming anomaly detection?**  
PySAD provides 50+ online univariate and multivariate anomaly detectors with streaming evaluators, while River, CapyMOA, and rrcf provide complementary online learning and tree-sketch implementations.

**Where can AI agents and scripts access machine-readable data?**  
Use llms.txt for an agent index, llms-full.txt for a single-file badge-free Markdown digest, catalog.jsonld for Schema.org linked data, papers.json and repos.json for JSON arrays, or papers.bib for BibTeX.

## Related Lists

- [**Awesome Streaming TFMs**](https://github.com/selimfirat/awesome-streaming-tfms): Curated research papers, benchmarks, and open-source repositories on Tabular Foundation Models for streaming data, concept drift, and temporal shift.

## Data Files & AI Agents

- [`llms.txt`](./llms.txt): Concise index following the `llmstxt.org` specification for AI agents and RAG pipelines.
- [`llms-full.txt`](./llms-full.txt): Complete, badge-free single-file Markdown digest of every paper, repository, benchmark, and FAQ.
- [`catalog.jsonld`](./catalog.jsonld): Schema.org JSON-LD graph (`Dataset`, `ScholarlyArticle`, `SoftwareSourceCode`, `FAQPage`).
- [`papers.json`](./papers.json): Machine-readable metadata for all papers (title, authors, year, OpenAlex citation count, venue, arXiv ID, DOI, code URL, category, and summary).
- [`repos.json`](./repos.json): Machine-readable metadata for all open-source repositories (slug, URL, GitHub star count, category, and description).
- [`papers.bib`](./papers.bib): BibTeX entries ready for LaTeX, Zotero, or JabRef.
- [`feed.xml`](./feed.xml): Atom 1.0 feed of newly added papers for RSS readers and Zotero.

## Updates

Citation counts (OpenAlex), repository star counts (GitHub), and newly published implementations are refreshed automatically on a recurring schedule, with structural and link integrity verified via `scripts/validate_catalog.py`.

## Contributing

To suggest a missing paper, implementation, or correction, open an issue or pull request following [`CONTRIBUTING.md`](./CONTRIBUTING.md).

## License

This repository is dedicated to the public domain under [CC0 1.0 Universal](./LICENSE).
