# B1 data: Real or Fake Job Postings (EMSCAD)

Source: https://www.kaggle.com/datasets/shivamb/real-or-fake-fake-jobposting-prediction
File needed: `fake_job_postings.csv` (17,880 rows, 18 columns). Do NOT commit it to GitHub.

## Option 1: manual download (simplest)
1. Log in to Kaggle, open the dataset page above and click Download.
2. Unzip and put `fake_job_postings.csv` in this `data\` folder.

## Option 2: automatic download from the notebook
1. Kaggle -> Settings -> API -> Create New Token. This downloads `kaggle.json`.
2. Put it in `C:\Users\<you>\.kaggle\kaggle.json`.
3. `pip install kaggle`, then run the notebook. If `data\fake_job_postings.csv` is missing it downloads it.

## Option 3: Kaggle CLI
```
kaggle datasets download -d shivamb/real-or-fake-fake-jobposting-prediction --unzip -p data
```
