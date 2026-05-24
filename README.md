# Predict Renewable Energy Adoption System

This repository contains a Streamlit dashboard for exploring renewable energy adoption forecasts.

How to deploy on Streamlit Cloud

- Ensure the repository is pushed to GitHub.
- Confirm `requirements.txt` lists all dependencies (already included).
- Confirm `app.py` is at the repository root and data/models are committed under the repo.
- On Streamlit Cloud (https://share.streamlit.io), create a new app and point it to the GitHub repo and branch. Set the app path to `app.py`.

Notes

- `app.py` now uses repository-relative paths so models and datasets should be in the repo root (e.g., `models/`, `master_dataset_unscaled.csv`).
- The sidebar buttons run local scripts (`preprocessing.py`, `modeling.py`) using the same Python executable; on Streamlit Cloud these will run synchronously and may time out for long tasks.
- If preprocessing or model training is long-running, consider moving those steps to offline scripts and committing the outputs (models, json results) to the repo.
