---
title: "Hugging Face Models and LLM Inference Engines"
date: 2026-05-04
updated: 2026-12-08
categories:
  - "AI and Machine Learning"
tags:
  - "reference"
  - "llm"
  - "inference"
  - "huggingface"
  - "llama.cpp"
  - "gguf"
  - "quantization"
  - "vllm"
  - "pytorch"
  - "machine-learning"
  - "systems"
sticky: 4
excerpt: "How Hugging Face model repositories work, how to load and serve them with Transformers, and how llama.cpp, vLLM execute them across local and high-throughput environments."
---

A Hugging Face repository is a **versioned bundle of model artifacts**. Weights only become runnable when paired with software that knows the model's architecture, tokenizer rules, and tensor layout.

## 1. Hugging Face Repositories and Transformers

A typical text-generation repository contains `config.json` (`model_type`, `architectures`, layer dimensions), `generation_config.json`, tokenizer files (`tokenizer.json`, `tokenizer_config.json`), sharded `.safetensors` weights (plus `model.safetensors.index.json`), and optionally custom Python files mapped via `auto_map` (which require `trust_remote_code=True` after code review and revision pinning).

### Download, load, and serve

```bash
pip install -U "transformers[torch,serving]" huggingface_hub
hf auth login  # Needed for gated/private repos
hf download Qwen/Qwen2.5-0.5B --local-dir ./Qwen/Qwen2.5-0.5B
```

Load locally with AutoClasses (see [How the KV Cache Works in HuggingFace Transformers](/2026/05/31/How-the-KV-Cache-Works-in-HuggingFace-Transformers/) for generation-time KV caching):

```python
from transformers import AutoModelForCausalLM, AutoTokenizer

model_path = "./Qwen/Qwen2.5-0.5B"
tokenizer = AutoTokenizer.from_pretrained(model_path)
model = AutoModelForCausalLM.from_pretrained(model_path, device_map="auto", dtype="auto")

inputs = tokenizer("The secret to baking a good cake is", return_tensors="pt").to(model.device)
outputs = model.generate(**inputs, max_new_tokens=20)
print(tokenizer.decode(outputs[0], skip_special_tokens=True))
```

When repurposing, fine-tuning, or optimizing a downloaded checkpoint directly—without `transformers`/`tokenizers` dispatch layers or monolithic `.safetensors` shards—unpack it into the layout specified in [Self-Contained Directory Structure for Deep Learning Models](/2026/12/08/Self-Contained-Directory-Structure-for-Deep-Learning-Models/) (`model.py`, a `state_dict`-mirrored `weights/` tree, and `tokenizer.py`).

## 2. `llama.cpp`: Portable Local Inference and GGUF

[`llama.cpp`](https://github.com/ggml-org/llama.cpp) is a C/C++ runtime targeting CPUs, Apple Silicon, and GPUs with minimal dependencies. It reads **GGUF**, a single-file format packing metadata, tokenizer data, and tensors that can be **memory-mapped (`mmap`)** for fast startup (though active weights still need sufficient RAM/VRAM to avoid thrashing).

### End-to-end workflow: Download → Convert → Quantize → Serve

`convert_hf_to_gguf.py` supports 90+ architectures (check with `python convert_hf_to_gguf.py --print-supported-models`):

```bash
# 1. Install conversion dependencies & download snapshot
pip install huggingface_hub transformers torch gguf sentencepiece tiktoken
hf download Qwen/Qwen2.5-0.5B-Instruct --local-dir ~/Qwen/Qwen2.5-0.5B-Instruct

# 2. Convert to lossless bf16 GGUF (ideal baseline for quantization)
python llama.cpp/convert_hf_to_gguf.py ~/Qwen/Qwen2.5-0.5B-Instruct --outtype bf16 --outfile ~/Qwen/Qwen2.5-0.5B-Instruct-BF16.gguf

# 3. Quantize and serve (OpenAI API + Web UI on http://127.0.0.1:8080)
llama-quantize ~/Qwen/Qwen2.5-0.5B-Instruct-BF16.gguf ~/Qwen/Qwen2.5-0.5B-Instruct-Q4_K_M.gguf Q4_K_M
llama-server -m ~/Qwen/Qwen2.5-0.5B-Instruct-Q4_K_M.gguf
```

| Quant Type | Approx. Size (0.5B) | Notes |
|---|---|---|
| `Q4_K_M` | ~0.4 GB | Best all-round balance |
| `Q5_K_M` | ~0.5 GB | Higher quality |
| `Q8_0` | ~0.7 GB | Near-lossless |
| `IQ3_M` / `IQ4_NL` | ~0.3–0.4 GB | Ultra-compact variants |

Test the server at `http://127.0.0.1:8080/v1/chat/completions`:

```bash
curl http://127.0.0.1:8080/v1/chat/completions \
    -H "Content-Type: application/json" \
    -d '{"messages": [{"role": "user", "content": "Hello, who are you?"}], "temperature": 0.7, "max_tokens": 256}'
```

## 3. vLLM: High-Throughput Inference

[vLLM](https://docs.vllm.ai/) exposes an OpenAI-compatible API, but its real role is a specialized **LLM inference engine**: because concurrent requests each have their own prompt length, KV state, and stopping rule, it schedules token streams at the token level rather than wrapping `model.generate()` in a server.

### PagedAttention, continuous batching, and memory sharing

**PagedAttention** applies OS virtual-memory paging to the KV cache, replacing the traditional contiguous per-request buffer:

- The cache is split into fixed-size **blocks** allocated on demand; a per-sequence **page table** maps logical token positions to non-contiguous blocks, eliminating fragmentation.
- **Continuous batching** slots new requests into the batch as soon as blocks and compute free up, instead of waiting for the longest sequence in a static batch.
- **Memory sharing** points requests with identical prompt prefixes at the same physical KV blocks, cutting memory use and time-to-first-token.

### Custom accelerator compilation

vLLM traces the forward pass with `torch.compile` into an `fx.GraphModule`. To target a new backend, subclass `vllm.platforms.interface.Platform`, override `get_compile_backend`, and implement `compile(fx_graph, example_inputs, compiler_config)` to lower the graph for the target device.
