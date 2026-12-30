# Term deposit prediction, customer segmentation and sales dashboard

Three projects from my DevelopersHub Corporation data science internship.

## Term deposit prediction

`Term_Deposit_Prediction.ipynb` predicts whether a bank customer subscribes to a term deposit, using 41,176 records from the UCI Bank Marketing dataset. Only about 11% of customers subscribed, so the models are compared on F1 and ROC-AUC rather than accuracy.

| Model | F1 | ROC-AUC |
|---|---|---|
| Logistic regression | 0.60 | 0.940 |
| Random forest | 0.63 | 0.947 |

SHAP values explain the overall model and five individual predictions. Call duration is a strong driver, but it is only known after a call ends, so a model used to choose whom to call should leave it out.

## Customer segmentation

`Customer_Segmentation.ipynb` groups mall customers by age, income and spending score. It uses K-Means with five clusters, and shows them with PCA and t-SNE.

## Sales dashboard

`StreamLite_Dashboard.zip` contains a Streamlit dashboard with region, category and date filters.

## Run the notebooks

```bash
pip install pandas numpy scikit-learn matplotlib seaborn shap xgboost jupyter
jupyter notebook
```

Datasets: [Bank Marketing](https://archive.ics.uci.edu/dataset/222/bank+marketing) · [Mall Customers](https://www.kaggle.com/datasets/vjchoudhary7/customer-segmentation-tutorial-in-python) · [Global Superstore](https://www.kaggle.com/datasets/apoorvaappz/global-super-store-dataset)
