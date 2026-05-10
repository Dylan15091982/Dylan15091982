# CLAUDE.md

Ten plik zawiera wskazówki dla Claude Code (claude.ai/code) podczas pracy z kodem w tym repozytorium.

## Przegląd repozytorium

Jest to osobiste repozytorium do nauki na podstawie [kursu NLP Hugging Face](https://huggingface.co/learn/nlp-course/) (edycja niemieckojęzyczna), uzupełnione o plik referencyjny dla Androida. Zawiera notebooki Jupyter tworzone w Google Colab.

## Struktura repozytorium

- `course/de/chapter1/` — notebooki rozdziałów kursu NLP Hugging Face w języku niemieckim. Pliki mają format nazwy `sectionN.ipynb`.
- `PermissionActivity.txt` — źródło Java dla Androida zakodowane w Base64 (`com.android.cts.permissionapp.PermissionActivity`), narzędzie CTS obsługujące sprawdzanie i żądanie uprawnień przez intenty i broadcasty. Dekodowanie: `base64 -d`.

## Uruchamianie notebooków

Notebooki są przeznaczone dla Google Colab. Aby uruchomić lokalnie, najpierw zainstaluj wymagane biblioteki:

```bash
pip install datasets evaluate transformers[sentencepiece]
```

Następnie uruchom Jupyter:

```bash
jupyter notebook course/de/chapter1/section10.ipynb
```

## Kluczowe konwencje

- Notebooki instalują własne zależności przez `!pip install` w pierwszej komórce — stosuj ten wzorzec w nowych notebookach.
- Wywołania `pipeline()` Hugging Face w tym kursie celowo pomijają nazwy modeli, aby pokazać wartości domyślne (np. `pipeline("ner")`). W kodzie produkcyjnym zawsze podawaj model i wersję jawnie.
- Sekret Colaba `HF_TOKEN` jest wymagany do uwierzytelnionego dostępu do Huba; bez niego dostępne są tylko modele publiczne.
