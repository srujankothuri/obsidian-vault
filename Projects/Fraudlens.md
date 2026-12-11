---
title: FraudLens
aliases:
  - Explainable Fraud Detection
  - FraudLens ML System
type: project
domain:
  - Machine Learning
  - Financial Technology
  - Explainable AI
  - Backend Engineering
status: Deployed Demo
language: Python
repository: https://github.com/srujankothuri/FraudLens
demo: https://fraudlens-srujankothuri.streamlit.app/
tags:
  - project
  - machine-learning
  - fraud-detection
  - xgboost
  - explainable-ai
  - shap
  - fastapi
  - streamlit
  - docker
  - interview-preparation
---

# FraudLens — Explainable Fraud Detection System

> [!abstract] Project Summary
> FraudLens is an end-to-end machine learning application that identifies potentially fraudulent financial transactions and explains individual predictions using SHAP.
>
> The system includes data preprocessing, domain-driven feature engineering, class imbalance handling using SMOTE, XGBoost classification, model evaluation, REST API serving, an interactive Streamlit dashboard, automated testing and containerization.
>
> Its central objective is not merely to identify suspicious transactions, but also to explain which transaction characteristics influenced the model's decision.

---

# 1. Project Overview

| Property | Details |
|---|---|
| Project Name | FraudLens |
| Application Type | End-to-end ML application |
| Domain | Financial Fraud Detection |
| ML Problem | Supervised Binary Classification |
| Dataset | PaySim |
| Dataset Type | Synthetic Mobile Money Transactions |
| Programming Language | Python |
| Classification Model | XGBoost |
| Imbalance Handling | SMOTE |
| Explainability | SHAP TreeExplainer |
| Backend | FastAPI |
| Input Validation | Pydantic |
| Frontend | Streamlit |
| Visualization | Plotly, Matplotlib |
| Model Serialization | Joblib |
| Testing | pytest |
| Linting | Ruff |
| CI | GitHub Actions |
| Containerization | Docker and Docker Compose |
| Public Demo | Streamlit Cloud |
| License | MIT |

## 1.1 Primary Objective

Build a complete fraud detection system capable of:

- Accepting financial transaction information.
- Transforming raw information into meaningful model features.
- Predicting whether a transaction resembles fraudulent activity.
- Producing a fraud probability score.
- Assigning a risk level.
- Explaining individual predictions.
- Scoring transactions in batches.
- Providing programmatic access through a REST API.
- Presenting results through an interactive dashboard.

## 1.2 What Makes FraudLens Different?

Many academic machine learning projects stop after training a model and displaying evaluation metrics inside a Jupyter notebook.

FraudLens extends the machine learning lifecycle into application development.

```mermaid
flowchart LR
    A[Dataset] --> B[Preprocessing]
    B --> C[Feature Engineering]
    C --> D[Model Training]
    D --> E[Evaluation]
    E --> F[Model Serialization]
    F --> G[Inference]
    G --> H[Explainability]
    H --> I[REST API]
    H --> J[Dashboard]
```

The project demonstrates the process of converting a trained model into a reusable software component.

## 1.3 Dataset Terminology

The project README describes FraudLens as a credit card fraud detection system.

However, PaySim is a synthetic dataset designed to simulate mobile money transactions.

> [!important]
> The model was evaluated on synthetic mobile money transaction data, not independently collected real-world credit card transaction data.
>
> The reported performance must be interpreted within that dataset and experimental setup.

---

# 2. Problem Statement

## 2.1 Financial Fraud Detection

Financial institutions process large numbers of transactions.

Among legitimate transactions, some may represent unauthorized transfers, account abuse or other fraudulent activities.

Manually inspecting every transaction is impractical.

Machine learning can help prioritize suspicious transactions for further investigation.

## 2.2 Why Fraud Detection Is Difficult

### Fraud Is Rare

The number of fraudulent transactions is typically much smaller than the number of legitimate transactions.

This creates a class imbalance problem.

### Fraud Patterns Are Complex

A large transaction is not necessarily fraudulent.

An account being emptied is not necessarily fraudulent.

A transaction at midnight is not necessarily fraudulent.

A useful model must examine combinations of these signals.

### Fraud Patterns Change

Fraudulent behavior can evolve over time.

A model trained on historical patterns may perform poorly when new behavior emerges.

### Incorrect Predictions Have Consequences

A false positive may:

- Flag a legitimate transaction.
- Increase investigation costs.
- Inconvenience customers.

A false negative may:

- Miss fraudulent activity.
- Result in financial losses.
- Reduce trust in the detection system.

## 2.3 Explainability Problem

A conventional ML model might return:

```json
{
  "prediction": 1,
  "fraud_probability": 0.98
}
```

This identifies a suspicious transaction but does not explain why.

An analyst may want to know:

- Was the account emptied?
- Was the amount unusually large relative to the available balance?
- Were the recorded balances inconsistent?
- Did transaction timing influence the decision?

FraudLens uses SHAP to expose feature-level contributions.

## 2.4 Business Objective

FraudLens is designed as a decision-support system.

A potential enterprise workflow would be:

```mermaid
flowchart LR
    A[Financial Transactions] --> B[FraudLens Scoring]
    B --> C[Risk-Based Prioritization]
    C --> D[Analyst Review]
    D --> E[Investigation Outcome]
```

The model helps prioritize investigations rather than independently establishing that fraud has occurred.

The enterprise analyst workflow above is a potential use case, not an implemented case-management system.

---

# 3. Functional and Non-Functional Requirements

These requirements are reconstructed from the implemented project.

## 3.1 Functional Requirements

| ID | Requirement |
|---|---|
| FR01 | Load transaction data from CSV |
| FR02 | Clean and validate training data |
| FR03 | Remove unwanted dataset columns |
| FR04 | Remove duplicate records |
| FR05 | Handle missing values |
| FR06 | Split data into training and test sets |
| FR07 | Generate engineered transaction features |
| FR08 | Address class imbalance |
| FR09 | Train a binary classification model |
| FR10 | Evaluate model performance |
| FR11 | Save trained model artifacts |
| FR12 | Load an existing trained model |
| FR13 | Score individual transactions |
| FR14 | Return fraud probability |
| FR15 | Assign risk levels |
| FR16 | Generate SHAP feature explanations |
| FR17 | Expose prediction through a REST API |
| FR18 | Validate API requests |
| FR19 | Provide interactive transaction analysis |
| FR20 | Upload and score CSV transaction batches |
| FR21 | Visualize risk distribution |
| FR22 | Display top flagged transactions |
| FR23 | Export scored transactions |

## 3.2 Non-Functional Requirements

| Requirement | Objective |
|---|---|
| Accuracy | Detect fraudulent patterns effectively |
| Explainability | Provide understandable feature contributions |
| Performance | Avoid unnecessary model loading |
| Maintainability | Separate training, prediction and serving |
| Reproducibility | Use controlled random seeds and saved artifacts |
| Portability | Provide a containerized environment |
| Reliability | Handle invalid inputs and missing artifacts |
| Testability | Keep feature and preprocessing functions independently testable |
| Usability | Allow nontechnical users to interact with predictions |
| Extensibility | Permit future models and detection features |

These are design objectives rather than verified enterprise service-level guarantees.

---

# 4. Technology Stack

## 4.1 Python

Python provides the foundation for the entire application.

It is particularly suitable for this project because of its machine learning, numerical computing, data processing and web application ecosystem.

## 4.2 Pandas

[[Pandas]] is used for manipulating tabular data.

FraudLens uses Pandas for:

- Loading CSV files.
- Removing duplicate records.
- Handling missing values.
- Filtering transactions.
- Adding engineered features.
- One-hot encoding.
- Constructing inference inputs.
- Processing uploaded transaction batches.
- Exporting scored results.

## 4.3 NumPy

[[NumPy]] provides numerical computing operations.

FraudLens uses it for:

- Logarithmic transformations.
- Absolute SHAP contribution calculations.
- Identifying the most influential feature.

## 4.4 Scikit-learn

[[Scikit-learn]] provides utilities for machine learning workflows.

FraudLens uses it for:

- Stratified train-test splitting.
- Classification reports.
- Confusion matrices.
- Precision-recall curves.
- ROC-AUC.
- Area-under-curve calculations.

## 4.5 Imbalanced-learn

[[Imbalanced-learn]] provides algorithms designed for imbalanced machine learning datasets.

The project uses:

- SMOTE.
- Imbalanced-learn Pipeline.

The pipeline integrates resampling with model training.

## 4.6 XGBoost

[[XGBoost]] is a gradient-boosted decision tree library.

It is used as the primary binary classification model.

It can learn:

- Nonlinear feature relationships.
- Threshold-based rules.
- Interactions between multiple transaction characteristics.

## 4.7 SHAP

[[SHAP]] stands for SHapley Additive exPlanations.

It is used to explain how individual features influence a model prediction.

FraudLens uses SHAP TreeExplainer, which is designed for tree-based models.

## 4.8 FastAPI

[[FastAPI]] is a Python framework for creating HTTP APIs.

FraudLens exposes transaction scoring through a REST endpoint.

FastAPI provides:

- HTTP routing.
- Pydantic integration.
- Automatic API documentation.
- Application lifecycle management.

## 4.9 Pydantic

[[Pydantic]] is used to define and validate request and response schemas.

It verifies that API inputs meet expected data types and constraints.

## 4.10 Uvicorn

Uvicorn is an ASGI server.

It runs the FastAPI application and handles incoming HTTP connections.

## 4.11 Streamlit

[[Streamlit]] provides a Python-based framework for building interactive data applications.

It allows the project to present machine learning predictions and visualizations without implementing a separate JavaScript frontend.

## 4.12 Plotly and Matplotlib

Plotly is used for interactive charts.

Matplotlib is used to render SHAP waterfall plots.

## 4.13 Joblib

Joblib serializes and deserializes the trained machine learning pipeline.

It allows the trained model to be saved and reused without retraining.

## 4.14 pytest

[[pytest]] is a Python testing framework.

The project reports 34 automated tests across preprocessing, features and API behavior.

## 4.15 Ruff

Ruff is used for code linting.

Linting helps identify code-quality problems and some programming errors.

## 4.16 Docker

[[Docker]] packages the application and its dependencies into reproducible container environments.

## 4.17 GitHub Actions

[[GitHub Actions]] automates linting and selected tests when code changes are pushed or submitted through pull requests.

---

# 5. System Architecture

## 5.1 High-Level Architecture

```mermaid
flowchart TB
    subgraph Training["Offline Training Pipeline"]
        DATA[(PaySim CSV)]
        CLEAN[Preprocessing]
        SPLIT[Stratified Train-Test Split]
        FEATURES[Feature Engineering]
        SMOTE[SMOTE on Training Data]
        XGB[XGBoost Classifier]
        EVAL[Model Evaluation]
        ARTIFACT[(Saved Joblib Pipeline)]
        METRICS[(Metrics JSON)]

        DATA --> CLEAN
        CLEAN --> SPLIT
        SPLIT --> FEATURES
        FEATURES --> SMOTE
        SMOTE --> XGB
        XGB --> EVAL
        XGB --> ARTIFACT
        EVAL --> METRICS
    end

    subgraph Serving["Inference Layer"]
        PREDICT[Shared Prediction Module]
        EXPLAIN[SHAP TreeExplainer]
        API[FastAPI]
        UI[Streamlit Dashboard]
        BATCH[Vectorized Batch Scoring]

        PREDICT --> EXPLAIN
        API --> PREDICT
        UI --> PREDICT
        UI --> BATCH
        BATCH --> EXPLAIN
    end

    ARTIFACT --> PREDICT
    ARTIFACT --> BATCH

    CLIENT[External API Client] --> API
    USER[Dashboard User] --> UI
```

## 5.2 Important Architectural Distinction

The Streamlit dashboard does not send its prediction requests to FastAPI.

The current Streamlit implementation imports and calls the Python prediction functions directly.

Both FastAPI and Streamlit independently load the saved model.

```mermaid
flowchart TD
    A[(Saved Model Artifact)]

    A --> B[FastAPI Process]
    A --> C[Streamlit Process]

    B --> D[Shared Prediction Functions]
    C --> D

    E[API Client] --> B
    F[Dashboard User] --> C
```

The prediction code is shared, but each process has its own model instance in memory.

This distinction is important when explaining the architecture in an interview.

## 5.3 Alternative Architecture

A future service-oriented architecture could make Streamlit communicate exclusively through FastAPI.

```mermaid
flowchart LR
    U[User] --> UI[Streamlit]
    UI --> API[FastAPI Model Service]
    CLIENT[Other Applications] --> API
    API --> MODEL[XGBoost and SHAP]
```

Advantages:

- Centralized prediction logic.
- Centralized authentication.
- Centralized model versioning.
- Independent frontend and model-service scaling.
- Reduced duplicate model loading across applications.

Disadvantages:

- Additional network latency.
- API availability becomes a frontend dependency.
- More distributed-system complexity.
- Additional serialization overhead.

The existing project uses direct Python imports for simplicity.

## 5.4 Training vs Inference

| Training | Inference |
|---|---|
| Learns model parameters | Uses existing model parameters |
| Requires labeled data | Requires transaction inputs |
| Computationally expensive | Relatively inexpensive per prediction |
| Applies SMOTE | Does not apply SMOTE |
| Produces model artifacts | Produces predictions and explanations |
| Runs when training or retraining | Runs when a transaction is submitted |

---

# 6. Repository Structure

The core repository organization is:

```text
FraudLens/
│
├── src/
│   ├── data/
│   │   └── preprocess.py
│   │
│   ├── features/
│   │   └── engineering.py
│   │
│   ├── models/
│   │   ├── train.py
│   │   └── predict.py
│   │
│   └── api/
│       └── app.py
│
├── streamlit_app/
│   └── app.py
│
├── models/
│   ├── xgb_fraud_model.joblib
│   └── metrics.json
│
├── data/
│   ├── raw/
│   └── processed/
│
├── notebooks/
│
├── tests/
│
├── assets/
│
├── .github/
│   └── workflows/
│       └── ci.yml
│
├── Dockerfile
├── docker-compose.yml
├── requirements.txt
└── README.md
```

The data directories represent expected runtime paths. Their complete tracked contents were not independently enumerated.

## 6.1 Module Responsibilities

| File | Responsibility |
|---|---|
| preprocess.py | Load, clean and split data |
| engineering.py | Generate and encode features |
| train.py | Build, train, evaluate and serialize model |
| predict.py | Prepare inference data, score and explain transactions |
| src/api/app.py | REST API implementation |
| streamlit_app/app.py | Interactive user interface |
| metrics.json | Stored evaluation results |
| xgb_fraud_model.joblib | Serialized training pipeline |
| requirements.txt | Python dependencies |
| Dockerfile | Container image definition |
| docker-compose.yml | Local multi-service execution |
| ci.yml | Automated linting and selected tests |

## 6.2 Dependency Relationships

```mermaid
flowchart TD
    TRAIN[train.py] --> PRE[preprocess.py]
    TRAIN --> FE[engineering.py]

    PRED[predict.py] --> TRAIN
    PRED --> FE

    API[src/api/app.py] --> PRED
    API --> TRAIN

    UI[streamlit_app/app.py] --> PRED
    UI --> TRAIN
```

Both training and inference reuse the feature engineering module.

This reduces the risk of training-serving skew.

---

# 7. Dataset — PaySim

## 7.1 What Is PaySim?

PaySim is a synthetic financial transaction dataset that simulates mobile money activity.

Synthetic data is artificially generated data intended to represent patterns found in a particular domain.

Using synthetic data provides a way to experiment with fraud detection without directly exposing real customers' sensitive transaction histories.

Dataset:

https://www.kaggle.com/datasets/ealaxi/paysim1

## 7.2 Original Dataset Schema

| Column | Description |
|---|---|
| step | Simulation time in hourly units |
| type | Transaction type |
| amount | Transaction amount |
| nameOrig | Origin account identifier |
| oldbalanceOrg | Origin account balance before transaction |
| newbalanceOrig | Origin account balance after transaction |
| nameDest | Destination account identifier |
| oldbalanceDest | Destination account balance before transaction |
| newbalanceDest | Destination account balance after transaction |
| isFraud | Ground-truth fraud label |
| isFlaggedFraud | Existing rule-based fraud flag |

PaySim represents time using a numerical simulation step instead of a normal timestamp.

## 7.3 Transaction Types

