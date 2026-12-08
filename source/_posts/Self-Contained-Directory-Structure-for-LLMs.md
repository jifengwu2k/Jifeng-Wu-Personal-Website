---
title: "Self-Contained Directory Structure for LLMs"
date: 2026-12-08
updated: 2026-12-08
categories:
  - "AI and Machine Learning"
tags:
  - "reference"
  - "coding-guidelines"
  - "llm"
  - "machine-learning"
  - "pytorch"
  - "python"
  - "huggingface"
  - "data-structures"
sticky: 3
excerpt: "An explicit, self-contained directory structure for LLMs—embedded byte-level tokenization, lean PyTorch modules with explicit in-place KV caching, and a state_dict-mirrored weight tree—for humans and agents to read and modify directly."
---

An explicit, self-contained directory structure for LLMs that lets both humans and agents directly read and write any part of a model's tokenizer, architecture, or weights. It serves as a clean starting point for repurposing, fine-tuning, or optimizing LLMs for specific deployments.

All Python code in the directory adheres to [`https://jifengwu2k.github.io/static/coding-guidelines/python/AGENTS.md`](https://jifengwu2k.github.io/static/coding-guidelines/python/AGENTS.md). Avoid introducing third-party dependencies beyond `torch`, `typing`, and data structure libraries (e.g., `sortedcontainers`).

## `tokenizer.py`

A self-contained module supplying the following two entrypoint functions:

- `encode(text: List[Text]) -> Dict[Text, torch.Tensor]`
- `decode(ids: torch.Tensor, skip_special_tokens: bool) -> List[Text]`

Guidelines:

- No external data files. Embed all data directly in `tokenizer.py` as module-level constants.
- Convert `text` into raw UTF-8 bytes and operate on that.
- Implement helper functions as required.
- Avoid using regular expressions, and prefer automata over hand-written imperative string scanners.
- Prefer a streaming generator pipeline that scans bytes once and in `O(n)` time.

## `model.py`

A self-contained module defining the model's `torch.nn.Module` classes:

- Minimal skeletal modules: Direct `torch.nn.Module` subclasses composing standard `torch.nn` building blocks (`nn.Embedding`, `nn.Linear`, `nn.ModuleList`, etc.) so submodule attribute paths match `state_dict` keys 1-to-1.
- Minimal `__init__` (no config objects; precompute static buffers): Initializes only the child modules, `nn.Parameter`s (with their shapes and `requires_grad` flags), persistent buffers, non-persistent buffers, and instance attributes referenced by `forward`, while hoisting all input-independent tensor calculations (such as full-context RoPE `cos`/`sin` tables) into `__init__` as precomputed non-persistent buffers. Values invariant across all instances of a module class are written directly as literals rather than threaded through a `Config` object; only values that vary across instances of the same class become constructor parameters.
- Lean `forward` (input-dependent math only; explicit in-place KV cache): Executes only input-dependent tensor operations with `torch` / `torch.nn.functional`, with auxiliary helpers inlined, unused branches, callback hooks, and redundant shape/device validation removed, and static schedules or unused prefix index tensors never allocated or recomputed per step, returning a fixed tensor output rather than flag-dependent tuples or dataclasses. Accept the KV cache as an explicit, `None`-able tensor parameter (`Optional[torch.Tensor]`) that is written to in place when provided and skipped when `None`, avoiding opaque `Cache` wrappers while keeping `forward`'s return signature invariant.

## `weights/`

A directory tree storing every `state_dict` entry as an individual file whose relative path mirrors its dot-separated key—for example, `lm_head.weight` is stored at `weights/lm_head/weight.pt`, and `model.layers.9.self_attn.k_proj.weight` at `weights/model/layers/9/self_attn/k_proj/weight.pt`.

Each `.pt` file is a serialized detached CPU PyTorch tensor (`tensor.detach().cpu()`) containing only data, shape, and `dtype`, with no device information and no surrounding dictionary or class wrapper. This explicit hierarchy makes it straightforward to inspect parameters on disk, partially load or replace individual weights, and manage weight storage and device placement manually.
