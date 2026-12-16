# AutoMind — Car Guessing and Recommendation Expert System

**Code licence: MIT for original Sarthak-authored application code. External data/model artifacts and teammate Jenkinsfile contributions are excluded from that grant.** See [LICENSES.md](LICENSES.md).

Academic Python/Streamlit project developed August–October 2025, with later
DevOps and maintenance changes. The current checked-in knowledge base contains
**1,050 CSV rows and 1,050 distinct model labels**. Earlier versions used 50 cars;
the old README and references to removed NLP/CLI files no longer describe this tree.

## Implemented workflow

- Akinator-style car guessing with entropy/information-gain or Gini-based question
  selection, a belief distribution, rule-based reasoning and semantic car frames.
- Preference-based recommendations using the same expert-system evidence/ranking
  machinery, with brand, body type, fuel, era, budget and luxury preferences.
- Streamlit interaction, top hypotheses, explanations and local session logging.
- A separate scikit-learn random-forest price-segment helper exists in
  `automind/ml_model.py`; it is not the active guessing/recommendation engine.

The application does not train a foundation model or use a paid language-model
API. “1,050 model labels” describes the local snapshot, not verified current
market coverage, current vehicle prices or a trained recognition model.

## Run

Use Python 3.10+ and an isolated virtual environment:

```sh
python -m pip install -r requirements.txt
python -m streamlit run app.py
```

The repository's Selenium test expects an independently running server on port
80 and is not a self-contained algorithm test. Local verification used the
actual knowledge base/first-question/recommendation path and Streamlit AppTest
for both application modes; no fixed 4–6-question success rate is established.

## Attribution, data and limits

Sarthak Kulkarni's development/integration and later DevOps changes coexist with
AI-assisted implementation commits. Zayan's recorded contributions concern the
later Jenkins/Git coursework. See [CREDITS.md](CREDITS.md), which separates those
roles from established methods, libraries and external data.

The download script references Nehal Birla's CarDekho-derived Kaggle Vehicle
dataset. Its current metadata lists Open Database/Database Contents licensing;
the exact lineage of every row/derived attribute in the processed 1,050-row
snapshot is not independently established. Do not present inferred body-type,
luxury, era or price-category values as verified manufacturer data. No accuracy,
latency, question-count or real-world recommendation benchmark is claimed.
Internal belief scores are not calibrated purchase advice.

## Security and rights

No shared API credential or BYOK field is needed for the local expert system.
Keep runtime environment files, Streamlit secrets and interaction logs out of
Git. Session logs can contain user preferences; treat them accordingly.
Only load trusted joblib/pickle artifacts: those formats can execute code.
The bundled auxiliary model was not deserialized during this portfolio review.

Public source visibility is preserved. No new open-source licence has been
granted to the original contributions; external libraries/data retain their own
terms. See [LICENSES.md](LICENSES.md). Historical documents remain for provenance
and do not override this current scope.

## Public project overview and QR card

Read the [public project overview](https://combustrrr.github.io/project-overviews/automind/) or use the
[QR card and downloadable summary](docs/portfolio/README.md). Source-code
visibility, application licences and third-party rights remain unchanged.

## Code licence and external material

Original Sarthak-authored application code is [MIT licensed](LICENSE). The vehicle table, auxiliary model artifact and teammate Jenkinsfile are **not covered by that grant**. Their ownership, permissions contacts and unresolved reuse terms are recorded in [LICENSES.md](LICENSES.md). Dataset citation is not proof of redistribution permission.