| Type | Meaning |
|---|---|
| CASH_IN | Adding money to an account |
| CASH_OUT | Withdrawing money from an account |
| DEBIT | Debit transaction |
| PAYMENT | Payment transaction |
| TRANSFER | Moving money between accounts |

The current FraudLens model focuses on TRANSFER and CASH_OUT because those are the transaction types containing fraud in the dataset.

This is a dataset-specific assumption, not a universal rule for financial transactions.

## 7.4 Example Transaction

```csv
step,type,amount,oldbalanceOrg,newbalanceOrig,oldbalanceDest,newbalanceDest,isFraud
1,TRANSFER,200000,200000,0,0,200000,1
```

Interpretation:

- Simulation step: 1.
- Transaction type: TRANSFER.
- Amount: 200,000.
- Origin balance before: 200,000.
- Origin balance after: 0.
- Destination balance before: 0.
- Destination balance after: 200,000.
- Fraud label: 1.

This is an illustrative labeled record.

## 7.5 Target Variable

The target column is `isFraud`.

$$
y \in \{0,1\}
$$

Where:

- 0 represents a legitimate transaction.
- 1 represents a fraudulent transaction.

This makes the problem supervised binary classification.

## 7.6 Features vs Target

Features are the information supplied to the model.

The target is the outcome that the model is trained to predict.

```mermaid
flowchart LR
    A[Transaction Features] --> B[Classification Model]
    B --> C[Predicted Fraud Label]

    D[Actual Fraud Label] --> E[Evaluation]
    C --> E
```

The target variable must not accidentally become part of the input features.

---

# 8. Data Preprocessing

Implementation file:

`src/data/preprocess.py`

## 8.1 Overall Preprocessing Pipeline

```mermaid
flowchart TD
    A[Raw CSV] --> B[Load into Pandas]
    B --> C[Drop Unwanted Columns]
    C --> D[Remove Duplicates]
    D --> E[Handle Missing Values]
    E --> F[Select Fraud-Prone Types]
    F --> G[Separate X and y]
    G --> H[Stratified Train-Test Split]
    H --> I[Training Data]
    H --> J[Test Data]
```

## 8.2 Loading Data

Default dataset path:

```text
data/raw/transactions.csv
```

The `load_data()` function:

1. Converts the file path to a Path object.
2. Checks whether the dataset exists.
3. Raises FileNotFoundError if it does not exist.
4. Loads the CSV using Pandas.
5. Prints the total number of records and fraud prevalence.
6. Returns a DataFrame.

Conceptual representation:

```python
df = pd.read_csv(filepath)
```

## 8.3 Dropping Columns

The implementation removes:

```python
drop_cols = [
    "nameOrig",
    "nameDest",
    "isFlaggedFraud"
]
```

### nameOrig and nameDest

These columns represent account identifiers.

Using them directly may encourage the model to memorize individual account identities.

They are also high-cardinality categorical variables.

Removing them simplifies the model and focuses it on transaction behavior.

Account identifiers are not inherently target leakage, but inappropriate use can produce memorization or split contamination.

### isFlaggedFraud

This column represents an existing rule-based fraud indicator.

Using it could allow the model to exploit a pre-existing detection rule rather than learning independently from transaction characteristics.

Whether it constitutes leakage in a real system depends on when and how the flag is generated.

The project removes it as a potentially misleading or leakage-prone feature.

## 8.4 Removing Duplicate Records

The implementation applies:

```python
df = df.drop_duplicates()
```

Duplicate rows can distort the training distribution.

If duplicate observations appear in both training and test datasets, the evaluation may become overly optimistic.

However, the implementation removes account identifiers before removing duplicates.

This creates a limitation: distinct transactions with identical remaining attributes could be treated as duplicates.

A production dataset should preferably have stable transaction identifiers and explicit deduplication rules.

## 8.5 Missing Values

The implementation checks:

```python
null_counts = df.isnull().sum()
```

If missing values exist, it reports them and drops affected rows:

```python
df = df.dropna()
```

Advantages:

- Simple.
- Prevents malformed records from entering training.

Limitations:

- Removes potentially useful data.
- May disproportionately remove certain transaction types.
- Missing values themselves may contain useful information.

Alternative strategies include:

- Median imputation.
- Domain-specific default values.
- Missing-value indicators.
- Models with native missing-value support.

## 8.6 Filtering Transaction Types

The implementation determines which transaction types contain positive fraud labels:

```python
fraud_types = df[df["isFraud"] == 1]["type"].unique()
```

It then retains only these transaction types.

For PaySim, the resulting types are TRANSFER and CASH_OUT.

> [!warning] Evaluation Scope
> This filtering means that reported model metrics apply to a restricted subset of transaction types, not the entire original transaction dataset.
>
> The filter is derived using labels from the full dataset before splitting. A stricter evaluation would define supported transaction types in advance or derive selection rules from training data alone.

## 8.7 Separating Features and Labels

```python
X = df.drop(columns=["isFraud"])
y = df["isFraud"]
```

- X contains model inputs.
- y contains the ground-truth labels.

## 8.8 Train-Test Split

Actual implementation configuration:

| Parameter | Value |
|---|---|
| Test Size | 0.2 |
| Training Size | 0.8 |
| Random State | 42 |
| Stratification | Enabled using y |

```python
train_test_split(
    X,
    y,
    test_size=0.2,
    random_state=42,
    stratify=y
)
```

## 8.9 Stratification

[[Stratified Sampling]] helps preserve the class distribution across the training and test datasets.

Without stratification, rare positive examples could become unevenly distributed.

```mermaid
flowchart TD
    A[Cleaned Dataset] --> B[Stratified Split]
    B --> C[80 Percent Training]
    B --> D[20 Percent Testing]

    C --> E[Similar Fraud Proportion]
    D --> F[Similar Fraud Proportion]
```

## 8.10 Random State

A fixed random seed helps reproduce the same train-test split and stochastic model operations.

It does not guarantee exact reproducibility across:

- Different library versions.
- Different hardware.
- Different input datasets.
- Different numerical execution environments.

## 8.11 No Separate Validation Dataset

The current training implementation uses an 80/20 train-test split.

A separate validation split or cross-validation procedure is not implemented in the inspected training pipeline.

A stronger evaluation approach could use:

```mermaid
flowchart TD
    A[Dataset] --> B[Training Set]
    A --> C[Validation Set]
    A --> D[Final Test Set]

    B --> E[Learn Model Parameters]
    C --> F[Select Hyperparameters and Thresholds]
    D --> G[Final Unbiased Evaluation]
```

This avoids using the test set repeatedly to make model-selection decisions.

## 8.12 Saving Processed Data

The preprocessing module also supports writing:

```text
data/processed/train.csv
data/processed/test.csv
```

The standalone preprocessing pipeline calls this saving function.

The main model-training function performs preprocessing directly and does not call `save_processed()`.

---

# 9. Class Imbalance

## 9.1 Definition

[[Class Imbalance]] occurs when one class appears substantially more frequently than another.

Fraud detection commonly has:

- A majority legitimate class.
- A minority fraudulent class.

## 9.2 Why Accuracy Is Misleading

Consider an illustrative population of 100,000 transactions.

Suppose:

- 99,870 are legitimate.
- 130 are fraudulent.

A model that predicts every transaction as legitimate achieves:

$$
Accuracy=\frac{99870}{100000}=99.87\%
$$

However, it detects zero fraudulent transactions.

$$
Recall=0
$$

Therefore, accuracy alone cannot establish that a fraud detection model is useful.

## 9.3 Important Dataset Discrepancy

The README reports approximately 0.13% fraud prevalence.

The saved evaluation artifact contains:

- 554,079 test samples.
- 1,639 actual fraud samples.

The evaluated fraud prevalence is:

$$
\frac{1639}{554079}\times100
\approx0.2958\%
$$

The difference is consistent with the possibility that the README describes the original dataset while the model evaluates a filtered subset.

However, the exact dataset used to generate the saved artifact must be verified before making a definitive reconciliation.

---

# 10. Feature Engineering

Implementation file:

`src/features/engineering.py`

## 10.1 What Is Feature Engineering?

[[Feature Engineering]] is the process of transforming raw data into representations that make useful patterns easier for a model to learn.

FraudLens generates eight engineered features from transaction attributes.

## 10.2 Feature Engineering Overview

```mermaid
flowchart TD
    RAW[Raw Transaction Data]

    RAW --> BAL[Balance-Based Features]
    RAW --> AMT[Amount-Based Features]
    RAW --> TIME[Time-Based Features]
    RAW --> CAT[Categorical Encoding]

    BAL --> B1[Origin Balance Error]
    BAL --> B2[Destination Balance Error]
    BAL --> B3[Origin Zeroed]
    BAL --> B4[Amount to Balance Ratio]

    AMT --> A1[Log Amount]

    TIME --> T1[Hour of Day]
    TIME --> T2[Simulation Day]
    TIME --> T3[Off-Hours Indicator]

    CAT --> C1[Type CASH_OUT]
    CAT --> C2[Type TRANSFER]
```

## 10.3 Origin Balance Error

Actual formula:

$$
OriginError =
NewOriginBalance -
(OldOriginBalance - Amount)
$$

Implementation:

```python
df["orig_balance_error"] = (
    df["newbalanceOrig"]
    - (df["oldbalanceOrg"] - df["amount"])
)
```

### Example

Suppose:

- Original balance = 1,000.
- Transaction amount = 300.
- Recorded remaining balance = 200.

Expected remaining balance:

$$
1000-300=700
$$

Actual balance error:

$$
200-700=-500
$$

The feature value is negative 500.

A negative value indicates that the recorded balance is lower than expected under this simple transfer assumption.

A positive value indicates that it is higher than expected.

A zero value indicates consistency with the expected arithmetic.

This feature uses a signed difference, not an absolute difference.

## 10.4 Destination Balance Error

Actual formula:

$$
DestinationError =
NewDestinationBalance -
(OldDestinationBalance + Amount)
$$

Implementation:

```python
df["dest_balance_error"] = (
    df["newbalanceDest"]
    - (df["oldbalanceDest"] + df["amount"])
)
```

Example:

- Destination balance before = 1,000.
- Incoming amount = 300.
- Destination balance after = 1,100.

Expected balance:

$$
1000+300=1300
$$

Error:

$$
1100-1300=-200
$$

The balance-error features capture deviations from expected arithmetic.

They do not independently prove fraud, and their interpretation depends on the transaction system's accounting semantics.

## 10.5 Origin Zeroed

Implementation:

```python
df["orig_zeroed"] = (
    df["newbalanceOrig"] == 0
).astype(int)
```

This produces a binary feature.

| Remaining Balance | Feature |
|---|---:|
| 0 | 1 |
| Greater than 0 | 0 |

A fraudulent transaction may empty an account.

However, the implementation checks only whether the resulting balance is zero.

It does not independently establish that the account previously contained a positive balance or was drained by the transaction.

## 10.6 Amount-to-Balance Ratio

Actual formula:

$$
Ratio=\frac{Amount}{OldOriginBalance+1}
$$

Implementation:

```python
df["amount_to_balance_ratio"] = (
    df["amount"] / (df["oldbalanceOrg"] + 1)
)
```

The denominator includes 1 to prevent division by zero.

### Example

Amount = 10,000.

Original balance = 10,000.

$$
Ratio=\frac{10000}{10001}
$$

$$
Ratio\approx0.9999
$$

This indicates that the transaction amount is approximately equal to the previous account balance.

### Zero Balance Example

Amount = 500.

Original balance = 0.

$$
Ratio=\frac{500}{1}=500
$$

The feature is not bounded between zero and one.

This is important when interpreting unusually large ratios.

## 10.7 Log Amount

Transaction amounts can have highly skewed distributions.

The implementation applies:

```python
df["log_amount"] = np.log1p(df["amount"])
```

Mathematically:

$$
LogAmount=\ln(1+Amount)
$$

Examples:

| Amount | log1p(amount) |
|---:|---:|
| 10 | 2.398 |
| 100 | 4.615 |
| 1,000 | 6.909 |
| 10,000 | 9.210 |
| 100,000 | 11.513 |

The transformation compresses large numerical ranges while preserving ordering.

Tree-based models generally do not require feature scaling.

The project does not establish that including log amount independently improved performance. An ablation study would be needed.

## 10.8 Hour of Day

PaySim's step column represents hourly simulation intervals.

The implementation calculates:

```python
df["hour_of_day"] = df["step"] % 24
```

Examples:

| Step | Hour |
|---:|---:|
| 1 | 1 |
| 23 | 23 |
| 24 | 0 |
| 25 | 1 |
| 50 | 2 |

Modulo arithmetic extracts the position within a 24-hour cycle.

## 10.9 Simulation Day

Implementation:

```python
df["day"] = df["step"] // 24
```

Examples:

| Step | Simulation Day Index |
|---:|---:|
| 1 | 0 |
| 23 | 0 |
| 24 | 1 |
| 50 | 2 |

This is a simulation day index, not necessarily a real calendar day of the month.

## 10.10 Off-Hours Indicator

Implementation:

```python
df["is_off_hours"] = (
    (df["hour_of_day"] >= 0)
    & (df["hour_of_day"] < 6)
).astype(int)
```

It marks transactions occurring from hour 0 through hour 5.

| Hour | is_off_hours |
|---:|---:|
| 0 | 1 |
| 2 | 1 |
| 5 | 1 |
| 6 | 0 |
| 12 | 0 |
| 23 | 0 |

This is a domain-inspired heuristic.

A transaction occurring during these hours is not inherently fraudulent.

## 10.11 Complete Engineered Feature List

| Feature | Type | Purpose |
|---|---|---|
| orig_balance_error | Continuous | Origin balance inconsistency |
| dest_balance_error | Continuous | Destination balance inconsistency |
| orig_zeroed | Binary | Zero resulting origin balance |
| amount_to_balance_ratio | Continuous | Amount relative to available funds |
| log_amount | Continuous | Transformed transaction magnitude |
| hour_of_day | Discrete | Hourly simulation pattern |
| day | Discrete | Simulation day index |
| is_off_hours | Binary | Early-hour transaction indicator |

---

# 11. Categorical Encoding

## 11.1 Why Encoding Is Required

Transaction type is represented as text:

```text
TRANSFER
CASH_OUT
```

The model expects numerical input features.

One-hot encoding transforms categories into numerical indicator columns.

## 11.2 One-Hot Encoding

[[One-Hot Encoding]] creates a separate binary column for each category.

| Transaction Type | type_CASH_OUT | type_TRANSFER |
|---|---:|---:|
| CASH_OUT | 1 | 0 |
| TRANSFER | 0 | 1 |

The implementation uses:

```python
dummies = pd.get_dummies(
    df["type"],
    prefix="type",
    drop_first=False
)
```

It then removes the original text column and appends the dummy columns.

The dummy values are converted to integers.

## 11.3 Why Not Label Encoding?

Label encoding could represent:

```text
CASH_OUT = 0
TRANSFER = 1
```

For more than two categories, such encoding can introduce artificial numerical relationships.

One-hot encoding provides independent indicators without imposing category ordering.

For the current two-category problem, either representation could be feasible for tree models.

## 11.4 Training and Test Alignment

The implementation separately creates dummy columns for training and test data.

It then calculates their common columns:

```python
common_cols = sorted(
    set(X_train.columns)
    & set(X_test.columns)
)
```

Both datasets are restricted to the shared column set.

## 11.5 Limitations

A feature appearing in training but not testing could be silently removed.

A more robust implementation would:

- Fit a fixed encoder on training data.
- Save the fitted encoder.
- Transform test and inference data using the same encoder.
- Define explicit handling for unknown categories.

The function `encode_categorical()` also has an inaccurate return annotation referring to LabelEncoder even though it returns only a DataFrame.

The implementation uses one-hot encoding, not LabelEncoder.

---

# 12. Final Model Input Schema

The model expects 16 features.

These consist of:

- Six original numerical features.
- Eight engineered features.
- Two one-hot encoded transaction type indicators.

Exact order defined in `src/models/predict.py`:

```python
TRAINING_FEATURES = [
    "amount",
    "amount_to_balance_ratio",
    "day",
    "dest_balance_error",
    "hour_of_day",
    "is_off_hours",
    "log_amount",
    "newbalanceDest",
    "newbalanceOrig",
    "oldbalanceDest",
    "oldbalanceOrg",
    "orig_balance_error",
    "orig_zeroed",
    "step",
    "type_CASH_OUT",
    "type_TRANSFER",
]
```

