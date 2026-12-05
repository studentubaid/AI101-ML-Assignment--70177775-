# Dataset — Task A1: Breast Cancer Wisconsin (Diagnostic)

- **Source:** UCI Machine Learning Repository (ID 17) / `sklearn.datasets.load_breast_cancer()`
- **URL:** https://archive.ics.uci.edu/dataset/17/breast+cancer+wisconsin+diagnostic
- **Citation:** W. H. Wolberg, W. N. Street, and O. L. Mangasarian, "Breast Cancer Wisconsin (Diagnostic)," UCI Machine Learning Repository, 1995. DOI: `10.24432/C5DW2B`
- **Licence:** CC BY 4.0

## How to Download
No manual download is required when running `A1_notebook.ipynb` via `scikit-learn`:
```python
from sklearn.datasets import load_breast_cancer
data = load_breast_cancer(as_frame=True)
```
Alternatively, download `wdbc.data` and `wdbc.names` from the UCI URL above and place them inside this `data/` folder.
