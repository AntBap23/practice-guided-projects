# Data Science Practice & Guided Projects

A collection of learning notebooks covering Python, numerical computing, sales analysis, and text classification. The repository records practice work and guided exercises that build the foundations used in my larger analytics and AI projects.

## Notebook guide

| Notebook | Focus |
| --- | --- |
| [DataSciencePrac.ipynb](DataSciencePrac.ipynb) | General data science and Python practice |
| [numpyprac.ipynb](numpyprac.ipynb) | NumPy exercises |
| [SalesDataAnalysis.ipynb](SalesDataAnalysis.ipynb) | Sales data exploration and pandas analysis |
| [PositiveOrNegativeReviewModelPractice.ipynb](PositiveOrNegativeReviewModelPractice.ipynb) | Review sentiment classification using TF-IDF and several classifiers |

The sentiment exercise compares Linear SVM, decision tree, and Naive Bayes models, inspects class-level F1, and explores a small parameter search. It is explicitly a guided practice project.

## Run locally

```bash
git clone https://github.com/AntBap23/practice-guided-projects.git
cd practice-guided-projects
python3 -m venv .venv
source .venv/bin/activate
pip install jupyterlab pandas numpy matplotlib seaborn scikit-learn
jupyter lab
```

Review each notebook's imports and file paths before executing it. Dependencies are not currently pinned in a shared environment file. The sentiment notebook references `Books_small_10000.json`, which is not included; obtain the appropriate source data separately. Some sales input files are available under [practice data sets/](practice%20data%20sets/).

## Scope

These are study artifacts with saved notebook outputs, rather than independently packaged or production-deployed applications. Results reflect the exercises' original data splits and should not be treated as general performance claims.
