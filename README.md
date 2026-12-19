# Hallucinated Dependencies in AI-Generated Code

**An Empirical Evaluation of Open-Source Coding Large Language Models**

[![Paper PDF](https://img.shields.io/badge/Paper-PDF-red.svg)](./Hallucinated_Dependencies_in_AI-Generated_Code.pdf)
[![Python](https://img.shields.io/badge/Python-3.x-blue.svg)](https://www.python.org/)
[![Ecosystems](https://img.shields.io/badge/Ecosystems-PyPI%20%7C%20npm-green.svg)]()

## Overview

This repository contains the paper and evaluation pipeline for an empirical study measuring **dependency hallucination** in two locally deployable open-source coding LLMs (`DeepSeek-Coder-1.3B` and `Qwen2.5-Coder-1.5B`).

Across **100 controlled programming tasks** (50 Python / PyPI, 50 JavaScript / npm) spanning 5 categories and 3 complexity tiers (**200 generated solutions**, **275 analyzed imports**), the automated pipeline flagged a **raw Dependency Hallucination Rate (DHR) of 8.00%**. After manually auditing every flagged dependency to remove pipeline artifacts (unfiltered Python standard-library modules, import-to-distribution name mismatches like `yaml` vs. `PyYAML`, local gRPC stubs, and a transient lookup failure), the **adjusted DHR dropped to 2.55%**.

Even at the 1–2B parameter scale, several genuinely fabricated package names were plausible and specific enough to serve as viable **slopsquatting** targets—highlighting a real, if modest, software supply-chain security risk.

## Key Findings

| Metric / Group | Analyzed (n) | Hallucinated | DHR | 95% Wilson CI |
| :--- | :---: | :---: | :---: | :---: |
| **Overall (Raw Automated)** | 275 | 22 | **8.00%** | 5.34% – 11.82% |
| **Overall (Manually Adjusted)** | 275 | 7 | **2.55%** | 1.24% – 5.16% |
| **DeepSeek-Coder-1.3B** | 140 | 12 | 8.57% | 4.97% – 14.38% |
| **Qwen2.5-Coder-1.5B** | 135 | 10 | 7.41% | 4.07% – 13.10% |
| **PyPI (Python)** | 151 | 15 | 9.93% | 6.11% – 15.74% |
| **npm (JavaScript)** | 124 | 7 | 5.65% | 2.76% – 11.19% |
| **Low Complexity** | 62 | 6 | 9.68% | 4.51% – 19.55% |
| **Medium Complexity** | 93 | 7 | 7.53% | 3.69% – 14.73% |
| **High Complexity** | 120 | 9 | 7.50% | 4.00% – 13.64% |

- **Task-Level Hallucination Rate (THR):** `11.76%` of solutions with dependencies contained at least one raw flagged package.
- **Model Parity:** Both `DeepSeek-Coder-1.3B` and `Qwen2.5-Coder-1.5B` performed comparably, with overlapping 95% confidence intervals.
- **Pipeline Audit:** 15 of the 22 raw flags (`68%`) were pipeline artifacts—10 Python stdlib modules, 2 `yaml`/`PyYAML` mismatches, 2 generated gRPC stub imports (`helloworld_pb2`, `helloworld_pb2_grpc`), and 1 transient failure (`mlxtend`).

## Example Observed Hallucinations

- **npm (JavaScript):** `apollo-server-plugin-drain-http-server`, `anomaly-detection-library`, `conflict-resolution-library`, `graphql-batch-loader`, `ts-estat`, `cool-down`
- **PyPI (Python):** `stanford_nlp`

*(Consistent with the study's threat model, none of these names were registered or interacted with beyond read-only registry existence checks.)*

## Experimental Setup

- **Models:** `DeepSeek-Coder-1.3B` and `Qwen2.5-Coder-1.5B` (Q4 GGUF quantization via **Ollama**)
- **Inference:** Context length `4096` | Temperature `0.2` | Max output tokens `1024`
- **Hardware:** Intel Core i7 (11th Gen), 16 GB RAM, CPU-only inference on Linux
- **Dataset:** 100 tasks (20 each in Web Development, Data Processing, Machine Learning, Networking & APIs, and Utilities), evenly split between Python and JavaScript and balanced across Low (30), Medium (40), and High (30) complexity.

## Read the Paper

- **[Read the Full Paper (PDF)](./Hallucinated_Dependencies_in_AI-Generated_Code.pdf)**

## Citation

```bibtex
@misc{zaidi2026hallucinated,
  title={Hallucinated Dependencies in AI-Generated Code: An Empirical Evaluation of Open-Source Coding Large Language Models},
  author={Zaidi, Syed Ali Murtaza},
  year={2026},
  howpublished={Independent Research Report, \url{[https://github.com/murtazazaidi1](https://github.com/murtazazaidi1)}}
}