## 12.1 Why Feature Order Matters

The model must receive the same features used during training.

If the feature order changes, a model could:

- Reject the input.
- Associate values with incorrect features.
- Produce invalid predictions.

The prediction module explicitly restores the expected feature order.

## 12.2 Missing Dummy Columns

Suppose a single transaction has type TRANSFER.

One-hot encoding may produce only:

```text
type_TRANSFER
```

The prediction module inserts the missing column:

```text
type_CASH_OUT = 0
```

It then selects the exact training schema.

## 12.3 Training-Serving Skew

[[Training-Serving Skew]] occurs when model inputs are transformed differently during training and inference.

FraudLens reduces this risk by reusing:

- `create_transaction_features()`
- `encode_categorical()`

However, its feature order is manually maintained.

A stronger implementation could serialize the complete preprocessing and feature transformation pipeline alongside the model.

---

# 13. Complete Feature Engineering Example

Consider:

```json
{
  "step": 1,
  "type": "TRANSFER",
  "amount": 200000,
  "oldbalanceOrg": 200000,
  "newbalanceOrig": 0,
  "oldbalanceDest": 0,
  "newbalanceDest": 200000
}
```

## 13.1 Transaction Movement

```mermaid
flowchart LR
    A["Origin Before: 200000"]
    B["Destination Before: 0"]
    C["Origin After: 0"]
    D["Destination After: 200000"]

    A -->|Transfer 200000| B
    A --> C
    B --> D
```

## 13.2 Feature Calculations

Origin balance error:

$$
0-(200000-200000)=0
$$

Destination balance error:

$$
200000-(0+200000)=0
$$

Origin zeroed:

$$
1
$$

Amount-to-balance ratio:

$$
\frac{200000}{200001}\approx0.999995
$$

Log amount:

$$
\ln(200001)\approx12.2061
$$

Hour:

$$
1 \bmod 24=1
$$

Day:

$$
1 // 24=0
$$

Off-hours:

$$
1
$$

## 13.3 Final Feature Values

| Feature | Value |
|---|---:|
| amount | 200000 |
| amount_to_balance_ratio | 0.999995 |
| day | 0 |
| dest_balance_error | 0 |
| hour_of_day | 1 |
| is_off_hours | 1 |
| log_amount | 12.2061 |
| newbalanceDest | 200000 |
| newbalanceOrig | 0 |
| oldbalanceDest | 0 |
| oldbalanceOrg | 200000 |
| orig_balance_error | 0 |
| orig_zeroed | 1 |
| step | 1 |
| type_CASH_OUT | 0 |
| type_TRANSFER | 1 |

The model receives these numerical features and calculates a prediction.

The resulting fraud probability cannot be determined exactly without executing the saved model.

---

# 14. SMOTE — Handling Class Imbalance

## 14.1 Definition

[[SMOTE]] stands for Synthetic Minority Oversampling Technique.

It generates synthetic examples of the minority class rather than merely duplicating existing examples.

## 14.2 Why Oversampling?

A highly imbalanced dataset may cause a model to favor the majority class.

Oversampling increases the representation of the minority class during training.

## 14.3 Random Oversampling vs SMOTE

| Random Oversampling | SMOTE |
|---|---|
| Duplicates existing observations | Generates interpolated observations |
| Easy to implement | Uses nearest neighbors |
| Adds repeated examples | Adds new numerical combinations |
| Can overfit repeated samples | Can produce unrealistic combinations |

## 14.4 SMOTE Algorithm

1. Select an existing minority-class observation.
2. Identify neighboring minority-class observations.
3. Select one neighbor.
4. Generate a point between the two observations.
5. Repeat until the requested sampling ratio is reached.

Mathematical formula:

$$
x_{new}=x_i+\lambda(x_j-x_i)
$$

Where:

- x_i is an existing minority-class observation.
- x_j is a selected minority-class neighbor.
- λ is a value between 0 and 1.

## 14.5 Example

Suppose two minority samples have two numerical features:

```text
A = [100, 0.6]
B = [200, 0.9]
```

Let:

$$
\lambda=0.4
$$

Then:

$$
x_{new}=[100,0.6]+0.4([200,0.9]-[100,0.6])
$$

$$
x_{new}=[140,0.72]
$$

The new observation is assigned the minority-class label.

## 14.6 Actual FraudLens Configuration

```python
SMOTE(
    random_state=42,
    sampling_strategy=0.5
)
```

The sampling strategy is 0.5.

For binary classification, this means the desired minority-class sample count after resampling is half the majority-class sample count.

It does not mean that 50% of the final training data is fraudulent.

## 14.7 Sampling Ratio Example

Suppose training contains:

- 100,000 legitimate transactions.
- 1,000 fraudulent transactions.

Desired minority count:

$$
100000\times0.5=50000
$$

SMOTE generates:

$$
50000-1000=49000
$$

synthetic minority examples.

Final distribution:

| Class | Count |
|---|---:|
| Legitimate | 100000 |
| Fraud | 50000 |

The minority class represents:

$$
\frac{50000}{150000}\times100=33.33\%
$$

of the resampled dataset.

## 14.8 Why SMOTE Must Only Be Applied to Training Data

```mermaid
flowchart TD
    A[Cleaned Dataset] --> B[Train-Test Split]
    B --> C[Training Set]
    B --> D[Test Set]

    C --> E[Feature Engineering]
    E --> F[SMOTE]
    F --> G[Train XGBoost]

    D --> H[Feature Engineering]
    H --> I[Evaluate Without Resampling]
    G --> I
```

If SMOTE is applied before splitting, synthetic observations derived from related examples may appear in both training and test sets.

This can contaminate the evaluation.

FraudLens correctly applies SMOTE during fitting of the training pipeline.

## 14.9 Imbalanced-learn Pipeline

The project uses:

```python
from imblearn.pipeline import Pipeline
```

This differs from a standard preprocessing-only pipeline because it supports resampling operations during training.

During `fit()`:

```mermaid
flowchart LR
    A[Training Features] --> B[SMOTE]
    B --> C[Resampled Training Data]
    C --> D[XGBoost fit]
```

During `predict()`:

```mermaid
flowchart LR
    A[Original Inference Features] --> B[Trained XGBoost]
    B --> C[Prediction]
```

SMOTE is not performed on inference transactions.

## 14.10 Limitations of SMOTE in FraudLens

The input contains:

- Continuous monetary values.
- Binary indicators.
- One-hot encoded transaction types.
- Discrete time values.
- Derived balance features.

Standard SMOTE interpolates numerical feature values.

Consequently, it may create combinations such as:

```text
type_TRANSFER = 0.4
type_CASH_OUT = 0.6
orig_zeroed = 0.3
hour_of_day = 2.7
```

Such combinations do not represent actual transactions.

It may also generate feature combinations that violate accounting relationships.

Another issue is that SMOTE uses distances to select neighbors.

Large monetary features may dominate distance calculations because the implementation does not scale features before SMOTE.

> [!important]
> XGBoost generally does not require feature scaling, but SMOTE's nearest-neighbor calculations can be sensitive to feature scales.

## 14.11 Alternatives

| Technique | Description |
|---|---|
| Random Oversampling | Duplicate minority examples |
| Random Undersampling | Remove majority examples |
| Class Weighting | Penalize minority errors more heavily |
| SMOTENC | Handle mixed categorical and continuous data |
| Cost-Sensitive Learning | Optimize business-weighted errors |
| Threshold Tuning | Change prediction decision threshold |

For XGBoost, `scale_pos_weight` provides an alternative approach to handling imbalance.

An experiment comparing class weighting against SMOTE would be valuable.

---

# 15. Decision Trees

## 15.1 What Is a Decision Tree?

[[Decision Trees]] are supervised learning models that make predictions through a sequence of feature-based decisions.

Example:

```mermaid
flowchart TD
    A{Amount to Balance Ratio High?}
    A -->|Yes| B{Origin Balance Zero?}
    A -->|No| C[Lower Risk]

    B -->|Yes| D{Balance Error Large?}
    B -->|No| E[Moderate Risk]

    D -->|Yes| F[Higher Risk]
    D -->|No| G[Consider Other Features]
```

This is an illustrative tree, not an extracted tree from the trained FraudLens model.

## 15.2 Tree Components

| Component | Meaning |
|---|---|
| Root Node | Initial decision |
| Internal Node | Feature-based split |
| Branch | Outcome of a decision |
| Leaf Node | Final output |

## 15.3 Advantages

- Capture nonlinear relationships.
- Support feature interactions.
- Usually do not require standard feature scaling.
- Relatively intuitive decision structure.

## 15.4 Disadvantages

- Individual trees can overfit.
- Small dataset changes may produce different trees.
- Deep trees may become difficult to interpret.

Ensemble methods combine multiple trees to improve predictive performance.

---

# 16. Ensemble Learning

## 16.1 Definition

[[Ensemble Learning]] combines multiple models to create a stronger predictive system.

Two common approaches are:

- Bagging.
- Boosting.

## 16.2 Random Forest — Bagging

Random Forest trains multiple trees using different sampled data and feature subsets.

```mermaid
flowchart TD
    A[Training Data] --> B[Tree 1]
    A --> C[Tree 2]
    A --> D[Tree 3]

    B --> E[Combine Predictions]
    C --> E
    D --> E
```

The trees are trained largely independently.

Combining their predictions helps reduce variance.

## 16.3 Boosting

Boosting builds an ensemble sequentially.

Each new model improves the existing ensemble by addressing errors represented through the loss function.

```mermaid
flowchart LR
    A[Initial Prediction] --> B[Tree 1]
    B --> C[Tree 2]
    C --> D[Tree 3]
    D --> E[Final Ensemble]
```

## 16.4 Bagging vs Boosting

| Property | Bagging | Boosting |
|---|---|---|
| Training style | Mostly independent | Sequential |
| Main objective | Reduce variance | Improve ensemble fit |
| Example | Random Forest | XGBoost |
| Parallelization | Easier across trees | Sequential dependency between rounds |
| Overfitting | Can reduce variance | Requires controlled complexity |

---

# 17. XGBoost

## 17.1 What Is XGBoost?

[[XGBoost]] stands for Extreme Gradient Boosting.

It implements gradient boosting with decision trees and includes regularization and computational optimizations.

## 17.2 Why XGBoost for FraudLens?

The dataset is structured and tabular.

Relevant fraud patterns may depend on interactions between:

- Transaction amount.
- Account balances.
- Transaction type.
- Balance inconsistencies.
- Time-related features.

XGBoost is capable of learning such nonlinear interactions.

## 17.3 Gradient Boosting Intuition

Suppose the initial model makes imperfect predictions.

A new tree learns an adjustment that reduces the loss.

The updated model combines the existing output with the new tree's contribution.

Conceptually:

$$
F_t(x)=F_{t-1}(x)+\eta f_t(x)
$$

Where:

- F_t is the ensemble after iteration t.
- f_t is the new tree.
- η is the learning rate.

## 17.4 Binary Classification

For binary classification, the ensemble produces a raw margin.

The logistic sigmoid transforms it into a score between zero and one:

$$
p=\frac{1}{1+e^{-z}}
$$

Where z is the raw model output.

## 17.5 Binary Log Loss

A common objective for binary classification is:

$$
L=-[y\ln(p)+(1-y)\ln(1-p)]
$$

For multiple observations, the model minimizes the aggregate loss together with regularization terms.

## 17.6 XGBoost Objective

Conceptually:

$$
Objective=
\sum_i L(y_i,\hat y_i)
+
\sum_k\Omega(f_k)
$$

Where:

- L represents prediction loss.
- Ω penalizes model complexity.
- f_k represents a tree.

Regularization helps control overfitting.

## 17.7 Gradients and Hessians

XGBoost uses first-order and second-order derivatives of the loss function.

The first derivative indicates how the loss changes with the model output.

The second derivative describes the curvature of the loss.

Using both helps XGBoost evaluate potential tree splits and determine useful leaf weights.

## 17.8 Actual Hyperparameters

Verified from `src/models/train.py`:

```python
XGBClassifier(
    n_estimators=200,
    max_depth=6,
    learning_rate=0.1,
    scale_pos_weight=1,
    eval_metric="aucpr",
    random_state=42,
    n_jobs=-1,
)
```

## 17.9 Hyperparameter Explanation

| Parameter | Value | Purpose |
|---|---:|---|
| n_estimators | 200 | Number of boosting rounds |
| max_depth | 6 | Maximum tree depth |
| learning_rate | 0.1 | Contribution of each boosting update |
| scale_pos_weight | 1 | No additional positive-class weighting |
| eval_metric | aucpr | Precision-recall evaluation metric |
| random_state | 42 | Reproducibility |
| n_jobs | -1 | Use available CPU threads |

## 17.10 Number of Estimators

More trees can improve model fit but increase:

- Training time.
- Inference cost.
- Model size.
- Potential overfitting.

The project uses 200 boosting rounds.

## 17.11 Maximum Depth

Tree depth controls the complexity of individual trees.

A maximum depth of six permits nonlinear interactions while limiting unrestricted growth.

## 17.12 Learning Rate

A learning rate of 0.1 means each new boosting contribution is scaled down.

Smaller learning rates generally require more boosting rounds.

## 17.13 Scale Positive Weight

The project sets:

```python
scale_pos_weight = 1
```

Because SMOTE is already used to address class imbalance.

A future experiment could remove SMOTE and tune class weights directly.

## 17.14 Evaluation Metric

```python
eval_metric = "aucpr"
```

This configures XGBoost's evaluation metric.

It does not directly replace the binary classification training objective with PR-AUC.

The project also does not supply an evaluation set or configure early stopping in the inspected training function.

## 17.15 Hyperparameter Tuning

The inspected training pipeline contains fixed hyperparameters.

There is no implemented GridSearchCV, RandomizedSearchCV or Optuna tuning procedure in that pipeline.

Do not describe these values as experimentally optimal without additional evidence.

## 17.16 Why Not a Neural Network?

Neural networks can model complex relationships but may introduce additional:

- Architecture design.
- Hyperparameter tuning.
- Training complexity.
- Explainability challenges.

For this tabular classification problem, XGBoost provides a reasonable balance between model complexity and practical implementation.

---

# 18. Model Training Pipeline

Implementation file:

`src/models/train.py`

## 18.1 Actual Pipeline Construction

```python
model = ImbPipeline([
    (
        "smote",
        SMOTE(
            random_state=42,
            sampling_strategy=0.5
        )
    ),
    (
        "classifier",
        XGBClassifier(
            n_estimators=200,
            max_depth=6,
            learning_rate=0.1,
            scale_pos_weight=1,
            eval_metric="aucpr",
            random_state=42,
            n_jobs=-1
        )
    )
])
```

## 18.2 Training Steps

1. Load the dataset.
2. Clean unwanted columns and invalid records.
3. Split data into training and test sets.
4. Generate engineered features.
5. One-hot encode transaction types.
6. Align training and test columns.
7. Build the SMOTE-XGBoost pipeline.
8. Fit the pipeline on training data.
9. Evaluate on the untouched test distribution.
10. Save the trained pipeline and metrics.

## 18.3 Training Sequence Diagram

```mermaid
sequenceDiagram
    participant T as Training Module
    participant P as Preprocessing
    participant F as Feature Engineering
    participant S as SMOTE
    participant X as XGBoost
    participant D as Artifact Storage

    T->>P: Load and clean data
    P-->>T: Cleaned dataset
    T->>P: Stratified train-test split
    P-->>T: Training and test data
    T->>F: Transform both datasets
    F-->>T: Numerical features
    T->>S: Resample training data
    S-->>X: Resampled training features
    X-->>T: Trained classifier
    T->>X: Evaluate test data
    X-->>T: Predictions and scores
    T->>D: Save model and metrics
```

## 18.4 Running Training

The implementation can be executed through:

```bash
python -m src.models.train
```

The raw CSV must be available at the configured path unless an alternative path is supplied programmatically.

---

# 19. Data Leakage

## 19.1 Definition

[[Data Leakage]] occurs when a model receives information that should not legitimately be available during prediction or evaluation.

This can result in misleadingly high performance.

## 19.2 Target Leakage

A feature directly or indirectly reveals the ground-truth label.

Example:

Using `isFraud` as an input to predict `isFraud`.

## 19.3 Train-Test Leakage

Information from test observations influences training.

Examples:

