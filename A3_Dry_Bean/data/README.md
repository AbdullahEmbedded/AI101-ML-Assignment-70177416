# Data for A3 (Dry Bean)

The dataset is **not** committed to GitHub.

**Dry Bean Dataset**, UCI Machine Learning Repository, id 602
https://archive.ics.uci.edu/dataset/602/dry+bean+dataset

The notebook downloads it automatically:

```python
from ucimlrepo import fetch_ucirepo
dry_bean = fetch_ucirepo(id=602)
```

If the download fails (no internet or the site is blocked), download the dataset from the link above
and save it as `data/dry_bean.csv` (columns: the 16 features plus a column named `Class`).
The file `Dry_Bean_Dataset.xlsx` from the UCI zip also works if placed in `data/`.

Citation: M. Koklu and I. A. Ozkan, *Multiclass classification of dry beans using computer vision and
machine learning techniques*, Computers and Electronics in Agriculture, 174, 105507, 2020.
