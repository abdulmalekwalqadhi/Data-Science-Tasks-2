Data Science & Analytics Advanced Internship

This repository contains my submissions for the **DevelopersHub Corporation** Data Science
& Analytics Advanced Internship. I completed **3 of the 5** advanced tasks, chosen to cover
the full breadth of a data science skill set:

| # | Task | Folder | Skills Demonstrated |
|---|------|--------|---------------------|
| **1** | Term Deposit Subscription Prediction | `task1_term_deposit/` | Classification, feature encoding, model evaluation (Confusion Matrix / F1 / ROC), **Explainable AI with SHAP** |
| **2** | Customer Segmentation | `task2_customer_segmentation/` | Unsupervised learning (K-Means), dimensionality reduction (PCA, t-SNE), marketing strategy |
| **5** | Interactive Business Dashboard | `task5_streamlit_dashboard/` | Streamlit BI dashboard, data storytelling, interactive KPIs |

Together these span **supervised learning, unsupervised learning, and business
intelligence / deployment** — a complete, well-rounded portfolio.

---

## Repository Structure

```
.
├── README.md                          <- you are here
├── Term_Deposit_Prediction.ipynb
├── Customer_Segmentation.ipynb
└── StreamLite_Dashboard/
    ├── app.py
    ├── Global_Superstore2.csv
    └── requirements.txt
```

---

## Libraries Required

Install everything for all three tasks in one go:

```bash
pip install pandas numpy scikit-learn matplotlib seaborn shap xgboost streamlit plotly jupyter
```

Per-task breakdown (each folder also has its own `requirements.txt`):

| Task | Libraries |
|------|-----------|
| Task 1 | `pandas`, `numpy`, `scikit-learn`, `matplotlib`, `seaborn`, `shap`, `xgboost`, `jupyter` |
| Task 2 | `pandas`, `numpy`, `scikit-learn`, `matplotlib`, `seaborn`, `jupyter` |
| Task 5 | `streamlit`, `pandas`, `plotly` |

---

## Datasets

Schema-accurate sample datasets are included so everything runs out of the box. To use the
official data, download from the links below, **keep the same filename**, and re-run.

| Task | Dataset | Download |
|------|---------|----------|
| Task 1 | Bank Marketing (`bank-additional-full.csv`) | https://archive.ics.uci.edu/dataset/222/bank+marketing |
| Task 2 | Mall Customers (`Mall_Customers.csv`) | https://www.kaggle.com/datasets/vjchoudhary7/customer-segmentation-tutorial-in-python |
| Task 5 | Global Superstore (`Global_Superstore2.csv`) | https://www.kaggle.com/datasets/apoorvaappz/global-super-store-dataset |

> **Note (Task 2):** some versions of the Mall Customers file name the gender column
> `Genre` and others use `Gender`. The notebook handles both automatically.

---

## How to Run

### Tasks 1 & 2 (Jupyter Notebooks)

**Locally:**
```bash
cd task1_term_deposit            # or task2_customer_segmentation
pip install -r requirements.txt
jupyter notebook                 # then open the .ipynb and Run All
```

**In Google Colab (easiest):**
1. Open https://colab.research.google.com then Upload the `.ipynb`.
2. Upload the matching `.csv` using the file panel on the left (folder icon), OR run:
   ```python
   from google.colab import files
   files.upload()   # then pick the CSV
   ```
3. Task 1 needs SHAP, which isn't preinstalled on Colab — add this as the first cell:
   ```python
   !pip install shap -q
   ```
4. Runtime then Run all.

---

### Task 5 — Streamlit Dashboard

A Streamlit app is a web app, so it is launched with `streamlit run` (it cannot run inside
a notebook cell). There are three ways to run it.

#### Option A — Run locally (recommended, simplest)
```bash
cd task5_streamlit_dashboard
pip install -r requirements.txt
streamlit run app.py
```
Your browser opens automatically at **http://localhost:8501**. Use the sidebar filters
(Region, Category, Sub-Category) to explore the KPIs and charts.

#### Option B — Run in Google Colab (via LocalTunnel)
Colab can't serve a web app directly, so we expose it with **localtunnel**. Paste these
into Colab cells in order:

**Cell 1 — install + upload files**
```python
!pip install streamlit plotly -q
!npm install -g localtunnel
from google.colab import files
files.upload()   # upload BOTH app.py and Global_Superstore2.csv
```

**Cell 2 — get the tunnel password (your public IP)**
```python
!curl https://loca.lt/mytunnelpassword
```
Copy the IP it prints — you'll paste it on the tunnel page in the next step.

**Cell 3 — launch the app**
```python
!streamlit run app.py &>/content/logs.txt & npx localtunnel --port 8501
```
Click the `https://....loca.lt` link it prints, paste the IP from Cell 2 into the
**Tunnel Password** box, and your dashboard appears.

> The Colab/localtunnel URL is **temporary** — it only works while the notebook is running.
> For a permanent link, deploy on Streamlit Community Cloud (below).

#### Option C — Deploy free on Streamlit Community Cloud (best for your CV)
1. Push this repo to GitHub (see below).
2. Go to https://share.streamlit.io then New app, and point it at
   `task5_streamlit_dashboard/app.py`.
3. You get a permanent public URL — add it to your CV and LinkedIn.

---

## Submitting (per the internship instructions)

1. **Create a GitHub repo** with a clear name, e.g. `developershub-data-science-internship`.
2. **Push everything** (keep this folder structure):
   ```bash
   git init
   git add .
   git commit -m "DevelopersHub Data Science Internship - Tasks 1, 2, 5"
   git branch -M main
   git remote add origin https://github.com/<your-username>/developershub-data-science-internship.git
   git push -u origin main
   ```
3. **Submit on Google Classroom** by sharing the GitHub repo link.
4. **Optional:** post the project (and live dashboard URL) on LinkedIn for visibility.

### Submission checklist (all satisfied)
- [x] Jupyter Notebooks with problem statement, dataset loading, cleaning, EDA, modeling/eval, visualizations, conclusions (Tasks 1 & 2)
- [x] Streamlit app deliverable for the dashboard task (Task 5)
- [x] Well-structured, commented code
- [x] GitHub repository with clear name and README (this file)
- [x] README covers task objective, approach, and results for each task

---

## Task Summaries

### Task 1 — Term Deposit Subscription Prediction
Predict whether a bank customer subscribes to a term deposit after a marketing campaign.
One-hot encodes all categorical features, trains Logistic Regression and Random Forest
(class-balanced), evaluates with Confusion Matrix / F1 / ROC-AUC, and uses **SHAP** to
explain global importance plus 5 individual predictions. Key drivers: call duration,
previous-campaign success, interest rate, and contact type.

### Task 2 — Customer Segmentation
Segments mall customers by age, income, and spending score using **K-Means** (k=5 chosen
via elbow + silhouette), then visualizes the clusters with **PCA** and **t-SNE**. Each
segment (VIP, Cautious, Young Spenders, Budget, Standard) gets a tailored marketing strategy.

### Task 5 — Interactive Business Dashboard
A **Streamlit** dashboard over the Global Superstore data with sidebar filters (Region,
Category, cascading Sub-Category), headline KPIs (Total Sales, Total Profit, Margin, Orders),
charts (sales by region, profit by category, monthly trend, sub-category scatter), and a
**Top 5 Customers by Sales** view.
