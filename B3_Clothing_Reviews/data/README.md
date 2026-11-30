# B3 data: Women's E-Commerce Clothing Reviews

Source: https://www.kaggle.com/datasets/nicapotato/womens-ecommerce-clothing-reviews
File needed: `Womens Clothing E-Commerce Reviews.csv` (23,486 rows). Do NOT commit the data to GitHub.

## Option 1: manual download (simplest)
1. Log in to Kaggle, open the dataset page above and click Download.
2. Unzip and put `Womens Clothing E-Commerce Reviews.csv` in this `data\` folder.

## Option 2: automatic download from the notebook
Log in to the Kaggle API once (`kaggle auth login`, or save your token in `C:\Users\<you>\.kaggle\`), `pip install kaggle`, then run the notebook. If the CSV is missing it downloads it.

## Option 3: Kaggle CLI
```
kaggle datasets download -d nicapotato/womens-ecommerce-clothing-reviews --unzip -p data
```
