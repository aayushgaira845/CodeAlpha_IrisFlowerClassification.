# Iris Flower Classification — CodeAlpha

## Objective
Predict an Iris flower species from sepal and petal measurements.

## Dataset
The project uses the Iris dataset bundled with scikit-learn (150 observations, three species).

## Workflow
1. Load and inspect the data.
2. Check missing values and summary statistics.
3. Visualize feature relationships.
4. Split into training and test sets (80/20).
5. Train a Random Forest classifier.
6. Evaluate with accuracy, classification report and confusion matrix.

## Run locally
```bash
python -m pip install -r requirements.txt
jupyter notebook Iris_Flower_Classification.ipynb
```

## Verified result
The notebook was executed successfully using an 80/20 stratified train-test split and a Random Forest classifier (`n_estimators=100`, `random_state=42`). Test accuracy: **90% (27/30)**. The sample measurement was predicted as **setosa**.

## Tools

## Tools
Python, pandas, Matplotlib, Seaborn, scikit-learn and Jupyter Notebook.
