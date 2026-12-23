# CI/CD Workflow with CML

Continuous Integration asks: "Can this change be merged safely?". In Machine Learning, that question includes code, data access, training behavior, and metrics. [CML](https://cml.dev/) lets a GitHub Actions workflow post model results directly on a pull request so reviewers can inspect them before merging.

## CI/CD in Machine Learning

Traditional CI often checks code only: install dependencies, run tests, and build the application. ML CI/CD usually has extra moving parts:

- Data can change independently from code.
- Training jobs need a repeatable way to fetch or recreate data.
- Model quality must be evaluated with metrics, not just successful execution.
- Experiment results should be visible to reviewers.

This repository combines DVC, MLflow and CML to demonstrate that pattern.

```mermaid
flowchart TD
    A["Pull request opened"] --> B["GitHub Actions runner"]
    B --> C["Download taxi data"]
    C --> D["Train XGBoost model"]
    D --> E["Log run to local MLflow"]
    D --> F["Write metrics.txt"]
    F --> G["CML comments on PR"]
```

## Training script

[`src/train.py`](src/train.py) trains an XGBoost regressor on the Green Taxi Trip dataset. It:

- calculates trip duration from pickup and dropoff timestamps,
- keeps trips between 1 and 60 minutes,
- builds route and distance features,
- trains a `DictVectorizer` plus `XGBRegressor` pipeline,
- logs train and test RMSE to MLflow,
- writes `metrics.txt` when run with `--cml-run`,
- takes `--n-estimators` (default 100) so you can change the main training parameter without editing code.

Run it locally after downloading the data and configuring MLflow:

```bash
export MLFLOW_TRACKING_URI="sqlite:///mlflow.db"
uv run python src/train.py --cml-run
cat metrics.txt
```

The local clean run should produce a `metrics.txt` file shaped like this:

```text
# Training Metrics

- n_estimators: 100
- RMSE on the train set: 4.6850
- RMSE on the test set: 5.0074
- Rows before filtering: 48326
- Rows after filtering: 46307
```

The exact values can move slightly across library versions, but the train and test RMSE should be in the same range. A much lower train RMSE than test RMSE is a sign that the model may be overfitting. The row count confirms how many trips remained after filtering out trips shorter than 1 minute or longer than 60 minutes.

## GitHub Actions workflow

This repository includes [`.github/workflows/cml.yaml`](.github/workflows/cml.yaml). The workflow runs on pull requests to `main`, downloads the data, trains the model, and posts the metrics back to the pull request.

```yaml
name: CML

on:
  pull_request:
    branches:
      - main

permissions:
  contents: read
  issues: write
  pull-requests: write

jobs:
  train-and-report:
    runs-on: ubuntu-latest
    timeout-minutes: 15
    steps:
      - uses: actions/checkout@v6

      - uses: astral-sh/setup-uv@v7
        with:
          version: "0.13.5"

      - uses: iterative/setup-cml@v2.1.0

      - name: Install dependencies
        run: uv sync --locked

      - name: Download taxi data
        run: |
          mkdir -p data
          curl -L --fail -o data/green_tripdata_2025-01.parquet \
            https://d37ci6vzurychx.cloudfront.net/trip-data/green_tripdata_2025-01.parquet

      - name: Check data matches DVC metadata
        # The DVC remote is local, so CI downloads the file instead of running
        # `dvc pull`, then checks that it is the exact version tracked in Git.
        run: |
          expected=$(awk '/md5:/ {print $3}' data/green_tripdata_2025-01.parquet.dvc)
          actual=$(md5sum data/green_tripdata_2025-01.parquet | cut -d' ' -f1)
          echo "expected=$expected actual=$actual"
          test "$expected" = "$actual"

      - name: Train model
        env:
          MLFLOW_TRACKING_URI: sqlite:///mlflow.db
        run: |
          uv run python src/train.py --cml-run

      - name: Publish CML report
        env:
          REPO_TOKEN: ${{ secrets.GITHUB_TOKEN }}
        run: |
          cat metrics.txt >> report.md
          cml comment create report.md
```

The workflow uses the built-in `GITHUB_TOKEN` through `REPO_TOKEN`, which CML uses to post the pull request comment. You do not need to configure extra credentials.

The `permissions` block keeps the token scoped to what this exercise needs: read the repository contents and write the CML report back to the pull request.

In the repository copy (`.github/workflows/cml.yaml`) each `uses:` line is pinned to a full commit SHA with the tag in a comment (for example `actions/checkout@<sha>  # v6`). A tag can be moved to different code later; a SHA cannot, so a compromised third-party action cannot change what your workflow runs.

The workflow uses separate named steps for dependency installation, data download, training, and reporting. That makes failures easier to locate in the GitHub Actions log.

The `timeout-minutes` setting keeps the pull request check bounded. If the data download, dependency installation, or training step hangs, GitHub stops the job and surfaces the failure in the pull request.

The workflow intentionally downloads the small monthly dataset during each pull request run. This keeps the exercise self-contained and avoids external data infrastructure configuration.

## Interpret the CML report

The report is useful because it moves model feedback into the same place where code review happens. Reviewers should look for whether:

- the workflow completed without download or training errors,
- train and test RMSE are close enough to avoid obvious overfitting,
- metric changes are expected for the branch,
- the branch changed code, data metadata, or both.

## Exercise

- Open a pull request that changes one training parameter, then compare the CML comment with the previous run.
- Add one more metric to `metrics.txt`, such as the number of rows before filtering.
- Temporarily change the data URL and read the workflow failure message, then restore it.
