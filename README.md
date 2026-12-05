# AI-101 Machine Learning Assignment: Three Data Modalities

| | |
|---|---|
| **Name** | Abdullah |
| **Roll No** | 70177416 |
| **Section** | C |
| **Course** | AI-101 Introduction to Artificial Intelligence, The University of Lahore |
| **Instructor** | Dr. Muhammad Awais |
| **Repository** | https://github.com/AbdullahEmbedded/AI101-ML-Assignment-70177416 |

## Tasks attempted

**Graded tasks (one per pool):** A2 (Pool A), B1 (Pool B), C3 (Pool C)  <!-- CHANGE to your three graded tasks -->

All nine tasks were attempted. The six tasks that are not graded count towards the bonus.

| Pool | Task | Dataset | Notebook | Report |
|---|---|---|---|---|
| A | A1 Breast Cancer Diagnosis | Breast Cancer Wisconsin (Diagnostic) | [A1_notebook.ipynb](A1_Breast_Cancer/A1_notebook.ipynb) | [70177416_A1_Report.pdf](A1_Breast_Cancer/report/70177416_A1_Report.pdf) |
| A | A2 Concrete Strength | UCI Concrete Compressive Strength | [A2_notebook.ipynb](A2_Concrete_Strength/A2_notebook.ipynb) | [70177416_A2_Report.pdf](A2_Concrete_Strength/report/70177416_A2_Report.pdf) |
| A | A3 Dry Bean Varieties | UCI Dry Bean | [A3_notebook.ipynb](A3_Dry_Bean/A3_notebook.ipynb) | [70177416_A3_Report.pdf](A3_Dry_Bean/report/70177416_A3_Report.pdf) |
| B | B1 Fake Job Postings | Real or Fake Job Postings (EMSCAD) | [B1_notebook.ipynb](B1_Fake_Job_Postings/B1_notebook.ipynb) | [70177416_B1_Report.pdf](B1_Fake_Job_Postings/report/70177416_B1_Report.pdf) |
| B | B2 Wine Review Scores | Wine Reviews (WineEnthusiast) | [B2_notebook.ipynb](B2_Wine_Reviews/B2_notebook.ipynb) | [70177416_B2_Report.pdf](B2_Wine_Reviews/report/70177416_B2_Report.pdf) |
| B | B3 Clothing Review Ratings | Women's E-Commerce Clothing Reviews | [B3_notebook.ipynb](B3_Clothing_Reviews/B3_notebook.ipynb) | [70177416_B3_Report.pdf](B3_Clothing_Reviews/report/70177416_B3_Report.pdf) |
| C | C1 English to Urdu Translation | OPUS-100 (en-ur) | [C1_notebook.ipynb](C1_EN_UR_Translation/C1_notebook.ipynb) | [70177416_C1_Report.pdf](C1_EN_UR_Translation/report/70177416_C1_Report.pdf) |
| C | C2 News Summarisation | XSum (BBC) | [C2_notebook.ipynb](C2_News_Summarisation/C2_notebook.ipynb) | [70177416_C2_Report.pdf](C2_News_Summarisation/report/70177416_C2_Report.pdf) |
| C | C3 Image Captioning | Flickr8k | [C3_notebook.ipynb](C3_Image_Captioning/C3_notebook.ipynb) | [70177416_C3_Report.pdf](C3_Image_Captioning/report/70177416_C3_Report.pdf) |

LaTeX sources of the reports are in each task's `report/source/` folder. Figures are in `figures/`.

## How to run

1. Create the environment (Python 3.11):
   ```
   python -m venv venv
   venv\Scripts\activate        # Windows PowerShell
   pip install -r requirements.txt
   ```
   Each task folder also has its own `requirements.txt`.
2. Download the dataset as described in `<task folder>/data/README.md`. Datasets are not stored in the repository.
3. Open the notebook of the task and use Restart & Run All:
   ```
   cd A1_Breast_Cancer
   jupyter notebook A1_notebook.ipynb
   ```
4. Pool C notebooks (C1, C2, C3) were run on a free GPU (Google Colab T4 or Kaggle). The platform, GPU and training time are in each report.

All notebooks use a fixed random seed (42). Every scaler, encoder, vectoriser and vocabulary is fitted on the training split only, and the test set is used once for the final evaluation.

## AI use

Generative AI (Claude, Anthropic) was used and is disclosed for every task in [AI_DISCLOSURE.md](AI_DISCLOSURE.md) and at the end of each report.
