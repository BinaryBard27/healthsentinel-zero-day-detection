HealthSentinel (MedGuard)

An AI-based security platform for hospitals. It watches user and network behaviour to catch insider threats and zero-day attacks against electronic health records (EHR), and it explains each alert.

Final-year B.E. project (team of four), Fr. Conceicao Rodrigues College of Engineering, 2026. The app was first called MedGuard; the college later renamed the project HealthSentinel.

Partial upload. The full project, including trained model weights and datasets, was submitted as a research project and is not all public. This repository holds the main source code.

What it does
Layer	What it does	Where in this repo
Detection	Insider-threat detection with an LSTM autoencoder plus Isolation Forest (hybrid, with confidence scores); role-based and behavioural detectors	HealthSentinel/src/
AI backend	FastAPI service exposing the models: ransomware, phishing, SQL injection and insider-threat checks, SHAP explanations, risk decisions, live attack simulation	HealthSentinel/ai_backend/ai_server.py
Data pipeline	osquery configs, log aggregation, and synthetic and realistic behaviour-data generators for training	HealthSentinel/osquery/
Prevention	Zero-trust zone controller (micro-segmentation)	HealthSentinel/zerotrust/
Privacy	PHI redaction, data masking and a secured EHR database layer	HealthSentinel/dlp/, HealthSentinel/ehr/
Deception	Honeypot services (web, SQL), with Docker setup	HealthSentinel/honeypots/
Research	Federated-learning prototype (server, client, model)	HealthSentinel/federated_learning/
Validation	Attack simulations: SQL injection, phishing, ransomware, insider threat	HealthSentinel_Attacks/attacks/
Dashboard	React + Vite web app, and a standalone HTML dashboard	web/, HealthSentinel/web-dashboard/
Run the AI backend
bash
pip install -r HealthSentinel/ai_backend/requirements.txt
cd HealthSentinel/ai_backend
python ai_server.py   # API on http://localhost:8000, docs at /docs

Some endpoints need the trained model files, which are not in this repository. Where a model is missing, the server falls back to simpler logic.

Run the web dashboard
bash
cd web
npm install
npm run dev
Stack

Python, FastAPI, PyTorch (LSTM autoencoder), scikit-learn (Isolation Forest), XGBoost, LightGBM, Transformers, SHAP, osquery, Docker, React, Vite, TypeScript.

My role

Team of four. I built about 95% of it: data collection, cleaning and visualisation; training both backend models; the FastAPI backend; and connecting the frontend to the backend.

More detail: HealthSentinel/FINAL_REPORT.md, HealthSentinel/INTEGRATION_GUIDE.md, HealthSentinel/README_LSTM_AUTOENCODER.md.
