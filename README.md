# Health Insurance Cost Predictor

A small Streamlit app that estimates health insurance costs from a person's demographic, financial, lifestyle, and medical-history details. The app uses pre-trained model and scaler artifacts stored in `artifacts/`.

## Features

- Collects 12 applicant inputs in a browser-based form.
- Encodes categorical values and calculates a normalized medical-history risk score.
- Scales income and age-related features using the matching saved scaler.
- Routes applicants aged 25 or younger to a dedicated model; all others use the general model.
- Displays the estimated cost as an integer.

## Project files

| Path | Purpose |
| --- | --- |
| `main.py` | Streamlit user interface and prediction form |
| `prediction_helper.py` | Input preprocessing, scaling, risk scoring, and model inference |
| `artifacts/model_young.joblib` | Saved model for applicants aged 25 or younger |
| `artifacts/model_rest.joblib` | Saved model for applicants older than 25 |
| `artifacts/scaler_young.joblib` | Saved feature scaler for the younger group |
| `artifacts/scaler_rest.joblib` | Saved feature scaler for the general group |
| `requirements.txt` | Pinned Python package dependencies |

## Requirements

- Python compatible with the packages listed in `requirements.txt`
- The repository's four `.joblib` files in the `artifacts/` directory

## Run locally

1. Clone or download this repository and open a terminal in its root directory.
2. Create and activate a virtual environment (recommended):

   ```bash
   python -m venv .venv
   ```

   On Windows PowerShell:

   ```powershell
   .\.venv\Scripts\Activate.ps1
   ```

   On macOS or Linux:

   ```bash
   source .venv/bin/activate
   ```

3. Install the dependencies:

   ```bash
   pip install -r requirements.txt
   ```

4. Start the app from the repository root:

   ```bash
   streamlit run main.py
   ```

Streamlit will print a local URL (usually `http://localhost:8501`) to open in your browser.

## Inputs

The form accepts age, number of dependants, annual income in lakhs, genetic risk, insurance plan, employment status, gender, marital status, BMI category, smoking status, region, and medical history. Numeric ranges are constrained in the app. Categorical choices are defined in `main.py`.

The medical-history score is derived from the selected condition or combination of conditions. The prediction helper then prepares the model's expected feature columns, applies the saved scaler, and selects a model according to age.

## Model artifacts

The saved model and scaler files are loaded when `prediction_helper.py` is imported. Keep the files under `artifacts/` with the names shown above, and run the app with the repository root as the working directory so those relative paths resolve. The artifacts are required; the repository does not train the models at runtime.

## Dependencies

The pinned package versions are listed in [`requirements.txt`](requirements.txt), including Streamlit, pandas, NumPy, scikit-learn, XGBoost, and joblib.

## Disclaimer

This project provides a model-based estimate for demonstration purposes. It is not an insurance quote, underwriting decision, or substitute for advice from an insurer or qualified professional.
