# Telco Customer Churn Prediction

An end-to-end Machine Learning application that predicts customer churn using XGBoost. The project covers data processing, feature engineering, model training, experiment tracking, API development, containerization and cloud deployment.

**Live Application:** [Azure Container Apps](https://telecom-churn-predictor.orangefield-4ebca544.eastasia.azurecontainerapps.io/ui)

**Repository:** [ML-Churn-model-TelecomBasedData](https://github.com/shauryaaamulik/ML-Churn-model-TelecomBasedData)

---

## Overview

Customer churn is a major challenge for telecommunications companies. Identifying customers who are likely to discontinue their subscriptions helps businesses take proactive retention measures.

This project uses historical telecom customer data to train an XGBoost classification model and exposes predictions through a REST API and an interactive web interface.

### Key Features

- **Machine Learning:** XGBoost-based customer churn classification.
- **Experiment Tracking:** MLflow for tracking experiments, metrics and model artifacts.
- **Feature Engineering:** Data preprocessing and transformation pipeline.
- **REST API:** FastAPI endpoints for health checks and predictions.
- **Interactive Interface:** Gradio web application for submitting customer information.
- **Containerization:** Docker-based application packaging.
- **CI/CD:** GitHub Actions builds and pushes Docker images to Docker Hub.
- **Cloud Deployment:** Application deployed using Azure Container Apps.

---

## Architecture

```text
             Customer Data
                   |
                   v
          Data Preprocessing
                   |
                   v
           Feature Engineering
                   |
                   v
             XGBoost Model
                   |
                   v
            MLflow Tracking
                   |
                   v
          Model Serialization
                   |
                   v
          FastAPI Application
              /       \
             /         \
            v           v
       REST API      Gradio UI
       /predict        /ui
            \           /
             \         /
              v       v
             Docker Image
                   |
                   v
               Docker Hub
                   |
                   v
          Azure Container Apps
```

---

## Technology Stack

| Category | Technologies |
|---|---|
| Language | Python |
| Machine Learning | XGBoost, Scikit-learn |
| Data Processing | Pandas, NumPy |
| Experiment Tracking | MLflow |
| API | FastAPI, Pydantic |
| Web Interface | Gradio |
| Model Serving | Uvicorn |
| Containerization | Docker |
| CI/CD | GitHub Actions |
| Container Registry | Docker Hub |
| Cloud Platform | Microsoft Azure |

---

## Application Endpoints

The deployed application exposes the following endpoints:

| Endpoint | Method | Description |
|---|---|---|
| `/` | GET | Application health check |
| `/predict` | POST | Customer churn prediction |
| `/ui` | GET | Interactive Gradio interface |
| `/docs` | GET | Interactive Swagger API documentation |

### Live URLs

- **Web Interface:** https://telecom-churn-predictor.orangefield-4ebca544.eastasia.azurecontainerapps.io/ui
- **Health Check:** https://telecom-churn-predictor.orangefield-4ebca544.eastasia.azurecontainerapps.io/
- **API Documentation:** https://telecom-churn-predictor.orangefield-4ebca544.eastasia.azurecontainerapps.io/docs

### Prediction API

The `/predict` endpoint accepts customer information through a JSON POST request.

Example request:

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

Example response:

```json
{
  "prediction": "Likely to churn"
}
```

The actual prediction depends on the trained model.

---

## Project Structure

```text
ML-Churn-model-TelecomBasedData/
│
├── .github/
│   └── workflows/
│       └── ci.yml
│
├── notebooks/
│
├── scripts/
│   ├── prepare_processed_data.py
│   ├── run_pipeline.py
│   └── test_fastapi.py
│
├── src/
│   ├── app/
│   │   ├── main.py
│   │   └── app.py
│   │
│   ├── data/
│   ├── features/
│   ├── models/
│   ├── serving/
│   │   ├── inference.py
│   │   └── model/
│   └── utils/
│
├── requirements.txt
├── dockerfile
└── README.md
```

---

## Running Locally

### 1. Clone the repository

```bash
git clone https://github.com/shauryaaamulik/ML-Churn-model-TelecomBasedData.git

cd ML-Churn-model-TelecomBasedData
```

### 2. Create a virtual environment

```bash
python -m venv venv
source venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Start the application

```bash
uvicorn src.app.main:app --host 0.0.0.0 --port 8000
```

### 5. Open the application

- Web Interface: http://localhost:8000/ui
- API Documentation: http://localhost:8000/docs
- Health Check: http://localhost:8000/

---

## Docker Deployment

Build the Docker image:

```bash
docker build -f dockerfile -t telco-fastapi .
```

Run the container:

```bash
docker run -p 8000:8000 telco-fastapi
```

The application will be available at:

```text
http://localhost:8000
```

The Azure deployment uses a Linux AMD64-compatible image.

---

## CI/CD Pipeline

GitHub Actions automates Docker image creation and publishing.

The current workflow:

1. Triggers when code is pushed to the `main` branch.
2. Checks out the repository.
3. Configures Docker Buildx.
4. Authenticates with Docker Hub using GitHub Secrets.
5. Builds and pushes the Docker image.

**Docker Hub Image:** `shauryaaamulik/telco-fastapi:latest`

Azure Container Apps deployment is currently managed separately from this image-build workflow.

---

## Cloud Deployment

The application is deployed using **Microsoft Azure Container Apps**.

Deployment configuration:

| Setting | Value |
|---|---|
| Cloud Platform | Microsoft Azure |
| Service | Azure Container Apps |
| Resource Group | `rg-telecom-churn` |
| Region | East Asia |
| Container Registry | Docker Hub |
| Container Image | `shauryaaamulik/telco-fastapi:azure-amd64` |
| CPU | 0.5 vCPU |
| Memory | 1 GiB |
| Ingress | External |
| Target Port | 8000 |
| Minimum Replicas | 0 |
| Maximum Replicas | 1 |

The application runs inside a Docker container and exposes the FastAPI and Gradio interfaces through Azure Container Apps ingress.

---

## Future Improvements

- Automated Azure deployment through GitHub Actions.
- Prediction probability and confidence visualization.
- Model performance monitoring.
- Data drift detection.
- Improved API validation and error handling.
- Automated model retraining.
- Unit and integration test coverage.

---

## Author

**Shaurya Mulik**

GitHub: [@shauryaaamulik](https://github.com/shauryaaamulik)

---

*An end-to-end machine learning project demonstrating the complete workflow from model development to cloud-based deployment.*
