# Fake-news text classification and evaluation

A text-classification study and Streamlit demo that compares TF-IDF models and examines publisher leakage, evaluation limits and error patterns.

**Status:** Research or experimental project. Source reviewed on 29 November 2026 at `252f22181ac4`. This status does not imply production readiness.

[Architecture](docs/architecture.md) · [Development log](docs/development-log.md) · [Design decisions](docs/design-decisions.md) · [Security](docs/security.md) · [Earlier project reference](docs/project-reference.md)

## What is implemented

| Location | Responsibility |
|---|---|
| [src/train.py](src/train.py) | Split, TF-IDF training, baselines and model artifacts |
| [src/preprocessing.py](src/preprocessing.py) | Text cleaning and data loading |
| [src/predict.py](src/predict.py) | Text, file, URL and CSV inference |
| [src/extract.py](src/extract.py) | URL and image input extraction |
| [app.py](app.py) | Streamlit interface |
| [reports](reports) | Committed analysis outputs |
| [tests](tests) | Pipeline and analysis checks |

**Stack:** Python, scikit-learn, pandas, NumPy, SciPy, Streamlit, SQLite, joblib.

## Setup and run

Commands below start in the repository root unless an explicit directory change is shown.

Use a Python version compatible with the dependency ranges; a clean install was not reproduced here. setup_data.py extracts archive.zip. Models must be trained before inference. OCR additionally needs the native Tesseract executable; it is not supplied by pytesseract alone.

```powershell
python -m venv .venv
.\.venv\Scripts\python -m pip install -r requirements.txt
.\.venv\Scripts\python src/setup_data.py
.\.venv\Scripts\python src/train.py
.\.venv\Scripts\python -m streamlit run app.py
```

## Verification

python -m pytest -q tests runs offline unit checks. Data/model-dependent checks may skip before setup and training. Existing reports are historical artifacts, not measurements rerun in this audit.

Audit run: 64 tests passed and 14 skipped. The skipped checks need data or trained artifacts; no model-training or accuracy result was reproduced.

## Known limitations

- The classifier measures resemblance to training labels, not factual truth.
- The headline accuracy can reflect publisher and domain artifacts. A stylometry result also remains an in-distribution estimate.
- Optional cross-validation in train.py receives TF-IDF fitted on the entire training partition before CV; its validation folds are not isolated from vocabulary/IDF fitting.
- The Python src/ files are byte-identical to BrilliBlanco/fak3_News_detection at the inspected heads; these should not be presented as two independent projects.

## Proposed next step

Put vectorization inside each cross-validation fold, add independent-corpus evaluation and identify the canonical team repository.

## License

No project license file is present at the repository root in this snapshot. No new license has been selected; retain all existing third-party notices.

## Existing demonstration material

- [Analysis figure: leakage audit](reports/figures/leakage_audit.png) — retained artifact; not a fresh audit result.
