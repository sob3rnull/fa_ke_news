# Architecture

Reviewed 29 November 2026 at `252f22181ac4`.

A text-classification study and Streamlit demo that compares TF-IDF models and examines publisher leakage, evaluation limits and error patterns.

## Component and data flow

```mermaid
flowchart LR
  D["Dataset"] --> C["Cleaning and split"] --> V["Training TF-IDF"] --> M["NB / SVM / logistic regression"]
  M --> E["Evaluation and reports"]
  U["Streamlit or CLI input"] --> I["Saved vectorizer and models"] --> O["Prediction and explanation"]
```

- [src/train.py](../src/train.py) — Split, TF-IDF training, baselines and model artifacts.
- [src/preprocessing.py](../src/preprocessing.py) — Text cleaning and data loading.
- [src/predict.py](../src/predict.py) — Text, file, URL and CSV inference.
- [src/extract.py](../src/extract.py) — URL and image input extraction.
- [app.py](../app.py) — Streamlit interface.
- [reports](../reports) — Committed analysis outputs.
- [tests](../tests) — Pipeline and analysis checks.

## Runtime and dependencies

Python, scikit-learn, pandas, NumPy, SciPy, Streamlit, SQLite, joblib.

Use a Python version compatible with the dependency ranges; a clean install was not reproduced here. setup_data.py extracts archive.zip. Models must be trained before inference. OCR additionally needs the native Tesseract executable; it is not supplied by pytesseract alone.

## Boundaries and limitations

- The classifier measures resemblance to training labels, not factual truth.
- The headline accuracy can reflect publisher and domain artifacts. A stylometry result also remains an in-distribution estimate.
- Optional cross-validation in train.py receives TF-IDF fitted on the entire training partition before CV; its validation folds are not isolated from vocabulary/IDF fitting.
- The Python src/ files are byte-identical to BrilliBlanco/fak3_News_detection at the inspected heads; these should not be presented as two independent projects.

See [security](security.md) for trust boundaries and [design decisions](design-decisions.md) for trade-offs.
