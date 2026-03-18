````markdown
# Kubeflow Pipelines — MLOps Demo Project

## Overview

This repository demonstrates how **Kubeflow Pipelines (KFP)** can be used to orchestrate machine learning workflows. It highlights how ML tasks such as data loading, model training, and evaluation can be structured as **reusable, containerized components** and executed in a consistent and reproducible way.

Pipelines can be executed locally for development or deployed on a Kubernetes-based Kubeflow environment for production.

---

## What’s Included

### Hello World Pipeline
A minimal pipeline to validate your KFP setup. It includes a single component that takes a name as input and returns a greeting. This is useful for understanding the pipeline structure and execution flow.

### Iris ML Pipeline
A complete machine learning workflow:
- **Load Data** — Loads the Iris dataset and prepares features and labels  
- **Train Model** — Splits the dataset, trains a Random Forest model, and outputs accuracy  

All pipelines are written using the **KFP v2 DSL** and compiled into **YAML** files for execution on KFP-compatible platforms.

---

## Project Structure

```bash
kubeflow/
├── README.md                 # Project documentation
├── hello_world_pipeline.py   # Hello World pipeline (Python DSL)
├── hello_world_pipeline.yaml # Compiled Hello pipeline (YAML)
├── iris_pipeline.py          # Iris ML pipeline (Python DSL)
├── iris_pipeline.yaml        # Compiled Iris pipeline (YAML)
└── .kfp/                     # Optional virtual environment
````

---

## Prerequisites

* Python 3.8+
* Kubeflow Pipelines SDK:

```bash
pip install kfp
```

(Tested with `kfp==2.9.0`)

* For cluster usage:

  * Kubernetes cluster with Kubeflow Pipelines installed
  * `kubectl` and credentials configured

---

## Usage

### Install Dependencies

```bash
pip install kfp
```

(Optional virtual environment)

```bash
source .kfp/bin/activate
```

---

### Compile Pipelines (Python → YAML)

**Hello World Pipeline**

```bash
python hello_world_pipeline.py
```

Generates:

```
hello_world_pipeline.yaml
```

**Iris ML Pipeline**

```bash
python iris_pipeline.py
```

Generates:

```
iris_pipeline.yaml
```

---

### Run Pipelines

#### Option 1 — Kubeflow UI

1. Open the Kubeflow Pipelines UI
2. Upload the pipeline YAML file
3. Create a run and provide parameters
4. Start execution

---

#### Option 2 — CLI

```bash
kfp run create \
  --pipeline-file iris_pipeline.yaml \
  --experiment-name "Default" \
  --run-name "iris-run-1"
```

---

#### Option 3 — Python SDK

Use the KFP client to submit pipeline runs programmatically once connected to your KFP endpoint.

---

## Kubeflow Pipelines in MLOps

### Workflow Orchestration

Kubeflow Pipelines allows you to define ML workflows as a sequence of steps (components) connected in a pipeline. Each step runs independently in its own container.

---

### Reproducibility

* Pipelines are version-controlled as code and YAML
* Dependencies are explicitly defined
* Runs can be reproduced with the same configuration

---

### Reusability

Components such as data loading and training can be reused across multiple pipelines, reducing duplication and improving consistency.

---

### Separation of Concerns

* Data engineers → data components
* ML engineers → training logic
* DevOps → infrastructure

KFP manages execution, scheduling, and retries.

---

### Integration

Kubeflow Pipelines integrates with:

* Kubernetes for execution
* Storage systems for artifacts
* Model registries and deployment tools

---

### Scalability

Each pipeline step runs as a Kubernetes workload, enabling:

* Resource allocation per step
* Parallel execution
* Scalable experimentation

---

## Summary

| MLOps Area      | Benefit                           |
| --------------- | --------------------------------- |
| Orchestration   | Pipeline-based workflow execution |
| Reproducibility | Versioned and repeatable runs     |
| Reusability     | Modular components                |
| Isolation       | Containerized steps               |
| Scalability     | Kubernetes-powered execution      |
| Tracking        | Experiment and run tracking       |
| Integration     | Works with broader ML ecosystem   |

---
```
