# Portfolio/source review - 16 December 2026

The current CSV has 1,050 rows and 1,050 distinct model labels. Earlier 50-car
README content and links to absent CLI/NLP files were replaced with the actual
Streamlit/expert-system workflow. Fixed 4–6-question, trained-catalogue and
production-quality performance claims are not established by the checked source.

A targeted scan of 152 reachable historical blobs found no matching AWS access
key, common provider token or private-key header. This is not a complete security
certification. Runtime environment/Streamlit secrets and local JSON interaction
logs are ignored. Historical logs still exist; no history purge is claimed.

Verification: the knowledge base loaded 1,050 candidates, produced a first
question and returned ten structured-preference recommendations. Streamlit
AppTest rendered both game and recommendation modes without exceptions using a
90-second test timeout after imports were initialized. An earlier 30-second
startup attempt timed out, so no startup-latency claim is made. The existing
Selenium test requires an independently served application and was not run.

No serialized model was loaded, external dataset downloaded, paid model called
or production deployment modified. The auxiliary joblib model is separate from
the active expert engine. Only trusted serialized model files may be loaded.

The download-script citation and Kaggle database/content licence metadata are
recorded in CREDITS.md. Exact processed-table lineage and derived-attribute
accuracy remain unverified. Source visibility is unchanged; no blanket code/data
reuse licence or independent model-accuracy result is asserted.


## Licence follow-up - 16 December 2026

Current code licence: MIT (original code; data/model/Jenkinsfile exclusions). This supersedes the earlier no-code-licence snapshot where applicable. Contributor history, external copyright notices and permission-pending asset exclusions remain. Read LICENSE, LICENSES.md and CREDITS.md. No third-party permission is represented as granted merely by adding this licence.
