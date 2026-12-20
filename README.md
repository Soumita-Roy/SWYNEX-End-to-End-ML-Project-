# # Protein Subcellular Localization Prediction (SWYNEX Internship - Task 4)

## Project Overview
This end-to-end machine learning project predicts the cellular localization sites of yeast proteins (such as Cytosolic, Nuclear, Mitochondrial, and Membrane compartments) using 8 amino acid sequence signal scores (including McGeoch's and von Heijne's signal sequence recognition methods).

## Installation & Setup
Ensure Python 3.8+ and the required libraries are installed:

```bash
pip install numpy pandas scikit-learn
```

### How to Run
1. Download `End_to_End_ML_Project.ipynb` from this repository.
2. Open it in **Google Colab** or **Jupyter Notebook**.
3. Run all cells sequentially to fetch the dataset, preprocess features, train the classifier, and predict protein localization.

## Methodology
1. **Data Acquisition:** Loaded the Yeast Protein Localization dataset via OpenML (1,484 protein sequences, 8 sequence-derived biochemical features, 10 cellular compartments).
2. **Preprocessing:** Encoded categorical cellular compartment labels using `LabelEncoder`, split the data into 80% training and 20% testing sets (`random_state=42`), and standardized feature values with `StandardScaler`.
3. **Model Training:** Trained a **Random Forest Classifier** (`n_estimators=150`) to classify multi-compartment localization patterns.
4. **Evaluation:** Assessed model performance using accuracy score and per-compartment precision, recall, and F1-scores.
5. **Inference:** Executed prediction on an unseen protein feature profile (`MIT` predicted vs. `MIT` actual).

## Results
- **Test Accuracy:** 62.63% across 10 distinct subcellular compartments
- **Key Takeaway:** Signal peptide and amino acid composition scores enable automated multi-class prediction of protein sorting pathways inside eukaryotic cells.
