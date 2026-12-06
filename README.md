# ML Zoomcamp 2026 – Homework 09: Serverless Deep Learning

## Project Overview

This project demonstrates how to deploy a deep learning model as a serverless application using an AWS Lambda-compatible container.

The application uses a pre-trained ONNX hair classification model to predict whether a person's hair is straight or not from an image URL.

## Problem Statement

How can we package and serve a trained deep learning model so that it can receive an image, process it, and return a prediction through a serverless function?

## Technologies Used

- Python 3.12
- ONNX Runtime
- NumPy
- Pillow (PIL)
- AWS Lambda container image
- Docker
- Jupyter Notebook
- uv for Python dependency management

## Project Workflow

1. Load the pre-trained ONNX model.
2. Download an image from a URL.
3. Resize the image to 200 × 200 pixels.
4. Normalize and preprocess the image.
5. Run inference using ONNX Runtime.
6. Return the straight-hair probability and classification.
7. Package the application into an AWS Lambda-compatible Docker container.
8. Invoke the container locally to test the prediction.

## Model Results

| Homework Question | Result |
|---|---|
| Q1 – ONNX output name | `output` |
| Q2 – Image dimensions | 200 × 200 |
| Q3 – First tensor value | -1.056 |
| Q4 – Local inference probability | 0.728 |
| Q5 – Docker base image | Python 3.13 AWS Lambda |
| Q6 – Container inference probability | 0.728 |

## Running the Project Locally

Install dependencies:

```bash
uv sync
```

Run the Lambda smoke test:

```bash
uv run python smoke_test.py
```

Build the Docker image:

```bash
docker build -t mlzoomcamp-2026-serverless .
```

Run the container:

```bash
docker run --rm -p 9000:8080 mlzoomcamp-2026-serverless
```

Invoke the Lambda endpoint:

```bash
curl -X POST http://localhost:9000/2015-03-31/functions/function/invocations \
  -H "Content-Type: application/json" \
  -d "{\"image_url\":\"https://habrastorage.org/webt/yf/_d/ok/yf_dokzqy3vcritme8ggnzqlvwa.jpeg\"}"
```

## Key Learning Outcomes

- Loading and running ONNX models with ONNX Runtime.
- Understanding image preprocessing for deep learning inference.
- Creating an AWS Lambda-compatible handler.
- Packaging machine learning applications using Docker.
- Testing serverless inference locally using the Lambda container runtime.

## Author

**George Mwaura**

[GitHub Profile](https://github.com/IamGeorge254)

## Course

[DataTalksClub – Machine Learning Zoomcamp 2026](https://github.com/DataTalksClub/machine-learning-zoomcamp)
