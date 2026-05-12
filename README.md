# GHG Emissions Analysis

A data mining project where we analyzed real-world CO2 and greenhouse gas emissions data. We used the Our World in Data (OWID) dataset and went through the full pipeline — from cleaning the data all the way to building a machine learning classifier.

---

## What we did

- Cleaned and preprocessed the dataset (handled missing values, normalization, feature selection)
- Explored the data visually — emission trends by country, year, and source
- Computed distance and similarity metrics (Euclidean, Manhattan, cosine)
- Analyzed feature relationships using a covariance matrix
- Trained a Decision Tree classifier to predict emission categories
- Evaluated the model with accuracy score, confusion matrix, and classification report

---

## Research Report

We also reviewed 10 published research papers on climate and emissions. A few interesting things we found:

- Cities hold 45% of the global population but produce only 21% of total GHG emissions
- Parts of the Amazon have already flipped from absorbing carbon to emitting it
- At current emission rates, we have roughly 7 years before crossing the 1.5°C threshold
- COVID lockdowns caused a 7% drop in global emissions in 2020 — but they bounced straight back to normal
- A BiLSTM deep learning model was able to predict traffic CO2 emissions with 93.78% accuracy

The full report is included as a PDF.

---

## Files

```
├── 25merged_analysis_FINALLL.ipynb   # main notebook
├── Paper_report_project.pdf          # research paper review
└── README.md
```

---

## How to run

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
jupyter notebook 25merged_analysis_FINALLL.ipynb
```

---

## Team

Malak Elhawary, Nada Elsawy, Mohanned Elsawy, Mohammed Tariq, Fredy George
