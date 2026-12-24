# Experiment Results

Execution completed on 2026-12-24. Local commands ran with Python 3.12.6; the GitHub Actions workflow uses Python 3.11 as specified in the lab guide.

| Experiment stage | Observed output / reference | Status |
| --- | --- | --- |
| Local model training | Test accuracy: 0.97; saved `iris_model.joblib` | Passed |
| Local pytest execution | `5 passed` (one third-party pytest plugin deprecation warning) | Passed |
| GitHub Actions successful run | [Run 51517815886](https://github.com/yoo43/Mite-ML-Ops-Program/actions/runs/51517815886) | Passed |
| GitHub Actions failed test run | [Run 51517862203](https://github.com/yoo43/Mite-ML-Ops-Program/actions/runs/51517862203): automated tests failed and model training was skipped | Expected failure |
| Recovered successful run | [Run 51518055923](https://github.com/yoo43/Mite-ML-Ops-Program/actions/runs/51518055923): all workflow steps succeeded | Passed |

The run links above are the evidence references for the GitHub Actions stages. No separate PNG screenshots are included.
