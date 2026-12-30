# Vertex AI Training Component

One Kubeflow Pipelines component for Vertex AI. It reads a table from BigQuery, trains a classifier and stops if the quality is too low.

> **Status:** study project. It does not come from client work, and it has no production results.

**[MLOps platform](https://jhondados.github.io/portfolio/demos/mlops-platform-gcp/)**

The demo runs in the browser. It is a separate implementation in the portfolio repository, with its own method and limits.

## What is in the repository

- `platform/pipeline.py`: a training step with cross-validation. It continues only if the average AUC is above 0.85.

## Known limits

- It is one component, not a complete pipeline or platform.
- There is no model registry, deployment, drift detection or automatic retraining.
- It was never used with models in production.
- The folder is named `platform`, like a module of the Python standard library. Rename it before importing the code.
- There are no automated tests.

## License

[MIT](LICENSE)

---

Jhon Martinez · [LinkedIn](https://www.linkedin.com/in/jhon-e-martinez/) · [Portfolio](https://jhondados.github.io/portfolio/)
