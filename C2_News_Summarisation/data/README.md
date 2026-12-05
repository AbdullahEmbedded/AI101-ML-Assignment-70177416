# Data for C2 (XSum)

The dataset is **not** committed to GitHub.

**XSum (Extreme Summarisation)**, Hugging Face: `EdinburghNLP/xsum`
- Dataset page: https://huggingface.co/datasets/EdinburghNLP/xsum
- Files (parquet): https://huggingface.co/datasets/EdinburghNLP/xsum/tree/main/data
- Original source: https://github.com/EdinburghNLP/XSum
- Paper: Narayan, Cohen, Lapata, "Don't give me the details, just the summary!", EMNLP 2018.

The notebook downloads it automatically with
```python
from datasets import load_dataset
xsum = load_dataset("EdinburghNLP/xsum")
```
and then draws 20,000 train / 1,000 validation / 1,000 test articles with seed 42.

## If the automatic download fails
1. Open the "Files (parquet)" link above and download the files in the `data/` folder of that repo
   (they are named like `train-0000x-of-0000y.parquet`, `validation-....parquet`, `test-....parquet`).
2. Put them in this folder (`C2_XSum_Summarisation/data/`). Keep the names, or rename them to
   `xsum_train.parquet`, `xsum_validation.parquet`, `xsum_test.parquet`. CSV or JSONL files with the
   columns `document` and `summary` also work (`xsum_train.csv`, ...).
3. Run the notebook again. It reads the local files automatically.

On Google Colab, upload the files with the folder icon on the left into `data/`, or mount Google Drive.

## Do not commit
`data/*.parquet`, `data/*.csv` and the `checkpoints/` folder (model files are larger than 50 MB).
Add these lines to `.gitignore`:
```
C2_XSum_Summarisation/data/*.parquet
C2_XSum_Summarisation/data/*.csv
C2_XSum_Summarisation/data/*.jsonl
C2_XSum_Summarisation/checkpoints/
```
