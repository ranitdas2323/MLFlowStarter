# MLFlowStarter | Machine Learning & MLOps Portfolio

**Building, Tracking, Managing and Understanding Machine Learning Models with MLflow.**

MLFlowStarter is a hands-on Machine Learning and MLOps portfolio showcasing practical implementations of machine learning workflows, experiment tracking, model management, and model inference using Python and MLflow.

This repository is designed to demonstrate practical skills in Machine Learning and MLOps through hands-on projects.

---

## Project 01: Iris Flower Classification with MLflow

**Project Directory:** `1-MLproject/`

### Project Objective

Build a machine learning classification model to predict Iris flower species using Logistic Regression and explore MLflow for experiment tracking, model logging, model registration, and version management.

### Technologies Used

- Python
- Scikit-learn
- MLflow
- Pandas
- NumPy
- Jupyter Notebook
- VS Code

### Key Implementations

**1. Data Preparation**
- Loaded the Iris dataset using Scikit-learn.
- Explored dataset features and target classes.
- Performed train-test splitting.

**2. Model Development**
- Implemented Logistic Regression.
- Trained the classification model.
- Generated predictions using test data.

**3. MLflow Experiment Tracking**
- Configured the MLflow Tracking URI.
- Created and managed MLflow experiments.
- Logged model parameters and evaluation metrics.
- Compared different experiment runs.

**4. Model Logging & Registry**
- Logged the trained Scikit-learn model.
- Generated model signatures using `infer_signature`.
- Registered the model in MLflow Model Registry.
- Explored model versioning and model management.

**5. Model Inference**
- Loaded the logged model using MLflow.
- Loaded the registered model from Model Registry.
- Generated predictions on test data.
- Compared actual and predicted classes.

---

## MLflow Configuration

| Component | Configuration |
|---|---|
| Experiment Name | `MLFLOW Quickstart2` |
| Registered Model | `tracking-quickstart` |
| Model Artifact | `iris_model` |
| Tracking URI | `http://127.0.0.1:5000` |
| MLflow Version | `3.14.0` |
| Python Version | `3.10.20` |

---

## Machine Learning Workflow

```text
       Iris Dataset
            |
            v
      Data Preparation
            |
            v
       Train-Test Split
            |
            v
     Logistic Regression
            |
            v
      Model Evaluation
            |
            v
    MLflow Experiment Tracking
            |
            v
     Parameters & Metrics
            |
            v
        Model Logging
            |
            v
       Model Registry
            |
            v
      Model Versioning
            |
            v
       Model Inference
            |
            v
   Actual vs Predicted Results
```

---

## Repository Structure

```text
MLFlowStarter/
│
├── .gitignore
├── README.md
├── get-started.ipynb
├── requirements.txt
│
└── 1-MLproject/
    └── gettingstarted.ipynb
```

---

## Getting Started

### 1. Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### 2. Navigate to the Repository

```bash
cd MLFlowStarter
```

### 3. Create a Virtual Environment

```bash
python -m venv venv
```

### 4. Activate the Environment

**Windows:**

```bash
venv\Scripts\activate
```

### 5. Install Dependencies

```bash
pip install -r requirements.txt
```

### 6. Start the MLflow Tracking Server

```bash
mlflow server --host 127.0.0.1 --port 5000
```

### 7. Open the Notebook

Open the following notebooks in VS Code or Jupyter Notebook:

- `get-started.ipynb`
- `1-MLproject/gettingstarted.ipynb`

Run the notebook cells to explore the machine learning and MLflow workflow.

---

## Skills Demonstrated

- Python Programming
- Machine Learning
- Classification Algorithms
- Logistic Regression
- Scikit-learn
- MLflow Experiment Tracking
- Parameter and Metric Logging
- Model Signature and Artifact Logging
- Model Registry
- Model Versioning
- Model Inference
- Git and GitHub

---

## Future Learning Roadmap

This portfolio will continue to grow with practical projects exploring:

- Advanced Machine Learning Algorithms
- End-to-End Machine Learning Pipelines
- MLflow Model Deployment
- Model Monitoring
- CI/CD for Machine Learning
- Production-Oriented MLOps Workflows

---

## About Me

**Ranit Das**

Aspiring Machine Learning Engineer | Exploring Machine Learning & MLOps

Passionate about building practical machine learning projects and developing skills in model development, experiment tracking, and MLOps.

**Connect with me:**

- **GitHub:** https://github.com/ranitdas2323
- **LinkedIn:** https://www.linkedin.com/in/ranit-das-2b4142329/

---

## Feedback & Collaboration

I'm continuously learning and improving my skills in Machine Learning and MLOps.

Suggestions, feedback, and collaboration are always welcome!

⭐ If you find this repository useful, consider giving it a star!