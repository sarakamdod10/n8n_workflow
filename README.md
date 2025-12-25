# Fraud Detection System

## Training via API

You can trigger training via the `/train/` endpoint with different modes:

### 1. Local CPU Training (Default)

Trains a Random Forest model on your local CPU.

```bash
curl -X POST "http://localhost:8000/train/"
```

### 2. Local GPU Training

Trains an XGBoost model on your local GPU (if available).

```bash
curl -X POST "http://localhost:8000/train/?use_gpu=true"
```

### 3. Google Colab Preparation

Exports the latest data from the database and zips the code for manual upload to Colab.

```bash
curl -X POST "http://localhost:8000/train/?use_colab=true"
```

After running this, check the status at `/train/status/{task_id}`. It will confirm when `src.zip` and `full_data.csv` are ready.

## Training on Google Colab (GPU)

If you don't have a local GPU, we recommend using Google Colab.

### Steps:

1. **Prepare your code and data**:
   You can either run `python prepare_colab.py` manually or use the API:

   ```bash
   curl -X POST "http://localhost:8000/train/?use_colab=true"
   ```

2. **Open Colab**:
   Upload the `colab_train.ipynb` file to [Google Colab](https://colab.research.google.com/).

3. **Upload Files**:
   Upload the generated `src.zip` and `data/processed/full_data.csv` to the Colab environment.

4. **Run Training**:
   Run all cells in the notebook. It will train an XGBoost model using GPU and download the resulting artifacts back to your local machine.

## Local MLflow Server

To track experiments locally, run:

```bash
mlflow server \
 --backend-store-uri sqlite:///mlflow.db \
 --default-artifact-root file:///Users/sara/Downloads/fraud_detection/artifacts \
 --host 127.0.0.1 \
 --port 5001
```
