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

An additional run is available in [`cyber_reasoning_benchmark_v2.ipynb`](./cyber_reasoning_benchmark_v2.ipynb). It contains a 50-question `BASE` evaluation and an SFT run with 100 training examples and 10 evaluation questions.

The expanded 60-method framework is in [`cyber_reasoning_benchmark_v3.ipynb`](./cyber_reasoning_benchmark_v3.ipynb). It adds 20 inference strategies to the original 40 and includes a self-check plus benchmark, statistical, and compute-efficiency reporting.

## Understanding the results

The notebook reports **exact answer accuracy**: a prediction is correct when its extracted answer choice or choices match the answer key. The summary compares each reasoning method across the selected experiment stages and prints mean accuracy for each stage. Since each trial also records latency and the number of model calls, the results can help illustrate the trade-off between answer accuracy, runtime, and inference cost.

After a run, the output directory contains:

- `results/.../trials.jsonl` — one record per question, method, and stage, including the prediction, correctness, latency, call count, and reasoning trace.
- `accuracy_by_method_e<N>.csv` — mean exact-match accuracy for each method, grouped by experiment stage.
- `all_trials_e<N>.csv` — the per-trial records in a tabular format.

The separate baseline leaderboard cell reports accuracy, correct/total answers, average latency, and average calls, and saves `BASE_inference_leaderboard.txt`. It currently reads from a fixed `cyber_Qwen2.5-3B-Instruct_inference_v2` directory; point its `BASE` variable at the current run's output directory if needed. With the first notebook's default `num_eval=5`, the leaderboard expects 200 trials (40 methods × 5 questions).

### Results currently shown

The saved outputs in `cyber_reasoning_benchmark_v2.ipynb` report:

| Stage | Evaluation sample | Mean accuracy | Highest method result |
|---|---:|---:|---|
| BASE | 50 questions (17 SecEval, 17 CyberMetrics, 16 SecBench) | 62.2% | Tree of Thoughts BFS (I26): 76% |
| SFT | 10 questions; trained on 100 examples | 64.8% | Tree of Thoughts DFS (I28) and Counterexample Review (I38): 90% each |

These are small run snapshots, not statistically robust findings. In particular, the BASE and SFT summaries use different evaluation sample sizes, so their mean accuracies should **not** be treated as evidence that SFT improved performance. GRPO and combined training stages are not reported in this run.

The V3 notebook's saved output is a separate `BASE` run using a medium budget (up to 8 calls and 160 generated tokens per trial) on 10 questions: 4 SecEval, 3 CyberMetrics, and 3 SecBench. Across its 60 methods, the reported mean accuracy is **51.83%**. Five methods reached **80%** (8/10): I33, I34, I35, I37, and I57. Its accuracy-versus-calls Pareto frontier highlights I05 at 70% with 1.0 average call and I35 at 80% with 2.6 average calls. With only 10 questions, these are preliminary smoke-run results, not reliable rankings. This run reports BASE only; it does not report SFT, GRPO, or combined training results.

## Data sources

Evaluation examples are loaded from the SecEval, CyberMetrics, and SecBench benchmark datasets. Training uses the CySecQA training split for GRPO and a separate defensive cybersecurity instruction corpus for SFT. The notebook keeps benchmark test splits out of training and uses validation examples for few-shot demonstrations.

Datasets are fetched at runtime rather than redistributed here. Check each dataset's current terms and the model's license before use.

## Scope

This is an educational and research-oriented **defensive cybersecurity** QA experiment. Its prompts are designed to focus on safe analysis and avoid operational instructions for unauthorized access or harm. Results depend on the selected data, runtime, model revision, and sampling configuration; treat them as experimental rather than as a security assessment.
