# Server Failure Prediction Dashboard

A Streamlit demo that predicts server health from CPU, memory, disk, network, and response time metrics. It can use simulated readings or read metrics from the computer running it. Recovery actions are simulations and do not restart services or modify system files.

## Run locally

Requires Python 3.10 or newer.

```powershell
py -3.11 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
streamlit run app.py
```

The dashboard opens in your browser. To train the model and view its metrics before starting the app, run `python train_model.py`. The app also trains the model automatically if no model file is present.

## Deploy on Streamlit Community Cloud

1. Push this repository to GitHub.
2. In Streamlit Community Cloud, create an app from the repository's `main` branch and set the app file to `app.py`.
3. Deploy. Dependencies are installed from `requirements.txt`; the model is trained automatically on first startup because generated model binaries are not committed.

The bundled dataset is synthetic demo data. Predictions are for demonstration and are not an operational server reliability service.
