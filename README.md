# Big Data & PySpark Portfolio

Public portfolio of distributed data-processing and machine-learning work by
[Luis Francisco Venegas Villanueva](https://www.linkedin.com/in/luis-francisco-venegas-villanueva).
The notebooks use PySpark and Spark MLlib to move from data ingestion and feature
engineering through model evaluation, visualization, and interpretation.

## Portfolio highlights

- Distributed data preparation and reproducible Spark pipelines
- Supervised and unsupervised learning with Spark MLlib
- Stratified sampling and leakage-safe feature engineering
- Model comparison using metrics suited to imbalanced classification
- Visualization and interpretation of large-scale model results
- Reusable local, cloud, and synthetic-data execution paths

## Notebooks

| Notebook | Focus |
| --- | --- |
| [01 · Supervised learning](notebooks/01_supervised_learning_pyspark.ipynb) | Configurable classification/regression workflow, sampling, preprocessing, and evaluation |
| [02 · Unsupervised learning](notebooks/02_unsupervised_learning_pyspark.ipynb) | K-Means, Gaussian mixtures, PCA, and cluster interpretation |
| [03 · Model evaluation](notebooks/03_model_evaluation_nyc_taxi.ipynb) | Imbalanced classification and model comparison using NYC taxi trips |
| [04 · Big Data visualization](notebooks/04_big_data_visualization.ipynb) | Communicating supervised and clustering results with reproducible figures |
| [05 · End-to-end NYC taxi project](notebooks/05_end_to_end_nyc_taxi_project.ipynb) | Ingestion-to-evaluation Spark pipeline for predicting taxi tipping behavior |
| [06 · MLlib capability review](notebooks/06_mllib_capability_review.ipynb) | Broad review of Spark ML pipelines using the Breast Cancer Wisconsin dataset |

## Run locally

The notebooks target Python 3 and require a Java runtime compatible with PySpark.

```bash
python -m venv .venv
# Windows: .venv\Scripts\activate
# macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
jupyter lab
```

On Windows, if Spark cannot locate the Python worker, point both Spark variables
to the active interpreter before starting Jupyter:

```powershell
$pythonExe = (Get-Command python).Source
$env:PYSPARK_PYTHON = $pythonExe
$env:PYSPARK_DRIVER_PYTHON = $pythonExe
```

Large source datasets are intentionally not committed. The NYC taxi notebooks can
download the public Kaggle dataset when configured for cloud mode. The breast
cancer notebooks expect `data/breast_cancer_wisconsin_public.csv`, or a path
provided through the `BIGDATA_BREAST_CANCER_CSV` environment variable. Selected
notebooks include a synthetic fallback so the workflow can be inspected without
private or local data.

## Public-edition policy

These notebooks were curated from individual and collaborative academic work.
Public editions remove student identifiers, local filesystem paths, generated
outputs, and course-delivery details. Collaborative notebooks are labeled as such;
publication here does not imply sole authorship of the original team deliverable.
AI-assisted tools were used for code review and editorial support. The author
remains responsible for the analysis and interpretation.
