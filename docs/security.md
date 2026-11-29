# Security considerations

This is a source-based review of `252f22181ac4`, prepared 29 November 2026; it is not a security certification or exhaustive penetration test.

## Trust boundaries

- Only load trusted joblib artifacts.
- URL fetching requires SSRF controls before hosting for untrusted users.
- Prediction logs can retain article text and source URLs; treat them as data with retention needs.

## Known implementation limits

- The classifier measures resemblance to training labels, not factual truth.
- The headline accuracy can reflect publisher and domain artifacts. A stylometry result also remains an in-distribution estimate.
- Optional cross-validation in train.py receives TF-IDF fitted on the entire training partition before CV; its validation folds are not isolated from vocabulary/IDF fitting.
- The Python src/ files are byte-identical to BrilliBlanco/fak3_News_detection at the inspected heads; these should not be presented as two independent projects.

## Evidence

- [src/train.py](../src/train.py) — Split, TF-IDF training, baselines and model artifacts.
- [src/preprocessing.py](../src/preprocessing.py) — Text cleaning and data loading.
- [src/predict.py](../src/predict.py) — Text, file, URL and CSV inference.
- [src/extract.py](../src/extract.py) — URL and image input extraction.
- [app.py](../app.py) — Streamlit interface.
- [reports](../reports) — Committed analysis outputs.
- [tests](../tests) — Pipeline and analysis checks.

## Verification still required

python -m pytest -q tests runs offline unit checks. Data/model-dependent checks may skip before setup and training. Existing reports are historical artifacts, not measurements rerun in this audit.

Put vectorization inside each cross-validation fold, add independent-corpus evaluation and identify the canonical team repository.

Do not put credentials, real personal records or internal topology into public issues or demonstration artifacts. Report suspected sensitive-data exposure privately to the maintainers; no dedicated security contact or response SLA is asserted here.
