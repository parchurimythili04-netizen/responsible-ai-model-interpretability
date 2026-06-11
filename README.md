# ML Model API with FastAPI and Docker

## Project Overview

This project trains an Iris classification model using Scikit-learn and exposes it through a FastAPI REST API.

## Features

- Machine Learning model inference
- FastAPI endpoints
- Swagger documentation
- Docker containerization

## Run Locally

Install dependencies:

```bash
pip install -r requirements.txt
```

Start API:

```bash
uvicorn app:app --reload
```

Open:

http://127.0.0.1:8000/docs

## Docker

Build image:

```bash
docker build -t model-api .
```

Run container:

```bash
docker run -p 8000:8000 model-api
```

Open:

http://localhost:8000/docs

## Example Request

POST /predict

```json
{
  "sepal_length": 5.1,
  "sepal_width": 3.5,
  "petal_length": 1.4,
  "petal_width": 0.2
}
```

## Example Response

```json
{
  "prediction": 0
}
```