- Applying SMOTE before splitting.
- Fitting preprocessing statistics on the full dataset.
- Having overlapping duplicate observations.
- Selecting model configurations repeatedly using the test set.

## 19.4 Measures Implemented by FraudLens

- Removes account identifiers.
- Removes the existing rule-based fraud flag.
- Removes exact duplicates from the reduced dataset.
- Separates the target from input features.
- Performs SMOTE only on training data.

## 19.5 Post-Transaction Information

FraudLens uses:

- newbalanceOrig.
- newbalanceDest.
- Origin balance error.
- Destination balance error.
- Origin zeroed.

These depend on balances after a transaction.

```mermaid
flowchart LR
    A[Transaction Requested] --> B[Transaction Executed]
    B --> C[Updated Balances Available]
    C --> D[FraudLens Analysis]
```

For post-transaction detection, updated balances may be legitimate inputs.

For pre-authorization fraud prevention, those actual post-transaction values may not yet be available.

> [!warning]
> The current model must not be described as a verified pre-transaction fraud prevention model.
>
> Using future balance information for a decision that must occur before execution would create temporal leakage.

## 19.6 Dataset Filtering Concern

The implementation identifies supported transaction types using fraud labels from the full dataset before splitting.

This is another evaluation-design weakness.

## 19.7 Random vs Temporal Splitting

The current implementation uses a random stratified split.

In financial systems, training on historical data and testing on later transactions can better represent real deployment.

Potential future evaluation:

```mermaid
flowchart LR
    A[Earlier Transactions] --> B[Training]
    C[Later Transactions] --> D[Validation]
    E[Most Recent Transactions] --> F[Final Testing]
```

This helps evaluate temporal generalization and evolving fraud patterns.

---

# 20. Model Evaluation

Implementation:

- `src/models/train.py`
- `models/metrics.json`

## 20.1 Confusion Matrix

[[Confusion Matrix]] summarizes binary classification outcomes.

| | Predicted Legitimate | Predicted Fraud |
|---|---:|---:|
| Actual Legitimate | True Negative | False Positive |
| Actual Fraud | False Negative | True Positive |

Definitions:

- True Positive: Fraud correctly identified.
- True Negative: Legitimate transaction correctly cleared.
- False Positive: Legitimate transaction incorrectly flagged.
- False Negative: Fraud incorrectly cleared.

## 20.2 Saved Confusion Matrix

The actual stored artifact contains:

```json
[
  [552429, 11],
  [5, 1634]
]
```

Therefore:

| | Predicted Legitimate | Predicted Fraud |
|---|---:|---:|
| Actual Legitimate | 552429 | 11 |
| Actual Fraud | 5 | 1634 |

```mermaid
flowchart TD
    A["554079 Test Transactions"]

    A --> B["552440 Actual Legitimate"]
    A --> C["1639 Actual Fraud"]

    B --> D["552429 True Negatives"]
    B --> E["11 False Positives"]

    C --> F["1634 True Positives"]
    C --> G["5 False Negatives"]
```

## 20.3 Accuracy

$$
Accuracy=\frac{TP+TN}{TP+TN+FP+FN}
$$

Using the stored confusion matrix:

$$
Accuracy=\frac{1634+552429}{554079}
$$

Approximately:

$$
99.9971\%
$$

This is derived from the saved confusion matrix.

Accuracy is not the primary metric because the dataset is imbalanced.

## 20.4 Precision

[[Precision]] measures the proportion of flagged transactions that are actually fraudulent.

$$
Precision=\frac{TP}{TP+FP}
$$

Using saved values:

$$
Precision=\frac{1634}{1634+11}
$$

$$
Precision\approx99.33\%
$$

Interpretation:

Approximately 99.33% of predicted fraud transactions in the saved evaluation were actually labeled fraudulent.

## 20.5 Recall

[[Recall]] measures the proportion of actual fraud transactions detected.

$$
Recall=\frac{TP}{TP+FN}
$$

Using saved values:

$$
Recall=\frac{1634}{1634+5}
$$

$$
Recall\approx99.69\%
$$

Interpretation:

Approximately 99.69% of labeled fraud transactions were detected.

## 20.6 F1 Score

[[F1 Score]] is the harmonic mean of precision and recall.

$$
F1=\frac{2PR}{P+R}
$$

Alternatively:

$$
F1=\frac{2TP}{2TP+FP+FN}
$$

Using saved values:

$$
F1=\frac{3268}{3284}\approx99.51\%
$$

## 20.7 False Positive Rate

$$
FPR=\frac{FP}{FP+TN}
$$

Using saved values:

$$
FPR=\frac{11}{552440}
$$

Approximately:

$$
0.00199\%
$$

## 20.8 False Negative Rate

$$
FNR=\frac{FN}{FN+TP}
$$

Using saved values:

$$
FNR=\frac{5}{1639}
$$

Approximately:

$$
0.305\%
$$

## 20.9 Specificity

$$
Specificity=\frac{TN}{TN+FP}
$$

Specificity represents the proportion of legitimate transactions correctly identified.

---

# 21. ROC-AUC and PR-AUC

## 21.1 Classification Threshold

A binary classifier produces a score.

A threshold converts the score into a class.

For example:

```text
Score >= 0.5 → Fraud
Score < 0.5 → Legitimate
```

Lowering the threshold generally:

- Increases sensitivity.
- Increases the number of flagged transactions.
- May increase false positives.

Increasing the threshold generally:

- Reduces flagged transactions.
- May improve precision.
- May reduce recall.

## 21.2 ROC Curve

[[ROC Curve]] stands for Receiver Operating Characteristic curve.

It plots:

- True Positive Rate on the vertical axis.
- False Positive Rate on the horizontal axis.

$$
TPR=\frac{TP}{TP+FN}
$$

$$
FPR=\frac{FP}{FP+TN}
$$

ROC-AUC measures the area under this curve.

A higher ROC-AUC generally indicates stronger ranking performance.

## 21.3 Precision-Recall Curve

[[Precision Recall Curve]] examines:

- Precision.
- Recall.

across classification thresholds.

This is particularly useful for rare positive classes such as fraud.

## 21.4 Why PR-AUC Is Important

When the negative class is extremely large, a small false positive rate can still produce many false alarms.

PR-AUC focuses more directly on the relationship between detecting positives and maintaining the correctness of positive predictions.

## 21.5 Actual Implementation

```python
precision_vals, recall_vals, _ = (
    precision_recall_curve(y_test, y_prob)
)

pr_auc = auc(recall_vals, precision_vals)

roc = roc_auc_score(y_test, y_prob)
```

The project computes trapezoidal area under the precision-recall curve.

This is not necessarily identical to the Average Precision metric computed by `average_precision_score()`.

## 21.6 Saved Evaluation Results

| Metric | Result |
|---|---:|
| PR-AUC | 0.9981 |
| ROC-AUC | 0.9992 |
| Fraud Precision | 0.9933 |
| Fraud Recall | 0.9969 |
| Fraud F1 | 0.9951 |
| Test Samples | 554079 |
| Actual Fraud Samples | 1639 |
| True Positives | 1634 |
| False Positives | 11 |
| True Negatives | 552429 |
| False Negatives | 5 |

## 21.7 Dataset Size Discrepancy

The README and resume describe approximately 2.2 million transactions.

The saved test artifact contains 554,079 observations.

If this artifact was produced using the inspected 20% split, the pre-split dataset would contain approximately 2.77 million observations, with roughly 2.22 million used for training.

The README's 2.2 million figure may therefore refer to the training partition.

This is an inference from the saved artifact and current code, not a verified historical training log.

## 21.8 Interpretation of Results

The model reports excellent performance on the saved synthetic dataset evaluation.

However, the results do not establish:

- Equivalent performance on real financial transactions.
- Equivalent performance across all transaction types.
- Robustness to unseen fraud strategies.
- Calibrated real-world fraud probabilities.
- Production deployment reliability.

---

# 22. Probability Calibration

## 22.1 What Is Calibration?

[[Probability Calibration]] measures whether predicted probabilities correspond to observed event frequencies.

For example, among transactions assigned a fraud probability of 0.8, approximately 80% should actually be fraudulent if the model is well calibrated for that population.

## 22.2 Why SMOTE Can Affect Calibration

SMOTE changes the class distribution during training.

The model learns from a dataset with a higher proportion of fraud than the original evaluation population.

This can influence the interpretation of raw predicted probabilities.

Therefore, a model output of 0.95 does not automatically establish a real-world 95% probability of fraud.

## 22.3 Potential Improvements

- Calibration curves.
- Brier score.
- Platt scaling.
- Isotonic regression.
- Calibration using representative validation data.

No separate probability calibration procedure is implemented in the inspected pipeline.

The returned `fraud_probability` should be understood as the model's probability-like classification score.

---

# 23. Model Serialization

## 23.1 Why Save the Model?

Training the model whenever a transaction is submitted would be computationally expensive and unnecessary.

Instead, training produces a reusable artifact.

## 23.2 Saved Files

```text
models/xgb_fraud_model.joblib
models/metrics.json
```

## 23.3 Joblib Serialization

```python
joblib.dump(model, MODEL_PATH)
```

This saves the trained imbalanced-learn pipeline containing the SMOTE configuration and trained XGBoost classifier.

Metrics are saved separately:

```python
json.dump(metrics, f, indent=2)
```

## 23.4 Model Loading

```python
model = joblib.load(path)
```

The project checks whether the artifact exists before loading it.

If the file is missing, it raises FileNotFoundError with training instructions.

## 23.5 Security Consideration

Joblib artifacts may execute code during deserialization.

Therefore:

- Only load trusted artifacts.
- Verify model provenance.
- Protect model storage.
- Do not accept arbitrary model files from untrusted users.

## 23.6 Versioning Considerations

The project uses fixed artifact paths.

A production system could introduce:

- Model version identifiers.
- Training timestamps.
- Dataset hashes.
- Dependency versions.
- Feature schema versions.
- Model checksums.
- Deployment and rollback history.

---

# 24. Inference Pipeline

Implementation file:

`src/models/predict.py`

## 24.1 Single Transaction Preparation

```mermaid
flowchart TD
    A[Raw Transaction Dictionary]
    A --> B[Convert to DataFrame]
    B --> C[Generate Engineered Features]
    C --> D[One-Hot Encode Type]
    D --> E[Add Missing Feature Columns]
    E --> F[Restore Training Feature Order]
    F --> G[Model-Ready Input]
```

The function:

```python
prepare_single_transaction(transaction)
```

converts a transaction dictionary into a one-row DataFrame.

It applies the same feature-generation functions used during training.

## 24.2 Prediction

```python
prediction = int(model.predict(X)[0])

fraud_prob = float(
    model.predict_proba(X)[0][1]
)
```

The first operation returns the predicted class.

The second returns the positive-class score.

## 24.3 Risk Classification

Actual implemented risk thresholds:

```python
if fraud_prob < 0.3:
    risk_level = "LOW"
elif fraud_prob < 0.7:
    risk_level = "MEDIUM"
else:
    risk_level = "HIGH"
```

| Fraud Score | Risk Level |
|---|---|
| Below 0.3 | LOW |
| 0.3 to below 0.7 | MEDIUM |
| 0.7 or higher | HIGH |

## 24.4 Risk Level vs Binary Prediction

These are separate concepts.

The model uses its normal classification decision to determine FRAUD or LEGIT.

The application uses custom probability thresholds to assign LOW, MEDIUM or HIGH risk.

Illustrative examples:

| Score | Binary Prediction | Risk Level |
|---:|---|---|
| 0.10 | LEGIT | LOW |
| 0.40 | LEGIT | MEDIUM |
| 0.60 | FRAUD | MEDIUM |
| 0.90 | FRAUD | HIGH |

The classification boundary above illustrates the usual 0.5 threshold.

The implementation obtains its binary prediction directly from `model.predict()` rather than independently coding the 0.5 threshold.

## 24.5 Risk Threshold Justification

The thresholds 0.3 and 0.7 are application-level heuristics.

The inspected code does not establish that they were optimized using:

- Financial losses.
- Analyst capacity.
- Calibration experiments.
- Validation-set threshold analysis.

## 24.6 Complete Inference Workflow

```mermaid
flowchart TD
    A[Transaction] --> B[Feature Preparation]
    B --> C[Trained XGBoost]

    C --> D[Binary Prediction]
    C --> E[Fraud Score]

    E --> F[Risk Classification]
    B --> G[SHAP TreeExplainer]

    D --> H[Structured Prediction Result]
    E --> H
    F --> H
    G --> H
```

---

# 25. Explainable AI

## 25.1 Definition

[[Explainable AI]] focuses on helping users understand how a model produces its outputs.

This is especially important in domains where model predictions influence significant decisions.

## 25.2 Global vs Local Explainability

| Global Explainability | Local Explainability |
|---|---|
| Explains overall model behavior | Explains one particular prediction |
| Identifies generally important features | Identifies features influential for one observation |
| Useful for model understanding | Useful for individual case investigation |

FraudLens primarily provides local explainability.

## 25.3 Standard Feature Importance

A global feature-importance measure may indicate that balance error is generally important.

However, it does not necessarily explain why one specific transaction received a high score.

SHAP addresses this by calculating individual feature contributions.

---

# 26. SHAP

## 26.1 Definition

SHAP stands for SHapley Additive exPlanations.

It is based on Shapley values from cooperative game theory.

## 26.2 Cooperative Game Theory Intuition

Suppose three people contribute toward a shared outcome.

The question is how much credit should be attributed to each person.

One person's contribution may depend on which other people are participating.

Shapley values consider these different combinations and allocate contribution accordingly.

In machine learning:

| Game Theory | Machine Learning |
|---|---|
| Players | Input features |
| Coalition | Subset of features |
| Payout | Model output |
| Contribution | Feature attribution |

## 26.3 Shapley Value Formula

$$
\phi_i=
\sum_{S\subseteq N\setminus\{i\}}
\frac{|S|!(|N|-|S|-1)!}{|N|!}
[v(S\cup\{i\})-v(S)]
$$

Where:

- N is the complete feature set.
- S is a subset not containing feature i.
- v(S) represents the value associated with that subset.
- φ_i represents the contribution attributed to feature i.

The formula computes a weighted average of marginal contributions.

## 26.4 SHAP Additive Explanation

$$
f(x)=\phi_0+\sum_{i=1}^{n}\phi_i
$$

Where:

- φ_0 is the baseline model output.
- φ_i is the contribution of feature i.
- f(x) is the explained model output.

## 26.5 Positive and Negative SHAP Values

A positive SHAP value pushes the model output upward.

A negative SHAP value pushes it downward.

For FraudLens:

- Positive contributions generally move the raw model output toward fraud.
- Negative contributions generally move it toward legitimate.

## 26.6 Log-Odds vs Probability

The current implementation constructs:

```python
shap.TreeExplainer(xgb_model)
```

For a typical binary XGBoost classifier, the default raw model explanation is expressed in margin or log-odds space.

Therefore:

A SHAP value of +2.5 does not mean that the fraud probability increased by 250 percentage points.

This is important when interpreting the dashboard.

## 26.7 Illustrative SHAP Example

Suppose a prediction has:

| Component | Contribution |
|---|---:|
| Baseline | -3.0 |
| Origin balance error | +3.0 |
| Origin zeroed | +2.1 |
| Amount-to-balance ratio | +1.4 |
| Transaction hour | -0.4 |

Raw output:

$$
z=-3+3+2.1+1.4-0.4=3.1
$$

Probability-like score:

$$
p=\frac{1}{1+e^{-3.1}}
$$

$$
p\approx0.9569
$$

Approximately 95.69%.

These contributions are illustrative, not actual model outputs.

## 26.8 Waterfall Explanation

```mermaid
flowchart TD
    A["Baseline: -3.0"]
    A --> B["Balance Error: +3.0"]
    B --> C["Running Output: 0.0"]
    C --> D["Origin Zeroed: +2.1"]
    D --> E["Running Output: 2.1"]
    E --> F["Amount Ratio: +1.4"]
    F --> G["Running Output: 3.5"]
    G --> H["Transaction Hour: -0.4"]
    H --> I["Final Margin: 3.1"]
    I --> J["Sigmoid Score: 95.69 Percent"]
```

This demonstrates how multiple features combine into a prediction.

## 26.9 Interpretation Limitations

SHAP explains the model's behavior.

It does not prove:

- That fraud actually occurred.
- That a feature caused fraud.
- That the model learned a valid real-world relationship.
- That the feature attributions are independent of correlated inputs.

