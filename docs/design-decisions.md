# Design decisions

## Evidence and interpretation

Documented design: compare simple models with a one-keyword publisher baseline. Observed trade-off: interpretability and low compute cost, with substantial domain dependence. No verified record of choosing this stack over a specific neural alternative was found.

## Source anchors

- [src/train.py](../src/train.py) — Split, TF-IDF training, baselines and model artifacts.
- [src/preprocessing.py](../src/preprocessing.py) — Text cleaning and data loading.
- [src/predict.py](../src/predict.py) — Text, file, URL and CSV inference.
- [src/extract.py](../src/extract.py) — URL and image input extraction.
- [app.py](../app.py) — Streamlit interface.
- [reports](../reports) — Committed analysis outputs.
- [tests](../tests) — Pipeline and analysis checks.

## Trade-offs visible in the implementation

- The classifier measures resemblance to training labels, not factual truth.
- The headline accuracy can reflect publisher and domain artifacts. A stylometry result also remains an in-distribution estimate.
- Optional cross-validation in train.py receives TF-IDF fitted on the entire training partition before CV; its validation folds are not isolated from vocabulary/IDF fitting.
- The Python src/ files are byte-identical to BrilliBlanco/fak3_News_detection at the inspected heads; these should not be presented as two independent projects.

## Proposed improvement

Put vectorization inside each cross-validation fold, add independent-corpus evaluation and identify the canonical team repository.

This proposal is retrospective reviewer analysis, not an accepted roadmap or an implemented feature. No record proving a comparison with unspecified alternative technologies was found in the reviewed material. Existing project guides remain the source for any explicitly documented original rationale.
