# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Overview

This is a personal learning repository for the [Hugging Face NLP Course](https://huggingface.co/learn/nlp-course/) (German language edition), supplemented by an Android reference file. It contains Jupyter notebooks authored in Google Colab.

## Repository Structure

- `course/de/chapter1/` — German-language chapter notebooks from the Hugging Face NLP course. Files follow the naming pattern `sectionN.ipynb`.
- `PermissionActivity.txt` — Base64-encoded Android Java source (`com.android.cts.permissionapp.PermissionActivity`), a CTS utility that handles permission checking and requesting via intents and broadcasts. Decode with `base64 -d`.

## Running Notebooks

Notebooks are designed for Google Colab. To run locally, install the required libraries first:

```bash
pip install datasets evaluate transformers[sentencepiece]
```

Then launch Jupyter:

```bash
jupyter notebook course/de/chapter1/section10.ipynb
```

## Key Conventions

- Notebooks install their own dependencies via `!pip install` in the first cell — replicate this pattern in new notebooks.
- Hugging Face `pipeline()` calls in this course intentionally omit model names to demonstrate defaults (e.g., `pipeline("ner")`). In production code, always specify the model and revision explicitly.
- The `HF_TOKEN` Colab secret is expected for authenticated Hub access; without it, only public models are available.
