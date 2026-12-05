# C3 data: Flickr8k

Source: Kaggle, `adityajn105/flickr8k`
https://www.kaggle.com/datasets/adityajn105/flickr8k

8,091 images, 5 captions each (40,455 captions).

## Where the notebook looks
It needs an image folder and a captions file in one of these places:

    data/flickr8k/Images/            data/flickr8k/captions.txt
    /kaggle/input/flickr8k/Images/   /kaggle/input/flickr8k/captions.txt
    /content/flickr8k/Images/        /content/flickr8k/captions.txt

## Option 1: Kaggle notebook (easiest)
Create a Kaggle notebook, click "Add Input", search `adityajn105/flickr8k`, add it, and
switch the accelerator to GPU. No download is needed.

## Option 2: manual download
Open the Kaggle page, click Download, unzip, and place the `Images` folder and `captions.txt`
in `data/flickr8k/`.

## Option 3: Kaggle API
Create an API token (Kaggle account settings), save `kaggle.json` in `~/.kaggle/`, then run:

    kaggle datasets download -d adityajn105/flickr8k --unzip -p data/flickr8k

Do not commit the images or model checkpoints to GitHub.
