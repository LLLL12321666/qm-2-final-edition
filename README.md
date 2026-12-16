# BASC0005 Quantitative Methods 2 - Workshop Notebooks

My completed workshop notebooks for BASC0005 (2026/27). Each notebook contains the workshop exercises, my answers to the Assessed Question, and the saved outputs.

Course materials: [BASC0005 website](https://oballinger.github.io/BASC0005/) and [oballinger/BASC0005](https://github.com/oballinger/BASC0005).

| Week | Topic | Notebook |
|---|---|---|
| W01 | Python Recap | [W01_Python_Recap.ipynb](W01_Python_Recap.ipynb) |
| W02 | Pandas | [W02_Pandas.ipynb](W02_Pandas.ipynb) |
| W03 | Spatial Data | [W03_Spatial_Data.ipynb](W03_Spatial_Data.ipynb) |
| W04 | Natural Language Processing | [W04_Natural_Language_Processing.ipynb](W04_Natural_Language_Processing.ipynb) |
| W05 | Distributions and Basic Statistics | [W05_Distributions_and_Basic_Statistics.ipynb](W05_Distributions_and_Basic_Statistics.ipynb) |
| W06 | Hypothesis Testing | [W06_Hypothesis_Testing.ipynb](W06_Hypothesis_Testing.ipynb) |
| W07 | Linear Regression | [W07_Linear_Regression.ipynb](W07_Linear_Regression.ipynb) |
| W08 | Causal Inference | [W08_Causal_Inference.ipynb](W08_Causal_Inference.ipynb) |
| W09 | Embeddings | [W09_Embeddings.ipynb](W09_Embeddings.ipynb) |
| W10 | Supervised Learning | [W09_Supervised_Learning.ipynb](W09_Supervised_Learning.ipynb) |
| W10 | Clustering | [W10_Clustering.ipynb](W10_Clustering.ipynb) |

The Supervised Learning file keeps the course filename (`W09. Supervised Learning`), but it is taught in Week 10.

## Notes

- Some assessed data files contain deliberate errors (for example swapped columns or inconsistent labels). Each Assessed Question cell shows the check that found the problem and the correction used.
- W09 Embeddings, Exercise 2 needs personal photos. These comparisons are run only in Colab and no personal photos are stored in this repository.
- Optional and Extension cells are not all completed.

## Running locally

```
python -m venv .venv
.venv\Scripts\python.exe -m pip install -r requirements.txt
.venv\Scripts\python.exe -m spacy download en_core_web_sm
```
