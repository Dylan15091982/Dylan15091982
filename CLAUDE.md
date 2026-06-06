# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Overview

This is an educational notebook repository from the [Hugging Face NLP Course](https://huggingface.co/learn/nlp-course), German language variant. It contains Jupyter notebooks that follow the course chapter/section structure under `course/de/`.

The notebooks are designed to be run in **Google Colab** (as reflected in commit messages), though they work in any Jupyter environment.

## Running Notebooks

Install dependencies (done inside each notebook's first cell):

```bash
pip install datasets evaluate transformers[sentencepiece]
```

To run a notebook locally:

```bash
jupyter notebook course/de/chapter1/section10.ipynb
```

No build step, no test suite, and no linting configuration exist in this repository.

## Repository Structure

Notebooks follow the path pattern `course/<language>/<chapter>/<section>.ipynb`. Currently only the German (`de`) track is present.

- `course/de/chapter1/section10.ipynb` — End-of-chapter quiz for Chapter 1, demonstrating Hugging Face `pipeline()` for NER, fill-mask, and zero-shot classification
- `PermissionActivity.txt` — Base64-encoded Android Java snippet (unrelated to the course content; an artifact from an earlier upload)

## Hugging Face Pipelines Used

The notebooks use the high-level `transformers.pipeline()` API. Tasks demonstrated so far:

| Task | Default model |
|------|--------------|
| `ner` (grouped_entities) | `dbmdz/bert-large-cased-finetuned-conll03-english` |
| `fill-mask` | `bert-base-cased` |
| `zero-shot-classification` | `facebook/bart-large-mnli` |

When adding or editing pipeline cells, always specify `model=` and a pinned revision to avoid the "no model supplied" warning and non-deterministic behavior across runs.

## HF Authentication

Notebooks run without authentication for public models, but a Colab secret named `HF_TOKEN` suppresses the auth warning and is required for gated/private models.