---

# 27. SHAP TreeExplainer

## 27.1 Why TreeExplainer?

Generic Shapley value computation can become expensive as the number of features increases.

TreeExplainer exploits the internal structure of decision-tree models.

This makes it more suitable for XGBoost than a generic model-agnostic explainer in this application.

## 27.2 Actual Implementation

```python
xgb_model = model.named_steps["classifier"]

explainer = shap.TreeExplainer(xgb_model)
```

The model artifact contains an imbalanced-learn pipeline.

The XGBoost classifier is extracted from the pipeline and passed directly to TreeExplainer.

## 27.3 Generating Explanations

```python
shap_values = explainer.shap_values(X)

base_value = float(explainer.expected_value)
```

Each model feature receives an attribution.

The implementation builds a dictionary mapping feature names to their contributions.

```python
shap_dict = {
    name: round(float(val), 4)
    for name, val in zip(
        feature_names,
        shap_values[0]
    )
}
```

## 27.4 Top Five Reasons

The implementation sorts features by absolute SHAP magnitude.

```python
sorted_features = sorted(
    shap_dict.items(),
    key=lambda x: abs(x[1]),
    reverse=True
)
```

The first five features are used as the top explanation reasons.

Important distinction:

The list includes both positive and negative contributions.

It is therefore a list of the five most influential features, not exclusively the five strongest fraud-increasing features.

## 27.5 Explanation Format

Illustrative reason:

```json
{
  "feature": "orig_zeroed",
  "value": 1.0,
  "shap_value": 2.1,
  "direction": "increases",
  "impact": "orig_zeroed=1.00 increases fraud risk by 2.1000"
}
```

The text is generated programmatically using the feature name and SHAP value.

The project does not use an LLM to generate these explanations.

## 27.6 Important Wording Improvement

The existing human-readable explanation says that a feature increases or decreases fraud risk by its SHAP magnitude.

A more technically precise description would specify that the contribution affects the raw model output or log-odds.

## 27.7 Correlated Features

FraudLens contains related features.

Examples:

- Original amount and log amount.
- Step, simulation day and hour.
- Raw balances and balance errors.
- Origin balance and amount-to-balance ratio.

SHAP contributions may be distributed across correlated features.

Consequently, one feature's attribution should not be interpreted as an isolated causal effect.

---

# 28. FastAPI Backend

Implementation file:

`src/api/app.py`

## 28.1 Objective

Provide programmatic access to fraud predictions and explanations.

Other applications can submit transactions through HTTP without importing the Python model code directly.

## 28.2 Backend Architecture

```mermaid
flowchart TD
    A[External Client] --> B[Uvicorn ASGI Server]
    B --> C[FastAPI Routing]
    C --> D[Pydantic Validation]
    D --> E[Prediction Endpoint]
    E --> F[Feature Preparation]
    F --> G[XGBoost Inference]
    F --> H[SHAP Explainer]
    G --> I[Response Schema]
    H --> I
    I --> J[JSON HTTP Response]
```

## 28.3 API Endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| GET | / | Service information |
| GET | /health | Health information |
| POST | /predict | Score one transaction |
| GET | /docs | Automatically generated Swagger UI |

There is no custom batch prediction HTTP endpoint in the inspected API.

Batch prediction is implemented in the shared Python module and exposed through Streamlit.

## 28.4 Root Endpoint

Example response:

```json
{
  "service": "FraudLens API",
  "status": "running",
  "docs": "/docs"
}
```

## 28.5 Health Endpoint

```json
{
  "status": "healthy",
  "model_loaded": true
}
```

The endpoint reports whether the model variable is populated.

It does not execute a test prediction or verify the complete inference pipeline.

It also returns the text `healthy` even if `model_loaded` is false.

This is a limitation for readiness monitoring.

## 28.6 Prediction Endpoint

```text
POST /predict
```

The endpoint accepts one transaction and returns a prediction with SHAP explanations.

## 28.7 Request Example

```json
{
  "step": 1,
  "type": "TRANSFER",
  "amount": 200000,
  "oldbalanceOrg": 200000,
  "newbalanceOrig": 0,
  "oldbalanceDest": 0,
  "newbalanceDest": 200000
}
```

## 28.8 Request Validation

The actual Pydantic model defines:

| Field | Type | Constraint |
|---|---|---|
| step | int | 1 through 744 |
| type | str | Checked against supported types in endpoint |
| amount | float | Greater than zero |
| oldbalanceOrg | float | Nonnegative |
| newbalanceOrig | float | Nonnegative |
| oldbalanceDest | float | Nonnegative |
| newbalanceDest | float | Nonnegative |

Example:

```python
amount: float = Field(..., gt=0)
```

This requires a positive amount.

## 28.9 Supported Transaction Types

The endpoint explicitly verifies:

```python
transaction.type in (
    "TRANSFER",
    "CASH_OUT"
)
```

Other transaction types are rejected.

## 28.10 Response Schema

The response includes:

| Field | Meaning |
|---|---|
| prediction | Numerical class |
| prediction_label | FRAUD or LEGIT |
| fraud_probability | Positive-class score |
| risk_level | LOW, MEDIUM or HIGH |
| top_reasons | Five influential feature explanations |
| shap_values | Attribution for each feature |
| feature_values | Transformed input feature values |
| base_value | SHAP baseline |

The response schema is defined using Pydantic.

## 28.11 Illustrative Response

```json
{
  "prediction": 1,
  "prediction_label": "FRAUD",
  "fraud_probability": 0.9569,
  "risk_level": "HIGH",
  "base_value": -3.0,
  "shap_values": {
    "orig_zeroed": 2.1
  },
  "feature_values": {
    "orig_zeroed": 1.0
  },
  "top_reasons": [
    {
      "feature": "orig_zeroed",
      "value": 1.0,
      "shap_value": 2.1,
      "direction": "increases",
      "impact": "orig_zeroed=1.00 increases fraud risk by 2.1000"
    }
  ]
}
```

This is an abbreviated illustrative response, not a recorded prediction.

A normal successful response contains all model feature values and the corresponding SHAP values.

---

# 29. FastAPI Lifespan and Model Loading

## 29.1 Problem

Model loading can be relatively expensive.

An inefficient architecture would reload the serialized model for every incoming request.

```mermaid
flowchart TD
    A[Request 1] --> B[Load Model]
    B --> C[Predict]

    D[Request 2] --> E[Load Model Again]
    E --> F[Predict Again]
```

This creates unnecessary disk I/O, deserialization overhead and latency.

## 29.2 Implemented Solution

The application uses FastAPI's lifespan mechanism.

```python
@asynccontextmanager
async def lifespan(app: FastAPI):
    global model, explainer

    model = load_model()
    explainer = get_shap_explainer(model)

    yield
```

The model and SHAP explainer are loaded when the application starts.

## 29.3 Lifecycle

```mermaid
stateDiagram-v2
    [*] --> Starting
    Starting --> LoadingModel
    LoadingModel --> LoadingExplainer
    LoadingExplainer --> Ready
    Ready --> Ready: Handle Prediction
    Ready --> Shutdown
    Shutdown --> [*]
```

## 29.4 Benefits

- Avoid repeated model deserialization.
- Avoid reconstructing the SHAP explainer for every request.
- Reduce repeated initialization cost.
- Simplify inference handling.

## 29.5 Process-Level Sharing

The loaded model is shared within the running API process.

If the deployment uses multiple worker processes, each worker may load its own model copy.

It is not a globally shared singleton across machines or processes.

## 29.6 Startup Failure

If the model artifact cannot be loaded, initialization can fail before the application becomes ready.

A production deployment should expose appropriate readiness and startup checks.

---

# 30. API Error Handling

## 30.1 Implemented HTTP Status Codes

| Code | Meaning | FraudLens Scenario |
|---|---|---|
| 200 | Success | Valid prediction |
| 400 | Bad Request | Unsupported transaction type |
| 422 | Validation Error | Invalid request schema or constraints |
| 503 | Service Unavailable | Model is not loaded |
| 500 | Internal Server Error | Unexpected prediction failure |

## 30.2 Validation Error Example

```json
{
  "amount": -100
}
```

A negative amount violates the Pydantic constraint.

A valid request must also contain the remaining required fields.

## 30.3 Unsupported Type

A transaction with type PAYMENT is rejected by the endpoint.

## 30.4 Model Unavailable

```python
if model is None:
    raise HTTPException(
        status_code=503,
        detail="Model not loaded"
    )
```

## 30.5 Unexpected Failure

```python
except Exception as e:
    raise HTTPException(
        status_code=500,
        detail=str(e)
    )
```

## 30.6 Security Limitation

Returning raw exception messages may expose internal implementation details.

A production API should:

- Log detailed errors internally.
- Return sanitized client-facing messages.
- Include request correlation identifiers.
- Avoid leaking sensitive transaction information.

## 30.7 Concurrency Limitation

The prediction endpoint is declared using `async def`.

However, model inference and SHAP computation are synchronous operations.

An asynchronous endpoint declaration does not automatically make CPU-intensive computation nonblocking.

Under load, synchronous work inside the event loop may reduce responsiveness.

Potential improvements:

- Synchronous FastAPI route with thread-pool execution.
- Explicit thread offloading.
- Multiple worker processes.
- Dedicated inference service.
- Asynchronous job queue for large batches.

Actual concurrency behavior should be measured before selecting an approach.

---

# 31. Streamlit Frontend

Implementation:

`streamlit_app/app.py`

## 31.1 Why Streamlit?

The application's primary objective is to demonstrate and interact with a machine learning system.

Streamlit allows development of an interactive dashboard using Python.

Advantages:

- Fast prototyping.
- Direct integration with Pandas.
- Easy chart rendering.
- Simple input widgets.
- No separate frontend build system.

Trade-offs:

- Less control than a custom React frontend.
- Rerun-based execution model.
- Potential challenges with complex application state.
- Limited suitability for some large enterprise UI requirements.

## 31.2 Dashboard Structure

```mermaid
flowchart TD
    A[FraudLens Dashboard]

    A --> B[Single Transaction Tab]
    A --> C[Batch Upload Tab]

    B --> D[Sidebar Input Form]
    B --> E[Quick Examples]
    B --> F[Prediction Summary]
    B --> G[SHAP Waterfall]
    B --> H[Top Feature Contributions]
    B --> I[Interactive Feature Chart]
    B --> J[Raw JSON]

    C --> K[CSV Upload]
    C --> L[Data Preview]
    C --> M[Batch Scoring]
    C --> N[Risk Distribution]
    C --> O[Top Flagged Transactions]
    C --> P[Results Table]
    C --> Q[Download CSV]
```

## 31.3 Streamlit Execution Model

Streamlit commonly reruns the script when widget interactions change application state.

Without caching, this could result in repeated model loading.

## 31.4 Resource Caching

Actual implementation:

```python
@st.cache_resource
def init_model():
    model = load_model()
    explainer = get_shap_explainer(model)
    return model, explainer
```

The application reuses cached model and explainer resources across reruns.

## 31.5 Single Transaction Input

The sidebar includes:

- Transaction type.
- Day of month.
- Hour of day.
- Transaction amount.
- Origin balance before.
- Origin balance after.
- Destination balance before.
- Destination balance after.

## 31.6 Converting Time to Simulation Step

The UI computes:

```python
step = (day - 1) * 24 + hour
```

Example:

Day 3, hour 10:

$$
step=(3-1)\times24+10=58
$$

## 31.7 Time Validation Inconsistency

The API accepts steps from 1 through 744.

The Streamlit time conversion can produce step 0 for day 1 at midnight.

It also uses a day range of 1 through 30, which differs from the API's full allowed step range.

Because Streamlit bypasses the REST API, its direct prediction path does not receive Pydantic API validation.

A shared validation function would make these interfaces consistent.

## 31.8 Preset Examples

The dashboard provides suspicious and legitimate example buttons.

Suspicious preset:

- TRANSFER.
- Early-hour transaction.
- Amount of 350,000.
- Origin balance reduced to zero.

Legitimate preset:

- CASH_OUT.
- Midday transaction.
- Amount of 500.
- Original balance of 10,000.
- Remaining balance of 9,500.

These are demonstration inputs.

Their actual model outputs require execution.

## 31.9 Single Transaction Results

The dashboard shows:

- Transaction details.
- Predicted class.
- Fraud score.
- Risk level.
- SHAP waterfall plot.
- Top feature contributions.
- Interactive SHAP bar chart.
- Expandable raw JSON response.

## 31.10 Result Visualization

The application uses:

- Red for higher-risk indicators.
- Blue for negative SHAP contributions.
- Green for low-risk status.
- Warning styling for medium risk.

## 31.11 SHAP Recalculation

The prediction function already computes SHAP values.

For the single-transaction waterfall plot, the Streamlit application prepares the transaction and calculates SHAP values again.

This introduces repeated computation.

A potential optimization is to reuse the existing unrounded explanation data.

---

# 32. Batch Transaction Scoring

## 32.1 Objective

Allow an analyst to score multiple transactions rather than manually entering each record.

## 32.2 Required CSV Columns

```csv
step,type,amount,oldbalanceOrg,newbalanceOrig,oldbalanceDest,newbalanceDest
1,TRANSFER,200000,200000,0,0,200000
200,CASH_OUT,500,15000,14500,80000,80500
50,TRANSFER,80000,80000,0,50000,130000
```

## 32.3 Batch Workflow

```mermaid
flowchart TD
    A[Upload CSV] --> B[Read into DataFrame]
    B --> C[Check Required Columns]
    C --> D[Separate Supported and Unsupported Types]

    D --> E[Supported Transactions]
    D --> F[Unsupported Transactions]

    E --> G[Vectorized Feature Engineering]
    G --> H[Align Model Features]
    H --> I[Batch Prediction]
    H --> J[Batch SHAP]

    I --> K[Build Result DataFrame]
    J --> K

    F --> L[Mark as SKIPPED]
    L --> M[Combine Results]
    K --> M

    M --> N[Dashboard Summary]
    M --> O[Download Results]
```

## 32.4 Two Batch Implementations

The prediction module provides:

```python
predict_batch()
```

and:

```python
predict_batch_df()
```

### predict_batch()

Accepts a list of transaction dictionaries.

It creates one explainer and loops over transactions, calling the single-prediction function.

### predict_batch_df()

Accepts a Pandas DataFrame.

It generates features for the entire supported batch and performs model inference on the whole feature matrix.

The Streamlit application uses this DataFrame-based implementation.

## 32.5 Vectorization

Instead of processing every transaction independently through Python loops, vectorized operations process multiple values through array-oriented implementations.

Example:

```python
predictions = model.predict(X)

probabilities = model.predict_proba(X)[:, 1]
```

This reduces repeated invocation overhead.

## 32.6 Batch SHAP

```python
shap_values = explainer.shap_values(X)
```

The implementation computes SHAP values for all valid rows.

For each row, it identifies the feature with the greatest absolute contribution:

```python
feat_idx = int(
    np.argmax(np.abs(shap_values[i]))
)
```

This means the top feature may increase or decrease the fraud score.

## 32.7 Unsupported Transactions

Transactions other than TRANSFER or CASH_OUT are marked:

```text
prediction = -1
prediction_label = SKIPPED
fraud_probability = None
risk_level = N/A
top_risk_feature = N/A (invalid type)
```

If no supported transaction exists in the uploaded file, the batch function raises ValueError.

## 32.8 Batch Output Schema

The scored DataFrame adds:

- prediction.
- prediction_label.
- fraud_probability.
- risk_level.
- top_risk_feature.

## 32.9 Batch Dashboard

The dashboard presents:

- Total transactions scored.
- Number predicted as fraud.
- Number predicted as legitimate.
- Predicted fraud rate.
- Number of skipped transactions.
- Risk distribution chart.
- Ten highest-scoring flagged transactions.
- Complete results table.
- CSV download.

## 32.10 Predicted Fraud Rate

The dashboard calculates:

$$
PredictedFraudRate=
\frac{TransactionsPredictedFraud}
{TransactionsScored}\times100
$$

This is not the actual fraud prevalence unless ground-truth labels are available.

## 32.11 Batch Validation Limitations

The batch function verifies required columns and supported types.

It does not apply the full Pydantic validation rules used by the REST API to each row.

Potential problematic inputs:

- Negative amounts.
- Invalid step values.
- Missing numerical values.
- Non-numeric strings.
- Infinite values.
- Malformed financial balances.

