# EasyVisa

EasyVisa is a data science project exploring visa application outcomes (`Certified` or `Denied`) from employee and employer attributes. The project includes exploratory analysis, preprocessing, and baseline classification models.

## Project files

- `AI&DS_Week8_Project2_Full_Code_Notebook_EasyVisa.ipynb` — analysis and modeling workflow.
- `EasyVisa.csv` — dataset used by the notebook.

## Workflow

- Explore data quality and univariate, bivariate, and multivariate patterns.
- Convert wages to annual units using assumed factors: Hour × 2,080, Week × 52, Month × 12, and Year unchanged. The original source reports are unavailable, so this conversion is provisional; suspicious values are flagged for review rather than assumed to be errors.
- Split the data into stratified training and test sets, one-hot encode categorical features, and Z-normalize numerical features for Logistic Regression. Decision Tree and Random Forest use unscaled numerical features.
- Compare Logistic Regression, Decision Tree, and Random Forest using accuracy, class-specific precision/recall/F1, macro-F1, and confusion matrices.

## Run the notebook

Install the required packages and launch Jupyter from the project directory:

```bash
python -m pip install pandas numpy matplotlib seaborn scikit-learn jupyter
jupyter notebook
```

Open the notebook and run its cells in order. It reads `EasyVisa.csv` from the project directory.

## Limitations

Wage conversion relies on the recorded unit labels and standard annualization assumptions; it has not been verified against original reports. Findings are descriptive, and model comparisons are for learning rather than validated operational decisions.
