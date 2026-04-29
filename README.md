# Crime & Temperature Analysis — Tucson, AZ (2020–2025)

Exploratory analysis and ML modeling of Tucson Police arrest data against daily temperature records. Predicts high-crime days using Logistic Regression and SVM trained on temperature and season features.

---

## Run in Google Colab (easiest)

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/coolostricted/crime-temperature-analysis/blob/master/CSC380_Final_Project.ipynb)

1. Click the badge above.
2. In Colab, open the **Files** panel (folder icon on the left sidebar) and upload both CSVs from this repo:
   - `Tucson_Police_Arrests.csv`
   - `TucsonTempData20202025.csv`
3. In **cell 1**, delete the Drive mount block and replace it with nothing:
   ```python
   # Delete this entire block:
   from google.colab import drive
   drive.mount('/content/drive')
   ```
4. In **cell 2**, update the two file paths:
   ```python
   # Change from:
   temp_df = pd.read_csv('/content/drive/MyDrive/CSC380FinalProject/TucsonTempData20202025.csv')
   db = pd.read_csv('/content/drive/MyDrive/CSC380FinalProject/Tucson_Police_Arrests.csv', low_memory=False)

   # To:
   temp_df = pd.read_csv('TucsonTempData20202025.csv')
   db = pd.read_csv('Tucson_Police_Arrests.csv', low_memory=False)
   ```
5. Click **Runtime > Run all**.

---

## Run Locally

```bash
git clone https://github.com/coolostricted/crime-temperature-analysis.git
cd crime-temperature-analysis
pip install pandas numpy matplotlib scikit-learn jupyter
jupyter notebook CSC380_Final_Project.ipynb
```

Make the same path changes from steps 3–4 above, then run all cells.

---

## Files

| File | Description |
|------|-------------|
| `CSC380_Final_Project.ipynb` | Main notebook — all analysis and models |
| `Tucson_Police_Arrests.csv` | Tucson PD arrest records, 2020–2025 |
| `TucsonTempData20202025.csv` | NOAA daily temperature data for Tucson |
| `CSC 380 Final Project.pdf` | Final written report |
