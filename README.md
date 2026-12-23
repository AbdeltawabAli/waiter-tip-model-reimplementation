# Restaurant Tip Prediction

Estimates tip amounts from generated restaurant checks and compares against a simple fixed-rate estimate.

## How it works

1. Generate a check total, party size, service period, and tip for each fictional check.
2. Fit ridge regression on the training split and clip negative predictions to zero.
3. Compare holdout mean absolute error with a tip calculated at the training checks' aggregate tip rate.

## Run locally

**Stack:** Python, Jupyter Notebook, NumPy, pandas, scikit-learn.

1. Download or clone this repository and open its folder in a terminal.
2. Install dependencies, then open the notebook:

   ```bash
   python -m pip install notebook numpy pandas scikit-learn
   jupyter notebook waiter-tip-model-reimplementation.ipynb
   ```

3. Run the cells from top to bottom. No separate dataset is required.

## Repository layout

- [`waiter-tip-model-reimplementation.ipynb`](waiter-tip-model-reimplementation.ipynb): Project notebook.

## Scope

No customer, employee, or restaurant records are included. This is a modeling demo, not compensation or tipping guidance.

This notebook is a fresh educational reimplementation of the project idea. It does not include copied tutorial code, credentials, or saved results.
