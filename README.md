# Student Mental Health Analysis

## Project overview
This project explores student mental-health questionnaire data and builds an interpretable, uncertainty-aware prediction workflow. The notebook combines demographic information with questionnaire responses, cleans and prepares the data, calculates psychometric scores, performs exploratory data analysis, and evaluates machine-learning and Interval Type-2 fuzzy-model approaches.

The questionnaire datasets used in the notebook are:
- GAD-7 — anxiety
- ISI — insomnia
- PHQ-9 — depressive-symptom screening
- PSS-14 — perceived stress

## Workflow
1. Load and merge the demographic and questionnaire CSV files using `export_id`.
2. Clean the data and handle missing values.
3. Calculate questionnaire scores and categories.
4. Perform exploratory data analysis and visualize patterns.
5. Train and compare machine-learning models.
6. Build an Interval Type-2 fuzzy inference workflow, including a Karnik–Mendel type-reduction step.
7. Evaluate predictions using classification and regression metrics, including accuracy, precision, recall, F1-score, MAE, RMSE, and prediction coverage.

## Repository files
- `Student_Mental_Health_Analysis.ipynb` — main analysis notebook.
- `requirements.txt` — Python dependencies.
- `.gitignore` — excludes common temporary files and local datasets.

## Dataset setup
The notebook expects these CSV files in the same directory as the notebook:
- `demographic.csv`
- `gad7.csv`
- `isi.csv`
- `phq9.csv`
- `pss.csv`

**Important privacy note:** Mental-health questionnaire responses and demographic records can be highly sensitive. Do not publish raw, identifiable, or row-level participant data to a public GitHub repository. Only use data you are authorized to share. If you cannot share the original data, keep it locally and add a small synthetic/sample dataset or explain how authorized users can obtain the data.

## Run the project
1. Install Python 3.10 or later.
2. Clone/download this repository.
3. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

4. Put the five authorized CSV files in the project directory.
5. Open the notebook:

   ```bash
   jupyter notebook Student_Mental_Health_Analysis.ipynb
   ```

6. Run the notebook cells from top to bottom.

## Limitations and responsible use
This is an academic/research project, not a clinical diagnostic tool. Questionnaire scores and model predictions must not be used as a substitute for assessment by a qualified mental-health professional. Model performance depends on the quality, representativeness, and authorization of the underlying data.
