# CLAUDE.md

This file provides context for AI assistants working in this repository.

## Repository Overview

This is a personal educational/learning repository, not a production project. It contains two unrelated artifacts collected during individual study:

- An Android Java source file (base64-encoded)
- A German-language Jupyter notebook for an NLP course using Hugging Face Transformers

There is no build system, test suite, CI/CD pipeline, or dependency manifest.

## Repository Structure

```
Dylan15091982/
├── CLAUDE.md                          # This file
├── PermissionActivity.txt             # Base64-encoded Android Java source
└── course/
    └── de/
        └── chapter1/
            └── section10.ipynb        # German NLP course notebook (Hugging Face)
```

## File Descriptions

### `PermissionActivity.txt`

Base64-encoded Java source file. When decoded it is an Android `Activity` from the Android Compatibility Test Suite (CTS).

- **Package**: `com.android.cts.permissionapp`
- **License**: Apache 2.0 (Android Open Source Project, Copyright 2015)
- **Purpose**: Handles Android runtime permission requests and checks (`checkSelfPermission`, `requestPermissions`, `onRequestPermissionsResult`)

To inspect the decoded source:

```bash
base64 -d PermissionActivity.txt > PermissionActivity.java
```

This file is study material only — it is not compiled or run inside this repository.

### `course/de/chapter1/section10.ipynb`

A Jupyter notebook in German, corresponding to the end-of-chapter quiz for Chapter 1 of the Hugging Face NLP course.

- **Language**: Python 3.12
- **Human language**: German
- **Libraries used**: `transformers` (with `sentencepiece`), `datasets`, `evaluate`
- **Topics covered**: NLP pipelines — Named Entity Recognition (NER), fill-mask, zero-shot classification
- **Original environment**: Google Colab

To run locally:

```bash
pip install "transformers[sentencepiece]" datasets evaluate
jupyter notebook course/de/chapter1/section10.ipynb
```

## Git Conventions

- No enforced commit message style; historical messages are in mixed English and Polish
- No protected branches, no PR review requirements
- Development branch for AI-generated documentation: `claude/add-claude-documentation-7UYl6`

## Notes for AI Assistants

- **Do not assume production patterns**: there is no app to run, no server to start, no tests to execute.
- **No test suite**: do not suggest running tests as a verification step.
- **No build system**: there is no `make`, `gradle`, `npm`, or similar tool to invoke.
- **Scope changes narrowly**: any additions should match the educational, single-file nature of the existing content.
- **Notebook edits**: prefer editing cells in-place rather than restructuring the notebook layout.
