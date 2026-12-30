---
title: Coding Guidelines
date: 2025-09-28
updated: 2026-12-29
categories:
  - "Programming"
tags:
  - "reference"
  - "coding-guidelines"
  - "c++"
  - "python"
  - "shell"
  - "yaml"
sticky: 16
excerpt: "Language-specific coding guidelines, available for download as standalone AGENTS.md files."
---

Language-specific coding conventions and environment expectations are maintained as standalone `AGENTS.md` files that you can drop directly into a project root for human contributors and coding agents.

## Download `AGENTS.md`

| Language | View Raw | Quick Fetch |
|---|---|---|
| **C++** | [View](/static/coding-guidelines/cpp/AGENTS.md) | `curl -fsSL https://jifengwu2k.github.io/static/coding-guidelines/cpp/AGENTS.md -o AGENTS.md` |
| **Python** | [View](/static/coding-guidelines/python/AGENTS.md) | `curl -fsSL https://jifengwu2k.github.io/static/coding-guidelines/python/AGENTS.md -o AGENTS.md` |
| **Shell** | [View](/static/coding-guidelines/shell/AGENTS.md) | `curl -fsSL https://jifengwu2k.github.io/static/coding-guidelines/shell/AGENTS.md -o AGENTS.md` |
| **Web Scraping** | [View](/static/coding-guidelines/web-scraping/AGENTS.md) | `curl -fsSL https://jifengwu2k.github.io/static/coding-guidelines/web-scraping/AGENTS.md -o AGENTS.md` |
| **YAML** | [View](/static/coding-guidelines/yaml/AGENTS.md) | `curl -fsSL https://jifengwu2k.github.io/static/coding-guidelines/yaml/AGENTS.md -o AGENTS.md` |

## Overview by Language

### C++

- **Philosophy**: Prioritize modularity, clarity, and accelerator portability (GPU/FPGA/HLS) over manual low-level hacks; treat C++ as a platform-level language with explicit POSIX + Itanium ABI expectations.
- **Naming & Layout**: 4-space indentation; `snake_case` for functions, variables, and filenames (`.c`, `.m`, `.mm`, `.cpp`, `.h`, `.hpp`); `CamelCase` without underscores for types/structs/classes; `#ifndef FILENAME_EXT` include guards.
- **Types & Idioms**: Plain-data `struct`s vs. RAII resource-owning `class`es; C++20 concepts (`<concepts>`, `<ranges>`) over inheritance; `std::variant` state machines and coroutines over scattered flags; exceptions by default and fail-fast assertions.

### Python

- **Compatibility**: Dual Python 2/3 and POSIX/NT support (`sys.version_info`, `posix-or-nt`, `%` string formatting, PEP 484 `# type: ...` type comments, `six.with_metaclass`, explicit `object` base classes with `__slots__`).
- **System & Path Boundaries**: Separate user-facing paths from canonical internal paths via `fspathverbs` (no `pathlib`); avoid `subprocess`, `platform`, and `multiprocessing` in favor of focused cross-platform packages or PyQt/PySide.
- **Structure & Packaging**: One file = one module = one purpose; preserve requested single-file shapes; publish general helpers as standalone PyPI packages instead of `utils.py`; include copyright headers, `README.md`, `requirements.txt`, `pyproject.toml`, and `setup.cfg`.

### Shell

- **POSIX String & Pipeline Idioms**: Parameter expansion suffix stripping (`${s%%"$sep"*}`, `${s%"$sep"*}`), `{ cmd1; cmd2; } | next` grouping, and `find ... -print0 | xargs -0` for arbitrary filenames.
- **Concurrency & Process Management**: GNU `parallel` (`--ungroup`, `-j`, `--halt soon,fail=1`, `bash -c ::: ...`), `ps aux | grep ... | grep -v grep | awk '{print $2}'` process cleanup, and `cat ... | dd of=... status=progress` streaming.
- **CLI Parsing**: Standard POSIX `getopts` with leading `:` optstrings (`while getopts ':abc:d:' name`).

### Web Scraping

- **Snapshot-first Workflow**: Save raw snapshots first and parse later; spot-check representative pages before designing to map structural variability, missing fields, and edge cases.
- **Faithful Raw Layer**: Mirror the page's headings and groupings 1:1 for traceability; preserve original display strings and allow null for absent fields—no lossy cleanup, type coercion, or derived values—deferring domain normalization downstream.
- **DOM-driven Extraction**: Prefer DOM anchors and XPath over regex or ad-hoc string operations; traverse root-to-child nodes in one pass; validate extractors across the corpus (null coverage, suspicious values) and refine scripts, schemas, and data iteratively.

### YAML

- **Static Data (Markdown–JSON Hybrid + `#` Comments)**: Use YAML exclusively for single-document, self-contained static structured data in the JSON data model—combining Markdown's 2-space outline readability and unquoted plain strings with JSON's strict scalar types, plus `#` comments that neither Markdown nor JSON supports (omitting directives, multi-document markers, anchors/aliases/merge keys, tags, and embedded expressions or scripts).
- **2-Space Non-Empty Block Layout**: Indent by 2 spaces per level, indent `- ` by 2 spaces under its parent key with nested mapping keys starting on the `- ` line, write every mapping and sequence as a non-empty block collection with plain identifier keys, and represent empty or absent collections via `null` or key omission.
- **JSON-Aligned Single-Line Scalars**: Keep scalars on one line; quote strings when and only when needed for syntax or type disambiguation using JSON double quotes and escapes (`"..."`), and use lowercase `true`/`false`, lowercase `null`, and base-10 numbers in the JSON / strict-YAML intersection (`0`, `42`, `-17`, `0.25`, `1.25e-4`).