## 32.12 Batch Ordering

The implementation processes valid rows and appends skipped rows afterward.

This can change the original transaction ordering.

A production batch system should retain an original row identifier or index for reliable reconciliation.

## 32.13 Batch Memory Requirements

Batch SHAP creates an attribution matrix covering all scored observations and features.

For N transactions and F features, the attribution matrix requires storage proportional to:

$$
O(NF)
$$

Large uploads may increase memory consumption significantly.

A stronger production implementation could score data in chunks and generate explanations selectively.

---

# 33. End-to-End API Sequence

```mermaid
sequenceDiagram
    actor Client
    participant API as FastAPI
    participant VAL as Pydantic
    participant FE as Feature Engineering
    participant ML as XGBoost
    participant SHAP as TreeExplainer

    Client->>API: POST /predict
    API->>VAL: Validate request

    alt Invalid request
        VAL-->>Client: Validation error
    else Valid request
        VAL-->>API: Parsed transaction
        API->>API: Check supported type
        API->>FE: Generate model features
        FE-->>API: Ordered numerical input

        API->>ML: Predict class and probability
        ML-->>API: Prediction result

        API->>SHAP: Explain input features
        SHAP-->>API: Feature attributions

        API->>API: Assign risk level
        API->>API: Build response
        API-->>Client: JSON prediction
    end
```

---

# 34. Data Storage and Database Design

## 34.1 Current Storage Architecture

FraudLens does not use a relational database in the inspected application.

Its persistent storage consists primarily of files.

| Data | Storage |
|---|---|
| Raw Dataset | CSV |
| Optional Processed Splits | CSV |
| Trained Model | Joblib |
| Evaluation Metrics | JSON |
| Batch Output | Downloadable CSV |

## 34.2 Why No Database?

The application is designed as a model demonstration and scoring tool.

It does not currently require:

- Persistent user accounts.
- Transaction history management.
- Analyst case ownership.
- Investigation status tracking.
- Feedback storage.

Adding a database without such requirements would introduce unnecessary complexity.

## 34.3 Proposed Enterprise Database

For an enterprise fraud investigation system, a PostgreSQL database could be introduced.

```mermaid
erDiagram
    TRANSACTIONS ||--o{ PREDICTIONS : receives
    MODEL_VERSIONS ||--o{ PREDICTIONS : generates
    PREDICTIONS ||--o| ALERTS : creates
    ALERTS ||--o{ INVESTIGATIONS : reviewed_in
    ANALYSTS ||--o{ INVESTIGATIONS : performs

    TRANSACTIONS {
        uuid id PK
        decimal amount
        string type
        datetime occurred_at
    }

    MODEL_VERSIONS {
        uuid id PK
        string version
        datetime deployed_at
    }

    PREDICTIONS {
        uuid id PK
        uuid transaction_id FK
        uuid model_version_id FK
        decimal fraud_score
        string risk_level
        json explanation
    }

    ALERTS {
        uuid id PK
        uuid prediction_id FK
        string status
        datetime created_at
    }

    ANALYSTS {
        uuid id PK
        string name
    }

    INVESTIGATIONS {
        uuid id PK
        uuid alert_id FK
        uuid analyst_id FK
        string outcome
    }
```

This is a proposed architecture, not an existing FraudLens feature.

---

# 35. Software Engineering Design

## 35.1 Separation of Concerns

Each major module has a distinct responsibility.

| Module | Responsibility |
|---|---|
| Preprocessing | Dataset quality and splitting |
| Feature Engineering | Numerical feature creation |
| Training | Model fitting and evaluation |
| Prediction | Inference and explanations |
| API | HTTP interaction |
| Dashboard | User interaction and visualization |

## 35.2 DRY Principle

The same prediction and feature functions are used across multiple application interfaces.

This avoids maintaining separate ML implementations for FastAPI and Streamlit.

## 35.3 Single Responsibility

Functions perform specific tasks.

Examples:

- load_data().
- clean_data().
- split_data().
- create_transaction_features().
- build_model().
- evaluate_model().
- load_model().
- prepare_single_transaction().
- predict_with_explanation().

## 35.4 Dependency Injection

The prediction function accepts optional model and explainer arguments.

```python
def predict_with_explanation(
    transaction,
    model=None,
    explainer=None
):
    ...
```

The API and Streamlit dashboard can supply already-loaded resources.

Advantages:

- Resource reuse.
- Easier testing.
- Reduced hard coupling to model loading.
- Ability to supply mock model objects.

This is a lightweight form of dependency injection.

## 35.5 Pipeline Pattern

The imbalanced-learn pipeline organizes training into sequential components.

```mermaid
flowchart LR
    A[Training Data] --> B[SMOTE]
    B --> C[XGBoost]
```

## 35.6 Facade-Like Interface

The `predict_with_explanation()` function combines:

- Feature preparation.
- Classification.
- Probability scoring.
- Risk mapping.
- SHAP explanation.
- Response construction.

Callers can use one function instead of coordinating these operations separately.

This resembles a facade-style interface.

## 35.7 Resource Caching

Both serving interfaces avoid repeatedly loading model resources.

- FastAPI uses lifespan initialization.
- Streamlit uses cache_resource.

## 35.8 Areas for Improvement

The code could benefit from:

- Stronger dependency boundaries.
- Centralized input validation.
- Versioned feature schemas.
- Configuration files for model parameters.
- Structured logging.
- More precise type annotations.
- Consistent error handling.

---

# 36. Testing

## 36.1 Reported Test Suite

The README reports 34 automated tests across:

- Data preprocessing.
- Feature engineering.
- API functionality.

The actual individual test files were not inspected in this documentation pass.

Therefore, 34 is a repository-reported count rather than a freshly executed test result.

## 36.2 Unit Testing

[[Unit Testing]] verifies isolated functions.

Feature engineering is particularly suitable for unit testing because many transformations are deterministic.

Example:

```python
def test_origin_balance_error():
    df = pd.DataFrame({
        "step": [1],
        "type": ["TRANSFER"],
        "amount": [300],
        "oldbalanceOrg": [1000],
        "newbalanceOrig": [200],
        "oldbalanceDest": [0],
        "newbalanceDest": [300]
    })

    result = create_transaction_features(df)

    assert result["orig_balance_error"].iloc[0] == -500
```

This is an illustrative test, not a confirmed copy of an existing test.

## 36.3 Recommended Feature Tests

| Feature | Scenario |
|---|---|
| Origin balance error | Consistent balance |
| Origin balance error | Positive discrepancy |
| Origin balance error | Negative discrepancy |
| Destination balance error | Consistent transfer |
| Origin zeroed | Zero ending balance |
| Amount ratio | Zero original balance |
| Log amount | Large amount |
| Hour | Step divisible by 24 |
| Off-hours | Hour 5 |
| Off-hours | Hour 6 |
| One-hot encoding | Single-category input |
| Feature schema | Missing dummy column |

## 36.4 Preprocessing Tests

Recommended checks:

- Missing dataset file.
- Removal of account identifiers.
- Removal of rule-based flag.
- Duplicate removal.
- Missing value handling.
- Supported type filtering.
- Target separation.
- Train-test stratification.

## 36.5 API Tests

Recommended cases:

| Request | Expected Result |
|---|---|
| Valid transaction | 200 |
| Unsupported type | 400 |
| Negative amount | 422 |
| Missing required field | 422 |
| Step outside allowed range | 422 |
| Model unavailable | 503 |
| Unexpected inference exception | 500 |

## 36.6 Integration Testing

Integration tests should verify:

- Saved model loading.
- Feature transformation compatibility.
- Model prediction.
- SHAP output shape.
- Response schema compatibility.
- API request-to-response workflow.

## 36.7 Model Tests

Machine learning testing should also include:

- Regression checks on evaluation metrics.
- Model input schema checks.
- Prediction stability.
- Probability calibration.
- Performance on different transaction subsets.
- Temporal evaluation.

## 36.8 Actual CI Test Scope

The inspected GitHub Actions workflow executes:

```bash
pytest tests/test_preprocess.py tests/test_features.py -v
```

It does not execute the entire reported test suite.

In particular, API tests are not included in this CI command.

> [!important]
> The project reports 34 automated tests, but the current CI workflow runs only the preprocessing and feature test files.
>
> Do not claim that all 34 tests are automatically executed on every push without verifying the complete workflow and test counts.

---

# 37. Continuous Integration

Implementation:

`.github/workflows/ci.yml`

## 37.1 What Is CI?

[[Continuous Integration]] automatically validates software changes when they are integrated into a repository.

## 37.2 Actual Triggers

The workflow runs on:

- Pushes to main.
- Pull requests targeting main.

## 37.3 Workflow Steps

```mermaid
flowchart TD
    A[Push or Pull Request]
    A --> B[Checkout Repository]
    B --> C[Setup Python 3.12]
    C --> D[Restore Pip Cache]
    D --> E[Install Dependencies]
    E --> F[Ruff Lint]
    F --> G[Preprocessing Tests]
    G --> H[Feature Engineering Tests]
    H --> I[CI Result]
```

## 37.4 Linting

```bash
ruff check src/ tests/
```

Linting can identify:

- Unused imports.
- Certain programming mistakes.
- Code-style issues.
- Potential maintainability problems.

## 37.5 Test Execution

```bash
pytest tests/test_preprocess.py tests/test_features.py -v
```

## 37.6 Dependency Caching

The workflow caches pip packages using a key derived from `requirements.txt`.

This can reduce repeated dependency download time.

## 37.7 CI vs CD

The inspected workflow performs continuous integration.

It does not include an automated deployment stage.

Although the README uses the term CI/CD, the verified workflow itself performs linting and testing rather than continuous delivery or deployment.

## 37.8 Potential Improvements

- Execute API tests.
- Execute the complete test suite.
- Verify model artifact compatibility.
- Build Docker images.
- Run container smoke tests.
- Scan dependencies.
- Publish versioned artifacts.
- Deploy after approval.

---

# 38. Docker and Containerization

## 38.1 Why Docker?

Machine learning applications have multiple dependencies.

Differences in operating systems and Python environments can create compatibility issues.

Docker packages the application with a controlled runtime environment.

## 38.2 Dockerfile

Actual Dockerfile:

```dockerfile
FROM python:3.12-slim

WORKDIR /app

RUN apt-get update && apt-get install -y \
    --no-install-recommends libgomp1 \
    && rm -rf /var/lib/apt/lists/*

COPY requirements.txt .

RUN pip install --no-cache-dir \
    -r requirements.txt

COPY . .

EXPOSE 8000

CMD ["uvicorn", "src.api.app:app",
     "--host", "0.0.0.0",
     "--port", "8000"]
```

## 38.3 Base Image

```dockerfile
FROM python:3.12-slim
```

Provides a relatively small Linux-based Python environment.

## 38.4 OpenMP Dependency

```text
libgomp1
```

Provides runtime support required by numerical libraries such as XGBoost in relevant Linux environments.

## 38.5 Docker Layer Caching

The dependency file is copied and installed before copying the application source.

This allows Docker to reuse the dependency-installation layer when application files change but requirements remain unchanged.

## 38.6 Container Entrypoint

The default command launches Uvicorn and serves FastAPI on port 8000.

## 38.7 Docker Compose

The project defines two services:

- api.
- streamlit.

```mermaid
flowchart TD
    HOST[Host Machine]

    subgraph Compose["Docker Compose"]
        API[FastAPI Container]
        UI[Streamlit Container]
    end

    MODELS[(Host Models Directory)]

    HOST -->|Port 8000| API
    HOST -->|Port 8501| UI

    MODELS --> API
    MODELS --> UI

    UI -. Startup dependency .-> API
```

## 38.8 Shared Model Volume

Both services mount:

```yaml
volumes:
  - ./models:/app/models
```

This makes the host's model artifacts available inside both containers.

The model directory must contain the required artifact.

## 38.9 Streamlit Command

The Streamlit service overrides the default image command.

```bash
streamlit run streamlit_app/app.py \
  --server.port=8501 \
  --server.address=0.0.0.0
```

## 38.10 Health Check

The API service defines a health check using:

```bash
curl -f http://localhost:8000/health
```

It uses:

- 30-second interval.
- 10-second timeout.
- Three retries.

## 38.11 Container Health Check Limitation

The Dockerfile installs `libgomp1` but does not explicitly install curl.

The health check may fail if curl is not available in the base image.

The actual container should be tested.

Possible solutions:

- Install curl.
- Use a Python-based HTTP health check.

## 38.12 Dependency Limitation

The Streamlit service uses:

```yaml
depends_on:
  - api
```

This expresses startup ordering but does not necessarily wait for successful model readiness.

Additionally, Streamlit does not actually call the API in the inspected implementation.

The dependency is therefore not required for its direct model-scoring functionality.

## 38.13 Dependency Reproducibility

The requirements file specifies minimum versions using operators such as:

```text
xgboost>=2.0.0
shap>=0.43.0
```

This allows newer library versions to be installed.

Docker provides environmental consistency, but unpinned dependency versions can still cause future build or model-deserialization differences.

A production setup should use tested dependency locks or pinned versions.

---

# 39. Deployment and Running the Project

## 39.1 Clone the Repository

```bash
git clone https://github.com/srujankothuri/FraudLens.git

cd FraudLens
```

## 39.2 Create Virtual Environment

```bash
python -m venv venv
```

macOS or Linux:

```bash
source venv/bin/activate
```

## 39.3 Install Dependencies

```bash
pip install -r requirements.txt
```

## 39.4 Prepare Dataset

Download PaySim and place the required CSV at:

```text
data/raw/transactions.csv
```

Training is necessary if the model artifact is unavailable.

## 39.5 Train Model

```bash
python -m src.models.train
```

## 39.6 Run FastAPI

```bash
uvicorn src.api.app:app --reload
```

API:

http://localhost:8000

Swagger documentation:

http://localhost:8000/docs

## 39.7 Run Streamlit

```bash
streamlit run streamlit_app/app.py
```

Dashboard:

http://localhost:8501

## 39.8 Run Tests

```bash
pytest -v
```

## 39.9 Run Docker Compose

```bash
docker compose up --build
```

## 39.10 API Request Example

```bash
curl -X POST http://localhost:8000/predict \
  -H "Content-Type: application/json" \
  -d '{
    "step": 1,
    "type": "TRANSFER",
    "amount": 200000,
    "oldbalanceOrg": 200000,
    "newbalanceOrig": 0,
    "oldbalanceDest": 0,
    "newbalanceDest": 200000
  }'
```

## 39.11 Public Deployment

The repository lists a Streamlit Cloud deployment:

https://fraudlens-srujankothuri.streamlit.app/

The dashboard can operate independently of a publicly deployed FastAPI service because it loads the model directly.

The source review does not establish a separate publicly hosted API endpoint.

---

# 40. Performance Optimization

## 40.1 Model Initialization

Implemented optimizations:

- FastAPI loads the model once per process.
- FastAPI creates the SHAP explainer during startup.
- Streamlit caches model and explainer resources.

## 40.2 Batch Vectorization

The DataFrame batch function processes features and predictions in batches rather than calling the single-prediction function independently for every transaction.

## 40.3 XGBoost Multithreading

The classifier uses:

```python
n_jobs=-1
```

This permits the library to use available CPU threads.

Under concurrent load, multiple requests using many threads may cause oversubscription.

Thread configuration should be benchmarked in the intended deployment environment.

## 40.4 Reported Inference Latency

The broader resume reports approximately 50 ms inference.

The inspected code does not include a reproducible benchmark establishing:

- The hardware used.
- Batch size.
- Warm vs cold startup.
- Number of repetitions.
- Whether feature preparation is included.
- Whether SHAP is included.
- Whether HTTP transport is included.

The figure should be treated as a reported benchmark requiring supporting evidence.

## 40.5 Latency Breakdown

A complete request may involve:

$$
T_{total}=
T_{network}
+
T_{validation}
+
T_{features}
+
T_{prediction}
+
T_{SHAP}
+
T_{serialization}
$$

Model-only latency is not equivalent to total endpoint latency.

## 40.6 Benchmarking Plan

A stronger performance evaluation would separately measure:

- Cold model loading.
- Warm single prediction.
- Feature generation.
- SHAP explanation generation.
- API round-trip time.
- Batch throughput.
- Concurrent request behavior.

Useful metrics:

- Median latency.
- P95 latency.
- P99 latency.
- Transactions per second.
- CPU utilization.
- Memory consumption.

