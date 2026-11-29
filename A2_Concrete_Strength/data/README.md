# A2 data: Concrete Compressive Strength

Source: UCI Machine Learning Repository, dataset id 165
https://archive.ics.uci.edu/dataset/165/concrete+compressive+strength

The notebook downloads it automatically:

    from ucimlrepo import fetch_ucirepo
    concrete = fetch_ucirepo(id=165)

If the download fails, download the CSV manually, save it as `data/concrete.csv`
(8 input columns in the UCI order, then the strength column last). The notebook
reads this file as a fallback. Do not commit the dataset to GitHub.
