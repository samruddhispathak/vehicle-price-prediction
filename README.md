<div align="center">

[![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)]()
[![SPSS](https://img.shields.io/badge/IBM%20SPSS-Modeler-052FAD?style=for-the-badge&logo=ibm&logoColor=white)]()
[![Excel](https://img.shields.io/badge/Microsoft%20Excel-217346?style=for-the-badge&logo=microsoft-excel&logoColor=white)]()
[![Status](https://img.shields.io/badge/Status-Completed-A855F7?style=for-the-badge)]()

</div>

---

## 📌 Project Overview

This project develops and compares **5 predictive models** to estimate used vehicle selling prices using historical data. The study treats vehicle price prediction as a **supervised regression problem**, evaluating model performance using Mean Absolute Error (MAE) and generalisation ability.

> 🎯 **Goal:** Identify the best-performing model for accurate vehicle price estimation to support buyers, sellers, and dealerships in making data-driven pricing decisions.

---

## 📂 Dataset

| Detail | Info |
|--------|------|
| Total Records | 2,230 vehicles |
| Train / Test Split | 80% / 20% |
| Target Variable | Vehicle Price |
| Key Predictors | Mileage, Estimated Mileage, Weight, Engine Size, Number of Owners, Cylinders, Manufacturing Year, Credit History Flag, Colour, Vehicle Model |

---

## 🔍 Project Structure

### 1. Introduction & Problem Statement
- Price estimation challenges in the automotive market
- Supervised regression framework setup
- Business case for dealerships and online platforms

### 2. Stakeholder Analysis
- Buyers, sellers, dealerships and online platforms
- Business implications of pricing errors

### 3. Dataset Description & EDA
- Numerical and categorical variable analysis
- Scatter plots: Price vs Year, Price vs Model
- Missing value treatment (median/mode imputation)
- Outlier retention — high-usage/premium vehicles preserved

### 4. Methodology
- 80/20 train-test split for generalisation testing
- MAE as primary evaluation metric
- Training vs testing gap analysis to detect overfitting

### 5. Models Compared

| Model | Training MAE | Testing MAE | Notes |
|-------|-------------|------------|-------|
| Linear Regression (Default) | 1,940 | 1,834 | Baseline — struggles with non-linearity |
| Linear Regression (Stepwise) | 1,943 | 1,835 | Auto-selects significant predictors |
| **C&R Tree (Depth 15, No Prune)** ✅ | **1,351** | **1,383** | **Best model — lowest test MAE** |
| C&R Tree (Default) | 1,382 | 1,415 | Good but not optimal |
| Random Trees (5000 nodes) | 1,490 | 1,684 | Some overfitting observed |
| Neural Network (2 hidden layers) | 1,484 | 1,491 | Decent but unstable |
| KNN (k=10) | 1,800 | 1,709 | Sensitive to noise |

### 6. Final Model — C&R Tree (Max Depth 15, No Pruning)
- **Test MAE: 1,383** — lowest across all models
- Linear Correlation: **0.974** on test data
- Small train-test gap → strong generalisation
- Captures non-linear and interaction effects between variables

### 7. Error Cost Analysis
- Pricing too low = immediate revenue loss
- Pricing too high = slower sales (correctable)
- Decision tree minimises large prediction errors → supports real-world pricing

---

## 🏆 Key Findings

- Vehicle price is **non-linear** — tree-based models significantly outperform linear regression
- **Manufacturing year** and **mileage** are the strongest predictors of price
- Random Forest showed overfitting — higher training accuracy but weaker generalisation
- Neural Network competitive but required careful tuning to avoid instability
- The C&R Tree's hierarchical splits effectively capture **conditional pricing behaviour** (e.g. price varies by model type AND mileage level together)

---

## 🛠️ Tools & Techniques

`Python` · `IBM SPSS Modeler` · `Excel` · `Linear Regression` · `Decision Tree (C&R)` · `Random Forest` · `Neural Network` · `KNN` · `MAE` · `Train-Test Split` · `Overfitting Detection`

---

## 👩‍💻 Author

**Samruddhi Pathak**
MSc Business Analytics · Aston University, Birmingham

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0077B5?style=flat&logo=linkedin)](https://www.linkedin.com/in/samruddhi-pathak-0412s)
[![GitHub](https://img.shields.io/badge/GitHub-Follow-181717?style=flat&logo=github)](https://github.com/samruddhispathak)

<div align="center">
<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,11,20&height=100&section=footer&animation=twinkling" width="100%"/>
</div>
