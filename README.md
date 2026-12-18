<div align="center">

# Telco Customer Churn Prediction

An end-to-end machine learning application that predicts telecom customer churn with **XGBoost**, covering data processing, feature engineering, experiment tracking, API development, containerization and cloud deployment.

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white)
![XGBoost](https://img.shields.io/badge/XGBoost-model-EB4D2E)
![FastAPI](https://img.shields.io/badge/FastAPI-API-009688?logo=fastapi&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-container-2496ED?logo=docker&logoColor=white)
![Azure](https://img.shields.io/badge/Azure-Container%20Apps-0078D4?logo=microsoftazure&logoColor=white)
![CI](https://img.shields.io/badge/CI-GitHub%20Actions-2088FF?logo=githubactions&logoColor=white)

**[Live Demo](https://telecom-churn-predictor.orangefield-4ebca544.eastasia.azurecontainerapps.io/ui)** · **[API Docs](https://telecom-churn-predictor.orangefield-4ebca544.eastasia.azurecontainerapps.io/docs)** · **[Repository](https://github.com/shauryaaamulik/ML-Churn-model-TelecomBasedData)**

</div>

---

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Architecture](#architecture)
- [Tech Stack](#tech-stack)
- [API Endpoints](#api-endpoints)
- [Project Structure](#project-structure)
- [Running Locally](#running-locally)
- [Docker](#docker)
- [CI/CD](#cicd)
- [Cloud Deployment](#cloud-deployment)
- [Results](#results)
- [Future Improvements](#future-improvements)
- [Author](#author)

---

## Overview

Customer churn is a major challenge for telecom companies. Identifying customers who are likely to leave lets businesses act before they lose them.

This project trains an XGBoost classifier on historical telecom customer data and serves predictions through a **REST API** and an **interactive web interface**.

---

## Features

| | Feature | Description |
|:-:|---|---|
| 🤖 | **Churn Model** | XGBoost classification for customer churn |
| 🧪 | **Experiment Tracking** | MLflow tracks experiments, metrics and artifacts |
| ⚙️ | **Feature Engineering** | Preprocessing and transformation pipeline |
| 🔌 | **REST API** | FastAPI endpoints for health checks and predictions |
| 🖥️ | **Web Interface** | Gradio app for entering customer details |
| 🐳 | **Containerization** | Docker image for consistent deployment |
| 🔁 | **CI/CD** | GitHub Actions builds and pushes images to Docker Hub |
| ☁️ | **Cloud Hosting** | Running on Azure Container Apps |

---

## Architecture

<details>
<summary><b>Show pipeline diagram</b></summary>

```text
Customer Data
      │
      ▼
Data Preprocessing
      │
      ▼
Feature Engineering
      │
      ▼
XGBoost Model ──► MLflow Tracking
      │
      ▼
Model Serialization
      │
      ▼
FastAPI Application
   ├── REST API   (/predict)
   └── Gradio UI  (/ui)
      │
      ▼
Docker Image ──► Docker Hub ──► Azure Container Apps
```

</details>

---

## Tech Stack

| Category | Tools |
|---|---|
| Language | Python |
| Machine Learning | XGBoost, Scikit-learn |
| Data Processing | Pandas, NumPy |
| Experiment Tracking | MLflow |
| API | FastAPI, Pydantic, Uvicorn |
| Web Interface | Gradio |
| Containerization | Docker |
| CI/CD | GitHub Actions |
| Registry | Docker Hub |
| Cloud | Microsoft Azure |

---

## API Endpoints

| Endpoint | Method | Description |
|---|:-:|---|
| `/` | `GET` | Health check |
| `/predict` | `POST` | Churn prediction |
| `/ui` | `GET` | Interactive Gradio interface |
| `/docs` | `GET` | Swagger API documentation |

### Prediction Request

<details>
<summary><b>Show example request</b></summary>

```json
{
  "gender": "Female",
  "Partner": "No",
  "Dependents": "No",
  "PhoneService": "Yes",
  "MultipleLines": "No",
  "InternetService": "Fiber optic",
  "OnlineSecurity": "No",
  "OnlineBackup": "No",
  "DeviceProtection": "No",
  "TechSupport": "No",
  "StreamingTV": "Yes",
  "StreamingMovies": "Yes",
  "Contract": "Month-to-month",
  "PaperlessBilling": "Yes",
  "PaymentMethod": "Electronic check",
  "tenure": 1,
  "MonthlyCharges": 85.0,
  "TotalCharges": 85.0
}
```

</details>

**Example response:**

```json
{
  "prediction": "Likely to churn"
}
```

> The actual prediction depends on the trained model.

---

## Project Structure

<details>
<summary><b>Show folder tree</b></summary>

```text
ML-Churn-model-TelecomBasedData/
├── .github/workflows/
│   └── ci.yml
├── notebooks/
├── scripts/
│   ├── prepare_processed_data.py
│   ├── run_pipeline.py
│   └── test_fastapi.py
├── src/
│   ├── app/
│   │   ├── main.py
│   │   └── app.py
│   ├── data/
│   ├── features/
│   ├── models/
│   ├── serving/
│   │   ├── inference.py
│   │   └── model/
│   └── utils/
├── requirements.txt
├── dockerfile
└── README.md
```

</details>

---

## Running Locally

**1. Clone the repository**

```bash
git clone https://github.com/shauryaaamulik/ML-Churn-model-TelecomBasedData.git
cd ML-Churn-model-TelecomBasedData
```

**2. Create and activate a virtual environment**

```bash
python -m venv venv
source venv/bin/activate
```

**3. Install dependencies**

```bash
pip install -r requirements.txt
```

**4. Start the server**

```bash
uvicorn src.app.main:app --host 0.0.0.0 --port 8000
```

**5. Open the app**

| Service | URL |
|---|---|
| Web Interface | http://localhost:8000/ui |
| API Docs | http://localhost:8000/docs |
| Health Check | http://localhost:8000/ |

---

## Docker

```bash
# Build
docker build -f dockerfile -t telco-fastapi .

# Run
docker run -p 8000:8000 telco-fastapi
```

Then visit `http://localhost:8000`.

> The Azure deployment uses a Linux AMD64-compatible image.

---

## CI/CD

GitHub Actions handles image building and publishing. On every push to `main`, the workflow:

1. Checks out the repository
2. Configures Docker Buildx
3. Logs in to Docker Hub using GitHub Secrets
4. Builds and pushes the image

**Image:** `shauryaaamulik/telco-fastapi:latest`

> Azure Container Apps deployment is currently managed separately from this workflow.

---

## Cloud Deployment

Deployed on **Microsoft Azure Container Apps**.

| Setting | Value |
|---|---|
| Platform | Microsoft Azure |
| Service | Azure Container Apps |
| Resource Group | `rg-telecom-churn` |
| Region | East Asia |
| Image | `shauryaaamulik/telco-fastapi:azure-amd64` |
| CPU / Memory | 0.5 vCPU / 1 GiB |
| Ingress | External, port `8000` |
| Replicas | Min `0`, Max `1` |

---

## Results

<!-- Replace with your actual metrics -->

| Model | Accuracy | Precision | Recall | F1 | ROC-AUC |
|---|:-:|:-:|:-:|:-:|:-:|
| XGBoost | — | — | — | — | — |

---

## Future Improvements

- [ ] Automated Azure deployment through GitHub Actions
- [ ] Prediction probability and confidence visualization
- [ ] Model performance monitoring
- [ ] Data drift detection
- [ ] Improved API validation and error handling
- [ ] Automated model retraining
- [ ] Unit and integration test coverage

---

## Author

**Shaurya Mulik**
[![GitHub](https://img.shields.io/badge/GitHub-@shauryaaamulik-181717?logo=github)](https://github.com/shauryaaamulik)

---

<div align="center">
<i>An end-to-end machine learning project demonstrating the full workflow from model development to cloud deployment.</i>
</div>
