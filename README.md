# Machine Learning Learning Notebooks

Short, visual notebooks for understanding classical machine learning from first principles.

## Start here

### 1. Install `uv`

If `uv` is not installed, follow the official installation instructions: <https://docs.astral.sh/uv/getting-started/installation/>.

### 2. Create and sync the environment

From this folder, run:

```powershell
uv sync
```

This reads `pyproject.toml`, creates or updates `.venv`, installs the notebook dependencies (including `ipykernel`), and writes/updates `uv.lock`.

### 3. Open the first notebook

Open `01_supervised_learning_workflow.ipynb` in VS Code. If prompted, select the workspace environment at `.venv\Scripts\python.exe` as the notebook kernel. Run the cells from top to bottom.

## Dependency files

- `pyproject.toml` is the source of truth for the project and is what `uv sync` reads.
- `uv.lock` records the resolved versions for repeatable syncs.
- `requirements.txt` lists the same direct dependencies for tools that use pip requirements files. If you change dependencies, update both `requirements.txt` and `pyproject.toml`, then run `uv sync`.

To use the requirements file with uv instead of the project workflow:

```powershell
uv pip sync requirements.txt --python .venv\Scripts\python.exe
```

## Notebook style

Each notebook is designed to skim quickly: plain-English explanations, compact tables, Mermaid diagrams where supported, rendered plots, and runnable code. Exported figures live in `assets/`.

## Notebook series

| # | Notebook | Focus | Status |
| :--- | :--- | :--- | :--- |
| 1 | `01_supervised_learning_workflow.ipynb` | Features/targets, train/test split, baselines, overfitting, and data leakage | Ready |
| 2 | `02_linear_regression.ipynb` | Linear fit, coefficients, residuals, scaling, native-Python gradient descent, and regression metrics | Ready |
| 3 | `03_logistic_regression.ipynb` | Probabilities, sigmoid, decision thresholds, native-Python flow, confusion matrix, ROC-AUC, and class imbalance | Ready |
| 4 | `04_generalization_and_regularization.ipynb` | Underfitting vs. overfitting, L1/L2/Elastic Net regularization, `cross_val_score`, and `Pipeline` leakage prevention | Ready |
| 5 | `05_nonlinear_patterns_and_svm.ipynb` | Polynomial features, SVM hard/soft margins, `C`, and visual kernel boundaries | Ready |
| 6 | `06_ensembles_random_forests_and_boosting.ipynb` | Bagging vs. boosting, Random Forests, `HistGradientBoosting`, tabular trade-offs, and competition workflow | Upcoming |
| 7 | `07_hyperparameter_tuning_and_model_selection.ipynb` | Parameters vs. hyperparameters, bounded grid/random search with CV without touching `X_test` | Upcoming |
| 8 | `08_interpreting_and_operating_models.ipynb` | Error analysis, permutation importance, probability calibration, drift monitoring, and production pipelines | Upcoming |

### Upcoming modern-method extensions
- **Tabular foundation models:** Introducing TabPFN for small tabular datasets and comparing it against logistic regression and boosted trees.
- **AutoML:** Letting an AutoML tool search candidate pipelines, then inspecting its validation strategy, chosen model, and trade-offs.
