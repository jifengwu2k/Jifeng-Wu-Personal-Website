---
title: "Self-Contained Directory Structure for Deep Learning Models"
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
sticky: 8
excerpt: "An explicit, self-contained directory structure for deep learning models—lean PyTorch modules, a state_dict-mirrored weight tree, and LLM-specific embedded byte-level tokenization—for humans and agents to read and modify directly."
---

An explicit, self-contained directory structure for deep learning models that lets both humans and agents directly read and write any part of a model's architecture, weights, or (for LLMs) tokenizer. It serves as a clean starting point for repurposing, fine-tuning, or optimizing models for specific deployments.

All Python code in the directory adheres to [`https://jifengwu2k.github.io/static/coding-guidelines/python/AGENTS.md`](https://jifengwu2k.github.io/static/coding-guidelines/python/AGENTS.md). Avoid introducing third-party dependencies beyond `torch`, `typing`, and data structure libraries (e.g., `sortedcontainers`).

## General Deep Learning Components

### `model.py`

A self-contained module defining the model's `torch.nn.Module` classes:

- Minimal skeletal modules: Direct `torch.nn.Module` subclasses composing standard `torch.nn` building blocks (`nn.Embedding`, `nn.Linear`, `nn.ModuleList`, etc.) so submodule attribute paths match `state_dict` keys 1-to-1.
- Minimal `__init__` (no config objects; precompute static buffers): Initializes only the child modules, `nn.Parameter`s (with their shapes and `requires_grad` flags), persistent buffers, non-persistent buffers, and instance attributes referenced by `forward`, while hoisting all input-independent tensor calculations (such as full-context RoPE `cos`/`sin` tables) into `__init__` as precomputed non-persistent buffers. Values invariant across all instances of a module class are written directly as literals rather than threaded through a `Config` object; only values that vary across instances of the same class become constructor parameters.
- Lean `forward` (input-dependent math only; explicit in-place state/KV cache): Executes only input-dependent tensor operations with `torch` / `torch.nn.functional`, with auxiliary helpers inlined, unused branches, callback hooks, and redundant shape/device validation removed, and static schedules or unused prefix index tensors never allocated or recomputed per step, returning a fixed tensor output rather than flag-dependent tuples or dataclasses. When stateful caching is needed (such as an autoregressive KV cache), accept the cache as an explicit, `None`-able tensor or tensor list parameter using Hugging Face conventions (`Optional[torch.Tensor]` or `Optional[List[torch.Tensor]]`) that is written to in place when provided and skipped when `None`, avoiding opaque `Cache` wrappers while keeping `forward`'s return signature invariant.
  - Device-agnostic and accelerator-friendly: avoid data-dependent operations, dynamic slicing operations, and host-device syncs; must be able to produce a limited number of static compute graphs.
  - Assume inputs are batched.
- Keep `torch.nn.Module` subclasses to `__init__` and `forward` only: put inference wrappers (e.g., encode/decode helpers, autoregressive decoding, DDIM sampling loops, condition mixing, and load) as top-level module functions rather than methods on the model class.

### `weights/`

A directory tree storing the model's `state_dict` entries on disk:

- `state_dict`-mirrored directory hierarchy: Every `state_dict` tensor entry is stored as an individual `.pt` file whose relative path mirrors its dot-separated key—for example, `lm_head.weight` is stored at `weights/lm_head/weight.pt`, and `model.layers.9.self_attn.k_proj.weight` at `weights/model/layers/9/self_attn/k_proj/weight.pt`.
- Bare detached CPU tensors: Each `.pt` file is a serialized detached CPU PyTorch tensor (`tensor.detach().cpu()`) containing only data, shape, and `dtype`, with no device information and no surrounding dictionary or class wrapper.
- Direct inspection and granular control: Parameters can be inspected directly on disk, partially loaded or replaced individually, and managed manually across storage and target devices.

### `README.md`

- Make every example independently runnable: do not carry variables across sections, and explicitly explain non-obvious inference conventions.

## LLM-Specific Components

### `tokenizer.py`

A self-contained module supplying the following two entrypoint functions:

- `encode(text: Sequence[Text]) -> Dict[Text, torch.Tensor]` (the returned dictionary should have `"input_ids"`, `"attention_mask"`, etc. as keys, with values as tensors using Hugging Face `(B, S)` conventions. They are passed to the model as input.)
- `decode(ids: torch.Tensor, skip_special_tokens: bool) -> List[Text]` (the input tensor uses Hugging Face `(B, S)` conventions.)

Guidelines:

- No external data files. Embed all data directly in `tokenizer.py` as module-level constants.
- Convert `text` into raw UTF-8 bytes and operate on that.
- Implement helper functions as required.
- Avoid using regular expressions, and prefer automata over hand-written imperative string scanners.
- Prefer a streaming generator pipeline that scans bytes once and in `O(n)` time.

### `chat.py` (Instruction-Tuned LLMs)

A self-contained, strongly typed module defining the model's single-conversation chat state and turn/delta types:

- `Tool(name: Text, description: Text, parameters: Dict[Text, Any])`
- `ToolCall(tool: Tool, arguments: Dict[Text, Any])`
- `ToolMessage(tool_call: ToolCall, content: Text)`
- `AssistantDelta(content: Text, reasoning_content: Text, tool_calls: List[ToolCall], finish_reason: Optional[Text], consumed_tokens: int)`
- `Chat`: Stateful conversation buffer owning pre-allocated `(1, context_size)` `torch.long` tensors `input_ids` and `attention_mask`, active token count `length: int`, and valid KV-cache prefix cursor `cached_length: int` (`0 <= cached_length <= length`):
  - `__init__(self, context_size: int, system_prompt: Text = "", tools: Optional[Sequence[Tool]] = None) -> None`
  - `reset(self) -> None`
  - `append_user_message(self, content: Text) -> None`
  - `append_assistant_message(self, content: Text, tool_calls: Optional[Sequence[ToolCall]] = None, reasoning_content: Text = "") -> None`
  - `append_tool_messages(self, tool_messages: Sequence[ToolMessage]) -> None`
  - `begin_assistant_turn(self) -> None`
  - `append_assistant_tokens(self, token_ids: Sequence[int]) -> AssistantDelta`
  - `mark_cached(self, up_to: Optional[int] = None) -> None`

Properties:

- Self-contained formatting: Encodes conversation structure, tool schemas, messages, and incremental assistant outputs directly in Python without external template files or Jinja, keeping structural control tokens distinct from untrusted text tokens. Avoid using regular expressions, and prefer automata over hand-written imperative string scanners.
- Static-shape in-place buffers and explicit cache cursor: Pre-allocates `input_ids` and `attention_mask` once to `(1, context_size)` (maintaining `1` on `:length` and `0` on `length:context_size` across appends, compactions, and `reset()`), clamps `cached_length` to the preserved prefix whenever an operation rewrites earlier tokens in place, and advances `cached_length` to `length` (or `up_to`) on `mark_cached(...)`.
- Batch-capable assistant deltas: `append_assistant_tokens` accepts one or more sampled token IDs, commits tokens in place up to `len(token_ids)` or the first end-of-turn token (ignoring any trailing tokens past end-of-turn), and returns an `AssistantDelta` reporting `consumed_tokens`, newly completed `content` and `reasoning_content`, parsed `tool_calls`, and `finish_reason` (`None` while generating; `"stop"` or `"tool_calls"` once the turn terminates).
