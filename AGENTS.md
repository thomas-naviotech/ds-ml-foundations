# AGENTS.md

Repository guidelines for creating and maintaining the **Machine Learning Learning Notebooks** series. Follow these conventions across all new and updated notebooks.

---

## 1. Environment & Execution

- **Package manager**: `uv` with `pyproject.toml` as the source of truth (`uv.lock` for resolved versions; keep `requirements.txt` aligned if dependencies change).
- **Environment setup**: Run `uv sync` to create or update `.venv`.
- **Notebook execution**: Execute notebooks and Python commands using the virtual environment Python (`.venv\Scripts\python.exe` on Windows or `.venv/bin/python` on macOS/Linux).
- **Kernel**: Select the `.venv` Python interpreter as the Jupyter kernel when running notebooks.

---

## 2. Teaching & Content Approach

- **One core question/concept per notebook**, following the series sequence in `README.md`:
  1. `01_supervised_learning_workflow.ipynb` (existing; do not reorganize retroactively unless asked)
  2. Linear regression (fit, coefficients, residuals, feature scaling, native-Python gradient descent, MAE/MSE/RMSE/R²)
  3. Logistic regression (probabilities, sigmoid, threshold, native-Python flow, confusion matrix, precision/recall/F1, ROC-AUC, class imbalance)
  4. Generalization and regularization (underfitting/overfitting, L1/L2 with Ridge/Lasso/logistic regression, `cross_val_score`, `Pipeline` to prevent leakage)
  5. Nonlinear patterns and SVM (polynomial features, margins, `C`, kernels)
  6. Ensembles: random forests and boosting (bagging vs. boosting, `HistGradientBoosting`, tabular baselines, trade-offs, competition workflow)
  7. Hyperparameter tuning and model selection (parameters vs. hyperparameters, bounded grid/random search with CV)
  8. Interpreting and operating models (error analysis, permutation importance, calibration, production/drift)
- **Start with a simple baseline** (`DummyRegressor` / `DummyClassifier`) before comparing appropriate models on the same task, split, and evaluation metrics.
- **Explain the "why"**: Cover data, features, assumptions, metrics, and failure cases—not just API calls.
- **Native Python where illuminating**: Implement core mechanics in native Python for linear and logistic regression; use diagrams and scikit-learn demonstrations for more complex algorithms.
- **Skimmable style**: Plain-English explanations, compact Markdown tables, native Mermaid diagrams, rendered plots, and runnable top-to-bottom code.

---

## 3. Code & Notebook Structure Rules

### 3.1 Visualization Helper Separation
- **Always separate helper definitions from calling code**: Place all reusable plotting/diagram helper functions (and `PALETTE` / `matplotlib.rcParams` configuration) in a dedicated **Setup & Visualization Helpers** code cell near the top of the notebook.
- Workflow cells must only **call** those helper functions with the relevant data/arguments—never define multi-line plotting helpers inline inside workflow or modeling cells.

### 3.2 Explanatory Code Comments on Reusable Snippets
Add clear, concise comments explaining *why* and *how* for important, reusable code snippets used across ML workflows, including:
- `train_test_split` (why `random_state` and `stratify` matter, and why the test set stays untouched)
- `DummyRegressor` / `DummyClassifier` (establishing the baseline floor before fitting real models)
- `cross_val_score` (evaluating stability across folds without touching the test set)
- `Pipeline` & `StandardScaler` (keeping preprocessing inside the training fold to prevent data leakage)
- Metric calculations (e.g., MAE, RMSE, R², precision, recall, F1, ROC-AUC—what each measures and when it misleads)
- Native-Python core mechanics (e.g., forward pass, loss/gradient computation, weight update step in gradient descent)

---

## 4. Visuals, Diagrams & `assets/` Organization

### 4.1 Visual Section Structure
Separate exported and displayed visuals clearly into two distinct section types:
- `##### Diagrammatic Explanation Visuals` — conceptual diagrams, architecture/pipeline flows, and intuition schematics (e.g., gradient descent intuition, leakage vs. pipeline flow, kernel trick).
- `## Workflow-Specific Important Visuals` — data-driven plots such as data distributions, training/validation curves, residual plots, decision boundaries, diagnostics, and metric comparisons.

### 4.2 Mermaid & Matplotlib Visual Standard
- **Mermaid diagrams**: Use native ` ```mermaid ` blocks in Markdown cells for flowcharts and conceptual workflows where supported.
- **Matplotlib theme**: Configure `mpl.rcParams` in the setup cell with:
  - `figure.dpi: 140` (crisp inline notebook rendering)
  - `savefig.dpi: 300` (high-resolution PNG export)
  - White figure/axes/savefig backgrounds, clean top/right spines hidden, subtle dashed gridlines.
- **Shared `PALETTE`**: Reuse the repository's standard color palette for consistency across notebooks:
  ```python
  PALETTE = {
      "navy": "#1e3a5f",
      "blue": "#2b6cb0",
      "emerald": "#2f855a",
      "amber": "#d97706",
      "coral": "#c53030",
      "slate": "#64748b",
      "navy_light": "#eaf0f6",
      "emerald_light": "#e8f5ee",
      "amber_light": "#fef3c7",
      "coral_light": "#fde8e8",
      "slate_light": "#f1f5f9",
  }
  ```

### 4.3 Organized `assets/` Subfolders
- Organize exported 300 DPI PNGs into per-notebook subfolders under `assets/` when needed, separating conceptual diagrams from workflow plots:
  - `assets/<notebook_slug>/diagrams/` (for `##### Diagrammatic Explanation Visuals`)
  - `assets/<notebook_slug>/visuals/` (for `## Workflow-Specific Important Visuals`)
  - Example for notebook 2: `assets/02_linear_regression/diagrams/` and `assets/02_linear_regression/visuals/`.
- Note: Existing root-level exports for `01_supervised_learning_workflow.ipynb` in `assets/` remain as-is.
