# B2 data: Wine Reviews (WineEnthusiast)

Source: https://www.kaggle.com/datasets/zynicide/wine-reviews
File needed: `winemag-data-130k-v2.csv` (about 130,000 rows). Do NOT commit it to GitHub (it is larger than 50 MB).

## Option 1: manual download (simplest)
1. Log in to Kaggle, open the dataset page above and click Download.
2. Unzip and put `winemag-data-130k-v2.csv` in this `data\` folder.

## Option 2: automatic download from the notebook
Log in to the Kaggle API once (`kaggle auth login`, or save your token in `C:\Users\<you>\.kaggle\`), `pip install kaggle`, then run the notebook. If the CSV is missing it downloads it.

## Option 3: Kaggle CLI
```
kaggle datasets download -d zynicide/wine-reviews --unzip -p data
```
