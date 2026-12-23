# Cyber Reasoning Benchmarks

An experimental notebook for evaluating **40 reasoning strategies** and lightweight fine-tuning workflows for defensive cybersecurity question answering with [`Qwen/Qwen2.5-3B-Instruct`](https://huggingface.co/Qwen/Qwen2.5-3B-Instruct).

The project compares prompting, self-consistency, verification, tree/graph search, and Monte Carlo Tree Search (MCTS) approaches, then measures how supervised fine-tuning (SFT) and Group Relative Policy Optimization (GRPO) affect benchmark performance.

## What’s included

- **40 inference strategies**, from direct-answer and few-shot baselines to verifier-guided, graph-based, and search-based reasoning.
- **Five experiment stages:** `BASE`, `SFT`, `GRPO`, `SFT_GRPO`, and `GRPO_SFT`.
- **LoRA-based training** and evaluation across cybersecurity multiple-choice benchmarks.
- **Resumable trial logging** and a leaderboard summary of accuracy, latency, and model calls.
- **Reproducible sampling** with a fixed random seed.

## Notebook

Open [`cybersecurity_reasoning_benchmark.ipynb`](./cybersecurity_reasoning_benchmark.ipynb) in a GPU-enabled Jupyter environment. The notebook is configured for Kaggle-style runtimes and installs its Python dependencies when run.

At the top of the notebook, select an experiment with `STAGE` and adjust `num_eval`, `sft_data`, and `grpo_data` to control the evaluation and training sample sizes. The default configuration uses small sample counts; increase them for more representative experiments if your compute budget allows.

The notebook downloads the model and datasets from Hugging Face and writes adapters, logs, and evaluation results to a `cyber_Qwen2.5-3B-Instruct` directory under the runtime's working folder. A GPU is required; model downloads, training, and the 40-method evaluation can take substantial time and storage.

## Data sources

Evaluation examples are loaded from the SecEval, CyberMetrics, and SecBench benchmark datasets. Training uses the CySecQA training split for GRPO and a separate defensive cybersecurity instruction corpus for SFT. The notebook keeps benchmark test splits out of training and uses validation examples for few-shot demonstrations.

Datasets are fetched at runtime rather than redistributed here. Check each dataset's current terms and the model's license before use.

## Scope

This is an educational and research-oriented **defensive cybersecurity** QA experiment. Its prompts are designed to focus on safe analysis and avoid operational instructions for unauthorized access or harm. Results depend on the selected data, runtime, model revision, and sampling configuration; treat them as experimental rather than as a security assessment.
