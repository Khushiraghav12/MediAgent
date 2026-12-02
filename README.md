# MediAgent AI – Agentic AI for Multimodal Medical Diagnosis

MediAgent AI is a healthcare AI research project that combines chest X-ray analysis, diabetes risk estimation, multi-agent orchestration, explainability, and triage-oriented reporting in one Streamlit application.

## Project Links

- **GitHub Repository:** https://github.com/Khushiraghav12/MediAgent-AI
- **Live App:** To be updated after deployment.
- **Website Source:** `docs/index.html`

## What This Project Does

- Analyzes chest X-ray images for pneumonia-oriented screening.
- Estimates diabetes risk using structured clinical measurements.
- Coordinates specialized agents for intake, diagnosis, localization, severity, fusion, uncertainty, doctor guidance, and reporting.
- Generates structured multimodal results with triage-oriented guidance and explainability context.

## Core Architecture

- `app.py` – Streamlit application entry point and user interface.
- `agents/case_orchestrator.py` – Coordinates the complete workflow.
- `agents/diagnosis_agent.py` – Image-based diagnosis logic.
- `agents/localization_agent.py` – Suspicious-region localization.
- `agents/severity_agent.py` – Severity estimation.
- `agents/risk_agent.py` – Diabetes risk estimation.
- `agents/fusion_agent.py` – Multimodal evidence fusion.
- `agents/uncertainty_agent.py` – Uncertainty assessment.
- `agents/doctor_agent.py` – Triage guidance generation.
- `agents/report_agent.py` – Structured report generation.
- `utils/explainability.py` – Heatmap and explanation support.
- `models/xray_model.pkl` – X-ray model artifact.
- `models/diabetes_model.pkl` – Diabetes risk model artifact.

## Local Installation and Setup

```bash
python -m venv venv
```

Activate the environment:

Windows:
```bash
venv\Scripts\activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Run the application:

```bash
streamlit run app.py
```

Open:

```text
http://localhost:8501
```

## Streamlit Cloud Deployment

The application can be deployed using Streamlit Community Cloud.

Deployment settings:

- Repository: `Khushiraghav12/MediAgent-AI`
- Branch: `main`
- Main file path: `app.py`
- Python version: Follow the version specified in `runtime.txt`.

## GitHub Pages Landing Page

The repository contains a static landing page in the `docs/` directory.

To publish it using GitHub Pages:

1. Open the repository on GitHub.
2. Navigate to Settings → Pages.
3. Select Deploy from a branch.
4. Choose `main` as the branch.
5. Choose `/docs` as the folder.
6. Save the settings.

The expected URL is:

```text
https://khushiraghav12.github.io/MediAgent-AI/
```

## Disclaimer

MediAgent AI is an academic research prototype developed for educational and demonstration purposes only. It is not a clinically validated medical device and must not be used as a substitute for professional medical advice, diagnosis, or treatment.