## 40.7 Potential Bottlenecks

- DataFrame creation for single predictions.
- SHAP computation.
- Repeated waterfall explanation computation.
- Large batch uploads.
- Model memory per process.
- CPU contention.
- JSON serialization of feature explanations.

---

# 41. Security and Privacy

## 41.1 Current Security Mechanisms

The current API implements:

- Typed request schemas.
- Numerical input constraints.
- Supported transaction type validation.
- Response schemas.
- Basic error handling.

## 41.2 Authentication

The inspected FastAPI implementation does not include user authentication.

There are no established:

- JWT authentication dependencies.
- API key checks.
- OAuth integration.
- User accounts.
- Role-based access rules.

Input validation is not authentication.

## 41.3 Authorization

The application does not currently distinguish analyst roles or access privileges.

A production financial platform would require explicit authorization policies.

## 41.4 Sensitive Financial Information

Real transaction data can include sensitive information.

A production system should consider:

- Encryption in transit.
- Encryption at rest.
- Access restrictions.
- Retention policies.
- Audit logging.
- Data minimization.
- Secure deletion.
- Compliance requirements.

The project uses synthetic data for experimentation.

## 41.5 Threat Model

| Threat | Proposed Protection |
|---|---|
| Unauthorized API use | Authentication |
| Unauthorized investigation access | Role-based authorization |
| Excessive API requests | Rate limiting |
| Large malicious CSV uploads | Size and row limits |
| Malformed financial records | Shared schema validation |
| Model artifact tampering | Trusted storage and checksums |
| Internal error disclosure | Sanitized responses |
| Sensitive data exposure | Logging and retention controls |
| Model exploitation | Monitoring and restricted access |

## 41.6 Public Demo Limitation

Users should not upload confidential financial transaction records to a public demonstration application unless appropriate data handling, security and privacy arrangements are established.

---

# 42. Model Monitoring and Concept Drift

## 42.1 Data Drift

[[Data Drift]] occurs when the distribution of input features changes.

Examples:

- Transaction amounts increase over time.
- Customer usage shifts toward different transaction types.
- Transaction frequency changes.

## 42.2 Concept Drift

[[Concept Drift]] occurs when relationships between inputs and target outcomes change.

For example, existing fraud indicators may become less useful as financial behavior evolves.

## 42.3 Why Monitoring Matters

A model that performed well during training may deteriorate after deployment.

```mermaid
flowchart LR
    A[Historical Training Data] --> B[Trained Model]
    B --> C[New Transactions]
    C --> D[Monitor Predictions]
    D --> E[Compare With Outcomes]
    E --> F{Performance Declining?}
    F -->|Yes| G[Investigate and Retrain]
    G --> B
```

This is a proposed production monitoring lifecycle.

## 42.4 Potential Monitoring Metrics

- Feature distribution changes.
- Fraud score distribution.
- Predicted fraud rate.
- Precision after investigations.
- Recall when reliable fraud labels become available.
- False positive investigation cost.
- Inference latency.
- Model error rates.

## 42.5 Retraining

A reliable retraining process should include:

1. Collect recent labeled data.
2. Validate dataset quality.
3. Train candidate models.
4. Evaluate temporal performance.
5. Compare with the current model.
6. Review performance and risk.
7. Deploy approved versions.
8. Monitor outcomes.
9. Support rollback.

No automated retraining system is established in the current project.

---

# 43. Business Workflow and Human Oversight

## 43.1 Proposed Analyst Workflow

```mermaid
flowchart TD
    A[Incoming Transactions] --> B[Fraud Scoring]
    B --> C{Risk Level}

    C -->|LOW| D[Normal Processing]
    C -->|MEDIUM| E[Review Queue]
    C -->|HIGH| F[Priority Review]

    E --> G[Human Analyst]
    F --> G

    G --> H{Investigation Outcome}
    H --> I[Legitimate]
    H --> J[Confirmed Fraud]
    H --> K[Further Investigation]

    I --> L[Feedback Dataset]
    J --> L
```

This is a potential enterprise workflow, not existing FraudLens case-management functionality.

## 43.2 Why Human-in-the-Loop?

Machine learning predictions can be incorrect.

Human review can consider information unavailable to the model.

Examples:

- Customer explanations.
- Transaction history.
- Account relationships.
- Operational context.
- Independent fraud evidence.

## 43.3 Cost-Sensitive Decision-Making

Different errors have different business consequences.

Suppose:

- Cost of investigating a false positive = C_FP.
- Cost of missing fraud = C_FN.

A simplified expected evaluation cost is:

$$
TotalCost=FP\times C_{FP}+FN\times C_{FN}
$$

A production decision threshold could be selected based on this cost and operational constraints.

Real fraud losses may depend on transaction amounts rather than a single fixed cost.

## 43.4 Analyst Capacity

Even a high-recall system may be impractical if it produces more alerts than analysts can investigate.

Useful metrics include:

- Alerts per day.
- Investigations per analyst.
- Time per investigation.
- Confirmed fraud per investigation.
- Financial loss detected.
- False positive rate.
- Time to resolve suspicious transactions.

---

# 44. Major Engineering Challenges

## 44.1 Highly Imbalanced Data

Problem:

Fraud represents a small fraction of financial transactions.

Implemented response:

- Stratified splitting.
- SMOTE.
- Precision, recall and PR-AUC evaluation.

Remaining concern:

SMOTE can distort feature relationships and predicted probability calibration.

## 44.2 Raw Transaction Features

Problem:

Raw balances do not explicitly expose accounting discrepancies and account-emptying patterns.

Implemented response:

Generate eight domain-driven features.

## 44.3 Explainability

Problem:

A classification score alone provides limited insight into model behavior.

Implemented response:

Integrate SHAP TreeExplainer and visualize individual feature contributions.

## 44.4 Training-Serving Consistency

Problem:

Training and prediction must use compatible feature representations.

Implemented response:

Reuse feature functions and enforce a fixed inference feature order.

Remaining concern:

The feature schema and categorical encoding could be serialized more robustly.

## 44.5 Model Loading Overhead

Problem:

Repeated model deserialization wastes resources.

Implemented response:

- FastAPI lifespan.
- Streamlit resource caching.

## 44.6 Batch Performance

Problem:

Scoring transactions one at a time introduces unnecessary overhead.

Implemented response:

Vectorized DataFrame scoring and batch SHAP computation.

## 44.7 Deployment Complexity

Problem:

Machine learning dependencies can vary between development environments.

Implemented response:

Docker, dependency declarations and GitHub Actions.

Remaining concern:

Dependencies are not fully pinned, and the complete Docker runtime has not been verified in this review.

---

# 45. Results and Achievements

## 45.1 Verified Saved Evaluation Metrics

| Metric | Result |
|---|---:|
| Fraud Precision | 99.33% |
| Fraud Recall | 99.69% |
| Fraud F1 | 99.51% |
| PR-AUC | 0.9981 |
| ROC-AUC | 0.9992 |
| Test Samples | 554079 |
| Actual Fraud Samples | 1639 |
| Correctly Detected Fraud | 1634 |
| Missed Fraud | 5 |
| False Alarms | 11 |

## 45.2 Application Achievements

- Eight engineered features.
- Sixteen model input features.
- XGBoost classification.
- SMOTE training pipeline.
- Per-transaction SHAP explanations.
- FastAPI single-transaction endpoint.
- Streamlit single and batch dashboard.
- Docker Compose configuration.
- GitHub Actions linting and selected tests.

## 45.3 Reported but Not Independently Reproduced

- Approximately 2.2 million training transactions.
- Approximately 50 ms inference latency.
- 34 automated tests.
- Public Streamlit deployment availability.

## 45.4 Correct Way to Present Metrics

The model achieved approximately 99.7% recall and 99.3% precision on the saved evaluation of a filtered synthetic PaySim dataset.

The system exposes the trained model through a REST API and provides per-transaction explanations using SHAP.

## 45.5 Incorrect Way to Present Metrics

Avoid claiming:

- Detects 99.7% of all real-world financial fraud.
- Guarantees 99.3% precision in banks.
- Is independently verified as production-ready.
- Supports every financial transaction type.
- Prevents fraudulent transactions before execution.
- Provides calibrated probabilities of actual criminal activity.

The evidence does not establish these claims.

---

# 46. Current Limitations

## 46.1 Synthetic Dataset

PaySim does not necessarily represent the full complexity of actual financial transactions.

## 46.2 Restricted Transaction Types

Only TRANSFER and CASH_OUT are supported.

Other transaction types may also involve fraud in real systems.

## 46.3 Temporal Leakage Risk

The model relies on actual post-transaction balances.

It is therefore not automatically suitable for pre-authorization fraud prevention.

## 46.4 Random Evaluation Split

Random splitting may overestimate performance compared with temporal evaluation.

## 46.5 Full-Dataset Type Selection

Supported transaction types are identified using positive labels before the train-test split.

## 46.6 No Separate Validation Set

The inspected pipeline does not establish a dedicated validation stage for model selection.

## 46.7 Fixed Hyperparameters

The configured XGBoost parameters are not shown to be optimal.

## 46.8 SMOTE Limitations

Synthetic examples may contain unrealistic combinations of financial and categorical features.

## 46.9 Probability Calibration

Predicted probabilities have not been independently calibrated.

## 46.10 Risk Thresholds

The 0.3 and 0.7 boundaries are not demonstrated to be optimized for a particular business objective.

## 46.11 No Authentication

The current API does not implement production access controls.

## 46.12 Limited Observability

There is no established model monitoring, audit trail or structured production logging system.

## 46.13 No Persistent Database

Predictions and analyst investigations are not maintained in an application database.

## 46.14 Inconsistent Validation

FastAPI and Streamlit use different input-validation paths.

Batch validation is less restrictive than API validation.

## 46.15 CI Coverage

Only selected unit-test files are executed in the inspected GitHub Actions workflow.

## 46.16 Container Health Check

The health check uses curl without an explicit installation of curl in the Dockerfile.

## 46.17 Explainability Wording

Some displayed SHAP explanations describe raw model contributions as changes in fraud risk without identifying their output units.

## 46.18 Model Generalization

No independent real-world or temporal holdout evaluation is established.

---

# 47. Future Improvements

## 47.1 Highest Priority — Improve Evaluation Methodology

- Define prediction timing.
- Remove unavailable future features for preventive scoring.
- Use temporal train-validation-test splits.
- Establish a clear dataset preparation protocol.
- Compare alternative imbalance methods.
- Calibrate probabilities.
- Evaluate threshold-specific financial costs.

## 47.2 Shared Validation

Create a common transaction schema used by:

- FastAPI.
- Streamlit single predictions.
- Batch predictions.

```mermaid
flowchart TD
    A[API Input] --> D[Shared Validation]
    B[Dashboard Input] --> D
    C[CSV Input] --> D
    D --> E[Feature Engineering]
    E --> F[Model Inference]
```

## 47.3 Centralized Inference Service

Move the dashboard to a service-based architecture if centralized model governance is required.

```mermaid
flowchart LR
    A[Streamlit or React] --> B[API Gateway]
    C[Enterprise Applications] --> B
    B --> D[Authentication]
    D --> E[Fraud Inference Service]
    E --> F[Versioned Model]
    E --> G[Explanation Service]
    E --> H[(Prediction Audit Database)]
```

## 47.4 Persistent Analyst Workflow

Add:

- Investigation queues.
- Case status tracking.
- Analyst assignments.
- Investigation outcomes.
- Audit history.
- Feedback collection.

## 47.5 Batch Processing Improvements

For large files:

- Limit upload size.
- Validate rows individually.
- Process records in chunks.
- Preserve row identifiers.
- Use asynchronous job execution when appropriate.
- Expose progress.
- Generate downloadable results after processing.

## 47.6 Model Registry

Maintain versioned model artifacts with:

- Training data version.
- Feature schema.
- Hyperparameters.
- Evaluation metrics.
- Approval status.
- Deployment status.

## 47.7 Monitoring

Introduce:

- Model drift monitoring.
- Prediction distribution monitoring.
- Error monitoring.
- Latency dashboards.
- Business outcome tracking.

## 47.8 Improved Explainability

- Clearly label SHAP output units.
- Translate feature names into domain terminology.
- Distinguish fraud-increasing from fraud-decreasing factors.
- Provide global explanation summaries.
- Avoid repeated SHAP calculations.
- Evaluate explanation stability.

## 47.9 Stronger DevOps

- Pin dependencies.
- Execute the entire automated test suite.
- Fix container health checks.
- Test container builds.
- Introduce automated releases with approval.
- Add deployment rollback.

---

# 48. Hypothetical Scalable Architecture

The existing project is a deployed demonstration.

For a larger enterprise transaction-monitoring system, a possible architecture is:

```mermaid
flowchart TB
    A[Financial Transaction Systems]
    A --> B[Event Streaming or Ingestion API]

    B --> C[Transaction Validation]
    C --> D[Feature Generation]

    D --> E[Fraud Inference Service]
    E --> F[Risk Decision Logic]

    F --> G[Low-Risk Processing]
    F --> H[Investigation Queue]

    E --> I[Prediction Audit Storage]
    H --> J[Analyst Dashboard]

    J --> K[Investigation Feedback]
    K --> L[(Labeled Dataset)]

    L --> M[Offline Training Pipeline]
    M --> N[Model Evaluation]
    N --> O[Model Registry]
    O --> E

    E --> P[Monitoring]
    P --> M
```

This is a proposed future system.

Kafka, an event-streaming infrastructure, a model registry and an analyst investigation platform are not implemented in the current repository.

---

# 49. Interview Preparation

## 49.1 Thirty-Second Introduction

FraudLens is an end-to-end explainable financial fraud detection application that I built using Python, XGBoost, SHAP, FastAPI and Streamlit.

I developed a machine learning pipeline that processes synthetic PaySim transactions, generates eight domain-driven features and addresses class imbalance using SMOTE.

The trained model achieved approximately 99.7% recall and 99.3% precision on the saved evaluation.

I exposed predictions through a REST API and built a dashboard that supports individual and batch transaction scoring with SHAP-based explanations.

## 49.2 Technical Introduction

FraudLens consists of separate offline training and online inference pipelines.

During training, I clean the data, remove unwanted identifiers and flags, perform an 80/20 stratified split, engineer transaction features and train an XGBoost classifier using a SMOTE pipeline.

During inference, I transform raw transaction inputs into the exact sixteen-feature schema expected by the model.

The system returns a predicted class, probability-like score, risk level and feature-level explanations generated using SHAP TreeExplainer.

I also implemented a FastAPI service that initializes the model and explainer during startup, along with a Streamlit dashboard supporting vectorized batch scoring.

## 49.3 Fifteen-Minute Walkthrough

| Topic | Time |
|---|---:|
| Problem and motivation | 1 minute |
| Architecture and dataset | 2 minutes |
| Preprocessing and leakage | 1.5 minutes |
| Feature engineering | 2 minutes |
| SMOTE and class imbalance | 1.5 minutes |
| XGBoost | 1.5 minutes |
| Evaluation metrics | 1.5 minutes |
| SHAP explainability | 2 minutes |
| API, dashboard and deployment | 1 minute |
| Limitations and improvements | 1 minute |

## 49.4 Interview Questions and Answers

> [!question]- What problem does FraudLens solve?
> It helps identify potentially fraudulent financial transactions and provides feature-level explanations for individual predictions. The objective is to make model outputs useful for investigation rather than simply return a fraud label.

> [!question]- What dataset did you use?
> I used PaySim, which simulates mobile money transactions. The model focuses on TRANSFER and CASH_OUT transactions. It is important to distinguish this synthetic evaluation from real-world credit card fraud detection.

> [!question]- Why is fraud detection an imbalanced classification problem?
> Fraudulent transactions represent a small proportion of all transactions. Therefore, a classifier could achieve very high accuracy simply by predicting everything as legitimate. I focused on fraud precision, recall and PR-AUC instead.

> [!question]- How did you split the dataset?
> The implementation uses an 80/20 stratified train-test split with random state 42. SMOTE is applied only during training. A stronger deployment-oriented evaluation would also use temporal splits and a separate validation set.

> [!question]- What columns did you remove?
> I removed nameOrig, nameDest and isFlaggedFraud. The account identifiers can encourage memorization, and the existing fraud flag can allow the model to depend on another detection rule rather than independently learn transaction patterns.

