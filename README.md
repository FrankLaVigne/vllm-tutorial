# vLLM Tutorial Notebooks

A practical notebook series for learning how to use `vllm`, from basic text generation to production deployment patterns.

## Contents

- `notebooks/00_vllm_notebook_series_overview.ipynb`
- `notebooks/01_vllm_getting_started.ipynb`
- `notebooks/02_vllm_batching_and_sampling.ipynb`
- `notebooks/03_vllm_chat_formatting.ipynb`
- `notebooks/04_vllm_openai_compatible_server.ipynb`
- `notebooks/05_vllm_performance_tuning.ipynb`
- `notebooks/06_vllm_lora_adapters.ipynb`
- `notebooks/07_vllm_quantization_workflows.ipynb`
- `notebooks/08_vllm_production_deployment_patterns.ipynb`

## Prerequisites

- Python 3.10+
- A machine with GPU support recommended for most notebooks

## Quickstart (5 minutes)

```bash
python -m venv .venv
source .venv/bin/activate
pip install -U pip
pip install -U vllm transformers openai jupyter
jupyter notebook notebooks/00_vllm_notebook_series_overview.ipynb
```

Then open notebooks in order (`01` to `08`).

## Full Setup

Install core dependencies:

```bash
pip install -U vllm transformers openai jupyter
```

## Run the notebooks

From the repository root:

```bash
jupyter notebook
```

Open `notebooks/00_vllm_notebook_series_overview.ipynb` and follow the sequence.

## Notes

- Some notebooks include commands marked as comments (for example `vllm serve ...`). Uncomment and run them when needed.
- Model names and adapter paths can be replaced with your preferred artifacts.
- For quantization and LoRA workflows, use checkpoints that are compatible with your runtime and hardware.
