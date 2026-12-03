# Olist Data Platform

An end-to-end data platform built on the public Olist e-commerce dataset: ingestion, storage, orchestration, transformation, ML model and API.

> **Status: work in progress.** This repository evolves step by step; the roadmap below shows what is done.

## Goal

Start from raw files (orders, customers, products, payments, reviews) and build the automated pipeline that turns them into clean data, then into a model served through an API. The aim is to reproduce, at a small scale, what a data team does in a company.

Target business question: *which customers are unlikely to place another order?*

## Data

- Source: [Brazilian E-Commerce Public Dataset by Olist (Kaggle)](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)
- The data is not versioned in this repository. To get it: download the archive from Kaggle and place the CSV files in `data/raw/`.

## Planned architecture

```
Raw CSV -> Ingestion (Python, tested) -> PostgreSQL (star schema)
        -> Orchestration (Airflow) -> Transformations (dbt, PySpark)
        -> ML model (scikit-learn, MLflow) -> API (FastAPI) -> CI (GitHub Actions)
```

A more detailed diagram will be added in `docs/`.

## Roadmap

- [x] Git/GitHub repository and project structure
- [ ] Tested ingestion module (Python, pytest)
- [ ] PostgreSQL and star schema
- [ ] Docker / docker-compose
- [ ] Orchestration with Airflow
- [ ] Transformations and data quality tests with dbt
- [ ] Large-scale processing with PySpark
- [ ] ML model and evaluation
- [ ] FastAPI service and MLflow tracking
- [ ] Continuous integration (GitHub Actions)

## Repository structure

```
.
├── README.md
├── requirements.txt
├── data/        # data files (ignored by git)
├── src/         # source code
├── tests/       # automated tests
└── docs/        # diagrams and documentation
```

## Running the project

To be completed as the project progresses. Goal: start everything with a single command.

## Technical choices

To be completed: for each tool, why it was chosen over the alternatives.

