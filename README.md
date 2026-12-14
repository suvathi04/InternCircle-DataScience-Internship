# Data Science & AI Internship — InternCircle

This repository contains my completed hands-on projects for the **Data Science & Artificial Intelligence Internship** at **InternCircle** (`IC-2026-1B0960904E8F91BF`).

Each notebook demonstrates end-to-end data science workflows—from exploratory data analysis and visual storytelling to predictive machine learning and interactive web deployment.

---

## Repository Structure & Projects

| # | Project Title | Notebook File | Key Concepts & Libraries |
| :--- | :--- | :--- | :--- |
| **01** | **Exploratory Data Analysis (EDA) on Titanic** | `titanic_eda.ipynb` | Data cleaning, missing value imputation, grouping & aggregation (`Pandas`, `NumPy`) |
| **02** | **Data Visualization with Matplotlib & Seaborn** | `data_visualization.ipynb` | Histograms, box plots, scatter plots, correlation heatmaps (`Matplotlib`, `Seaborn`) |
| **03** | **Customer Churn & Sales Trend Analysis** | `customer_churn_sales_analysis.ipynb` | Monthly revenue trends, churn cohort analysis, feature importance (`Pandas`, `Scikit-Learn`) |
| **04** | **First Machine Learning Classifier** | `ml_classifier.ipynb` | Train/test split, Logistic Regression, Decision Tree, Random Forest, Confusion Matrix (`Scikit-Learn`) |
| **05** | **Interactive ML Web App** | `gradio_ml_webapp.ipynb` | Model serialization with `joblib`, real-time interactive prediction UI (`Gradio`, `Scikit-Learn`) |

---

## Project Highlights

### 1. Exploratory Data Analysis (`titanic_eda.ipynb`)
- Inspected dataset structure, summary statistics, and survival distributions across passenger classes, gender, and age groups.
- Handled missing values and performed multi-feature grouping to uncover key survival drivers.

### 2. Visual Data Storytelling (`data_visualization.ipynb`)
- Created multi-panel visualizations including distribution plots, comparative box plots, and annotated correlation matrices to communicate statistical patterns clearly.

### 3. Customer Churn & Sales Trend Analysis (`customer_churn_sales_analysis.ipynb`)
- Analyzed customer retention vs. churn revenue across contract types and monthly billing tiers.
- Built classification models to identify top churn drivers such as contract duration and support call frequency.

### 4. Supervised Machine Learning Classifier (`ml_classifier.ipynb`)
- Trained and benchmarked **Logistic Regression**, **Decision Tree**, and **Random Forest** classifiers on the Iris dataset using an 80/20 stratified train-test split.
- Evaluated model performance using accuracy scores, precision/recall reports, and confusion matrix heatmaps.

### 5. Interactive ML Web Application (`gradio_ml_webapp.ipynb`)
- Serialized a trained Random Forest model using `joblib` and built an interactive **Gradio** web interface with real-time measurement sliders and class confidence probability outputs.

---

## Tech Stack
- **Language:** Python 3
- **Data Manipulation:** Pandas, NumPy
- **Visualization:** Matplotlib, Seaborn
- **Machine Learning & Deployment:** Scikit-Learn, Joblib, Gradio
- **Environment:** Google Colab & Jupyter Notebook
