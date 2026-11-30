# C1 data: OPUS-100 English-Urdu

Source: Hugging Face, `Helsinki-NLP/opus-100`, config `en-ur`
https://huggingface.co/datasets/Helsinki-NLP/opus-100

The notebook downloads it automatically (needs internet):

    from datasets import load_dataset
    en_ur = load_dataset("Helsinki-NLP/opus-100", "en-ur")

About 750k training pairs, 2,000 validation pairs and 2,000 test pairs. A cleaned
subset of 80,000 training pairs is used.

Manual download (offline fallback): open the `en-ur` folder on the dataset page, download the
train, validation and test Parquet files, and save them in this folder as
`train.parquet`, `validation.parquet` and `test.parquet`. The notebook reads them
if the automatic download fails.

Pretrained model for comparison: https://huggingface.co/Helsinki-NLP/opus-mt-en-ur

Do not commit the dataset or model checkpoints to GitHub.
