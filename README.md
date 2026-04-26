# 🛍️ Customer Segmentation with K-Means Clustering

> Unsupervised machine learning pipeline for retail customer segmentation — identifying distinct behavioral personas to drive targeted marketing strategy.

---

## Overview

This project applies **K-Means clustering** to a customer dataset with demographic and behavioral features. The pipeline covers the full data science workflow: exploratory analysis, preprocessing, optimal cluster selection, modeling, dimensionality reduction, and actionable business interpretation.

The result is five well-separated customer segments — each with a defined persona and a set of recommended marketing strategies.

---

## Segments Discovered

| Segment | Age | Income | Spend Score | Freq |
|---|---|---|---|---|
| 🏆 High-Value Customers | ~45 | ~$120K | ~85 | ~22/mo |
| 🎯 Young Spenders | ~26 | ~$30K | ~80 | ~18/mo |
| 💼 Potential Loyalists | ~60 | ~$80K | ~20 | ~7/mo |
| ⚠️ At-Risk Customers | ~42 | ~$50K | ~15 | ~3/mo |
| 💸 Budget Conscious | ~28 | ~$28K | ~40 | ~11/mo |

---

## Notebook Contents

| Section | Description |
|---|---|
| **Libraries & Config** | Imports, global visualization style, color palette |
| **Dataset** | 500 synthetic customers across 4 features with injected missing values |
| **EDA** | Distributions, correlation matrix, pairplot |
| **Preprocessing** | Median imputation, StandardScaler, before/after comparison |
| **Optimal K** | Elbow curve + Silhouette score for K = 2–10 |
| **K-Means Model** | K-Means++ with `n_init=30`, silhouette plot |
| **PCA Visualization** | 2D projection, scatter plot, density contours |
| **Cluster Profiles** | Feature heatmap, income vs. spend scatter, boxplots, pie chart |
| **Business Insights** | Segment personas + recommended marketing strategies |

---

## Key Results

```
Algorithm        : K-Means++  (K = 5)
Silhouette Score : 0.6820  ← Excellent (> 0.50 is good)
Inertia (WCSS)   : ~226
Customers        : 500
Features         : Age, Annual_Income, Spending_Score, Purchase_Freq
```

Both the **Elbow Method** and **Silhouette Score** independently confirmed K = 5 as optimal.

---

## Visualizations

The notebook generates **14 professional plots**, including:

- 📊 Feature distribution histograms with KDE
- 🔥 Correlation heatmap
- 📉 Elbow curve (annotated)
- 📊 Silhouette score bar chart
- 🎯 Per-sample silhouette plot
- 🔵 PCA scatter plot with centroids
- 🌀 Cluster density contours
- 🟧 Segment feature heatmap (normalized + raw values)
- 📦 Feature boxplots by segment
- 🥧 Segment distribution pie chart

---

## Tech Stack

```
Python 3.11+
├── scikit-learn   — KMeans, StandardScaler, PCA, silhouette metrics
├── pandas         — data manipulation
├── numpy          — numerical operations
├── matplotlib     — base plotting
└── seaborn        — statistical visualizations
```

---

## Project Structure

```
customer-segmentation-kmeans/
├── notebook/
│   └── customer_segmentation.ipynb   ← Main notebook (fully executed)
├── requirements.txt
├── .gitignore
└── README.md
```

---

## Getting Started

```bash
# Clone the repository
git clone https://github.com/adnanjamali02/customer-segmentation-kmeans.git
cd customer-segmentation-kmeans

# Install dependencies
pip install -r requirements.txt

# Launch Jupyter
jupyter notebook notebook/customer_segmentation.ipynb
```

---

## Author

**Adnan Jamali**  
Chemistry student · Data Science practitioner  
📍 University of Sindh, Jamshoro, Pakistan  
🔗 [GitHub](https://github.com/adnanjamali02) · [LinkedIn](https://linkedin.com/in/adnanjamali02)

---

## License

This project is open source under the [MIT License](LICENSE).