> [!question]- What are your eight engineered features?
> Origin balance error, destination balance error, origin zeroed, amount-to-balance ratio, log amount, hour of day, simulation day and an off-hours indicator.

> [!question]- Why do you use balance-error features?
> They explicitly capture the difference between the balance expected from transaction arithmetic and the recorded balance. This may help the model identify inconsistent transaction patterns.

> [!question]- Does a balance discrepancy prove fraud?
> No. It is one potential model signal. Its meaning depends on the underlying financial system, transaction semantics and available context.

> [!question]- What is SMOTE?
> SMOTE generates synthetic minority-class observations by interpolating between existing minority examples and their neighbors. It increases minority representation during training.

> [!question]- What does sampling_strategy=0.5 mean?
> It means the desired minority-class count is half the majority-class count after resampling. It does not mean that half the resulting dataset consists of fraudulent transactions.

> [!question]- Why apply SMOTE after splitting?
> Applying it before splitting could create related synthetic samples across training and test data, causing information leakage. I apply it through the imbalanced-learn pipeline during fitting.

> [!question]- What are SMOTE's disadvantages in your project?
> It can interpolate binary and one-hot encoded features, generating unrealistic transaction combinations. Its nearest-neighbor calculations may also be influenced by different feature scales. I would compare it against class weighting or mixed-data resampling methods.

> [!question]- Why did you choose XGBoost?
> The problem involves structured tabular data with nonlinear relationships and feature interactions. XGBoost combines decision trees through gradient boosting and provides regularization and efficient implementation.

> [!question]- How is XGBoost different from Random Forest?
> Random Forest combines largely independent trees trained using sampling and feature randomness. XGBoost trains trees sequentially to improve the existing ensemble using gradients of the loss function.

> [!question]- What hyperparameters did you use?
> The implementation uses 200 estimators, maximum depth six, learning rate 0.1, scale_pos_weight one, random state 42 and aucpr as the evaluation metric.

> [!question]- Why is scale_pos_weight set to one?
> SMOTE already changes the class representation during training. I did not additionally increase the positive-class loss weight. I would compare this approach with class weighting in a controlled experiment.

> [!question]- Did you perform hyperparameter optimization?
> The inspected training pipeline uses fixed hyperparameters and does not implement a formal tuning search. I would use a validation set or appropriate cross-validation to select parameters more rigorously.

> [!question]- Why is PR-AUC more useful than accuracy?
> PR-AUC examines the precision-recall trade-off across thresholds. Accuracy can be misleading when the majority class dominates the dataset.

> [!question]- What does 99.7% recall mean?
> It means that approximately 99.7% of actual labeled fraud transactions in the saved evaluation were detected. Specifically, the stored confusion matrix contains 1634 detected fraud transactions and five missed fraud transactions.

> [!question]- What does 99.3% precision mean?
> It means that approximately 99.3% of predicted fraud transactions in the saved evaluation were actually labeled fraudulent. The confusion matrix contains 1634 true positives and eleven false positives.

> [!question]- Why are your evaluation scores so high?
> The dataset is synthetic and the model uses strong balance-derived features on a restricted set of transaction types. The results are promising for that setup, but I would not assume they generalize to actual financial transactions.

> [!question]- Explain SHAP in simple words.
> SHAP estimates how each feature contributes to an individual model prediction relative to a baseline. Positive values push the model output upward and negative values push it downward.

> [!question]- Why TreeExplainer?
> My classifier is tree-based. TreeExplainer uses the structure of the trees to compute feature attributions more efficiently than a generic model-agnostic explanation method.

> [!question]- Does a SHAP value of 2 mean fraud probability increased by 200%?
> No. With the current XGBoost TreeExplainer configuration, contributions typically represent raw model margins or log-odds. They must not be interpreted directly as probability percentages.

> [!question]- Does SHAP establish causality?
> No. It explains the model's prediction behavior. It does not establish that a feature caused fraud or that the prediction is factually correct.

> [!question]- How do you prevent training-serving skew?
> Training and inference reuse the same feature engineering functions. The prediction module also inserts missing dummy columns and restores the exact feature order. I would improve this further by saving a complete fitted transformation pipeline.

> [!question]- Why FastAPI?
> I wanted other software applications to access the model through HTTP rather than importing Python code directly. FastAPI provides routing, request validation, response schemas and automatic documentation.

> [!question]- Why load the model during startup?
> Repeatedly loading a serialized model and creating the SHAP explainer for every request would introduce unnecessary overhead. FastAPI lifespan initialization allows those resources to be reused within each process.

> [!question]- Does async def make your model inference asynchronous?
> Not automatically. The XGBoost and SHAP calls are synchronous. I would evaluate thread offloading, synchronous routes or process-based scaling to prevent CPU-heavy operations from blocking request handling.

> [!question]- How does Streamlit communicate with FastAPI?
> In the current implementation, it does not call FastAPI. It imports the same prediction module directly and caches its own model instance. FastAPI independently exposes the same functionality for external clients.

> [!question]- How does batch scoring work?
> The dashboard reads the uploaded CSV into a DataFrame, validates required columns, selects supported transaction types, creates features for the entire batch, performs batch prediction and computes SHAP values. Unsupported rows are marked as skipped.

> [!question]- Can the system prevent fraud before a transaction executes?
> Not directly in its current form. Some model features depend on actual balances after the transaction. For pre-authorization detection, I would redesign the inputs to include only information available before execution.

> [!question]- Is the model's fraud probability calibrated?
> The current implementation returns predict_proba outputs, but I have not established separate probability calibration. Since SMOTE changes the training class distribution, calibration on representative validation data would be important.

> [!question]- How did you test FraudLens?
> The repository reports automated tests covering preprocessing, features and API behavior. The current GitHub Actions workflow specifically runs preprocessing and feature tests along with Ruff linting. I would extend CI to execute the complete suite and model integration checks.

> [!question]- Why did you use Docker?
> Docker provides a controlled runtime environment and packages the required libraries. Docker Compose allows the API and Streamlit dashboard to run as separate services with access to the model artifacts.

> [!question]- Is FraudLens production-ready?
> It is an end-to-end deployed demonstration. Before using it in a financial institution, I would require real-world evaluation, authentication, auditability, probability calibration, monitoring, model governance and stronger operational validation.

> [!question]- What would you improve first?
> I would first establish the exact prediction decision point, eliminate unavailable future features and improve evaluation with temporal splits. Then I would compare imbalance methods, calibrate probabilities and strengthen deployment security and monitoring.

## 49.5 Business Relevance to Financial Technology

FraudLens demonstrates:

- Working with financial transaction data.
- Identifying useful domain features.
- Understanding imbalanced classification.
- Evaluating false-positive and false-negative trade-offs.
- Building explainable model outputs.
- Exposing ML functionality through APIs.
- Creating tools that nontechnical stakeholders can use.

The most transferable lesson is that a machine learning model is only one component of a larger reliable decision-support workflow.

---

# 50. Technical Glossary

| Term | Meaning |
|---|---|
| Supervised Learning | Learning from labeled examples |
| Binary Classification | Predicting one of two classes |
| Class Imbalance | Unequal representation of classes |
| Feature Engineering | Creating useful representations from raw inputs |
| Target Variable | Outcome the model predicts |
| Data Leakage | Using information unavailable during legitimate prediction |
| Stratification | Preserving class proportions during sampling |
| Oversampling | Increasing minority-class representation |
| SMOTE | Synthetic Minority Oversampling Technique |
| One-Hot Encoding | Binary indicator representation of categorical values |
| Decision Tree | Feature-splitting predictive model |
| Ensemble | Combination of multiple models |
| Bagging | Aggregating independently trained models |
| Boosting | Sequentially improving a model ensemble |
| Gradient | First derivative of a function |
| Hessian | Second derivative information |
| XGBoost | Extreme Gradient Boosting |
| Learning Rate | Size of a boosting update |
| Regularization | Penalizing model complexity |
| Overfitting | Learning training-specific patterns that generalize poorly |
| Confusion Matrix | Summary of prediction outcomes |
| Precision | Correctness of positive predictions |
| Recall | Fraction of actual positives detected |
| F1 Score | Harmonic mean of precision and recall |
| ROC-AUC | Area under the ROC curve |
| PR-AUC | Area under the precision-recall curve |
| Threshold | Boundary used to classify scores |
| Calibration | Agreement between predicted scores and observed frequencies |
| SHAP | SHapley Additive exPlanations |
| Shapley Value | Marginal contribution allocation from game theory |
| Log-Odds | Logarithm of probability odds |
| Sigmoid | Function mapping real values into the zero-to-one interval |
| Inference | Applying a trained model to new inputs |
| Model Artifact | Serialized trained model |
| Training-Serving Skew | Inconsistent transformations between training and prediction |
| Data Drift | Change in input feature distributions |
| Concept Drift | Change in relationships between inputs and targets |
| Pydantic | Python data validation library |
| FastAPI | Python HTTP API framework |
| ASGI | Asynchronous Server Gateway Interface |
| Lifespan | Application startup and shutdown management |
| Streamlit | Python interactive application framework |
| Vectorization | Processing arrays without repeated Python-level operations |
| Joblib | Serialization and computation utility |
| pytest | Python testing framework |
| Ruff | Python linting tool |
| Docker | Containerization platform |
| CI | Continuous Integration |
| Model Registry | System for managing versioned model artifacts |

---

# 51. Related Obsidian Notes

## Machine Learning

- [[Supervised Learning]]
- [[Binary Classification]]
- [[Class Imbalance]]
- [[SMOTE]]
- [[Feature Engineering]]
- [[One-Hot Encoding]]
- [[Decision Trees]]
- [[Random Forest]]
- [[Ensemble Learning]]
- [[Gradient Boosting]]
- [[XGBoost]]
- [[Model Regularization]]
- [[Hyperparameter Tuning]]

## Evaluation

- [[Confusion Matrix]]
- [[Precision]]
- [[Recall]]
- [[F1 Score]]
- [[ROC Curve]]
- [[Precision Recall Curve]]
- [[Probability Calibration]]
- [[Data Leakage]]
- [[Stratified Sampling]]
- [[Cross Validation]]
- [[Temporal Validation]]

## Explainability

- [[Explainable AI]]
- [[SHAP]]
- [[Shapley Values]]
- [[Feature Importance]]
- [[Local vs Global Explainability]]
- [[Log Odds]]
- [[Sigmoid Function]]

## Backend Engineering

- [[REST API]]
- [[FastAPI]]
- [[Pydantic]]
- [[HTTP Status Codes]]
- [[ASGI]]
- [[Dependency Injection]]
- [[Concurrency]]
- [[Model Serving]]

## Software Engineering

- [[Separation of Concerns]]
- [[Software Testing]]
- [[Unit Testing]]
- [[Integration Testing]]
- [[Smoke Testing]]
- [[Regression Testing]]
- [[CI CD]]
- [[Docker]]
- [[Docker Compose]]
- [[GitHub Actions]]
- [[Dependency Management]]

## MLOps

- [[Model Serialization]]
- [[Model Versioning]]
- [[Model Monitoring]]
- [[Data Drift]]
- [[Concept Drift]]
- [[Training Serving Skew]]
- [[Model Registry]]

---

# 52. Project Verification Checklist

## Dataset and Evaluation

- [ ] Confirm the exact raw dataset version used for the saved model.
- [ ] Record the original dataset row count.
- [ ] Record the filtered dataset row count.
- [ ] Confirm exact training and test counts.
- [ ] Reconcile the 0.13% original fraud rate with the evaluated subset.
- [ ] Reproduce the saved metrics using the current code.
- [ ] Verify whether baseline models were experimentally compared.
- [ ] Document model-selection reasoning.
- [ ] Evaluate a temporal holdout.
- [ ] Evaluate the effect of post-transaction balance features.

## Feature Engineering

- [ ] Validate balance-error formulas for supported transaction types.
- [ ] Test zero-balance and missing-value behavior.
- [ ] Verify training and inference feature schemas.
- [ ] Evaluate the individual contribution of engineered features.
- [ ] Assess correlated and redundant features.

## Imbalance Handling

- [ ] Compare SMOTE against class weighting.
- [ ] Evaluate sensitivity to feature scales.
- [ ] Check synthetic transaction validity.
- [ ] Evaluate probability calibration.

## API

- [ ] Verify request and response contracts.
- [ ] Add shared transaction validation.
- [ ] Measure concurrent request performance.
- [ ] Sanitize internal exception responses.
- [ ] Introduce authentication for enterprise use.
- [ ] Improve readiness checks.

## Testing and Deployment

- [ ] Inspect all test files.
- [ ] Confirm the reported 34-test count.
- [ ] Execute the full suite.
- [ ] Include API tests in CI.
- [ ] Verify Docker health check.
- [ ] Pin compatible dependency versions.
- [ ] Verify public demo availability.
- [ ] Reproduce the reported 50 ms inference benchmark.

## Documentation

- [ ] Explain the difference between mobile money and credit card data.
- [ ] Identify the exact prediction decision point.
- [ ] Label SHAP output units accurately.
- [ ] Document personal implementation contributions.
- [ ] Distinguish existing features from proposed enterprise functionality.

---

# 53. References

## Project Sources

- [FraudLens Repository](https://github.com/srujankothuri/FraudLens)
- [README](https://github.com/srujankothuri/FraudLens/blob/main/README.md)
- [Preprocessing](https://github.com/srujankothuri/FraudLens/blob/main/src/data/preprocess.py)
- [Feature Engineering](https://github.com/srujankothuri/FraudLens/blob/main/src/features/engineering.py)
- [Model Training](https://github.com/srujankothuri/FraudLens/blob/main/src/models/train.py)
- [Model Prediction](https://github.com/srujankothuri/FraudLens/blob/main/src/models/predict.py)
- [FastAPI Implementation](https://github.com/srujankothuri/FraudLens/blob/main/src/api/app.py)
- [Streamlit Dashboard](https://github.com/srujankothuri/FraudLens/blob/main/streamlit_app/app.py)
- [Saved Metrics](https://github.com/srujankothuri/FraudLens/blob/main/models/metrics.json)
- [Dependencies](https://github.com/srujankothuri/FraudLens/blob/main/requirements.txt)
- [Dockerfile](https://github.com/srujankothuri/FraudLens/blob/main/Dockerfile)
- [Docker Compose](https://github.com/srujankothuri/FraudLens/blob/main/docker-compose.yml)
- [CI Workflow](https://github.com/srujankothuri/FraudLens/blob/main/.github/workflows/ci.yml)
- [Public Demo](https://fraudlens-srujankothuri.streamlit.app/)

## Dataset

- [PaySim Synthetic Financial Dataset](https://www.kaggle.com/datasets/ealaxi/paysim1)

## Technical Documentation

- [XGBoost](https://xgboost.readthedocs.io/)
- [Scikit-learn](https://scikit-learn.org/stable/)
- [Imbalanced-learn](https://imbalanced-learn.org/stable/)
- [SHAP](https://shap.readthedocs.io/)
- [FastAPI](https://fastapi.tiangolo.com/)
- [Pydantic](https://docs.pydantic.dev/)
- [Streamlit](https://docs.streamlit.io/)
- [Pandas](https://pandas.pydata.org/docs/)
- [Docker](https://docs.docker.com/)
- [GitHub Actions](https://docs.github.com/en/actions)
- [pytest](https://docs.pytest.org/)

---

# 54. Final Project Summary

FraudLens demonstrates the full lifecycle of an explainable machine learning application.

```mermaid
flowchart LR
    A[Understand the Problem]
    A --> B[Prepare Data]
    B --> C[Engineer Features]
    C --> D[Train Model]
    D --> E[Evaluate]
    E --> F[Explain]
    F --> G[Serve]
    G --> H[Visualize]
    H --> I[Test and Deploy]
```

Its primary technical strengths are:

- Domain-driven financial feature engineering.
- Handling imbalanced classification.
- Separation of training and inference.
- Model serialization and reuse.
- Local feature explanations using SHAP.
- REST API development.
- Interactive data visualization.
- Vectorized batch processing.
- Automated integration workflow and containerization.

Its primary limitation is that strong evaluation metrics on a synthetic dataset do not automatically translate into real-world fraud detection reliability.

The most important lesson is that building a useful machine learning application requires more than training a classifier.

It requires understanding the problem, validating the data, preventing leakage, evaluating meaningful metrics, explaining decisions, designing reliable software interfaces and establishing the conditions under which the system can safely be used.

