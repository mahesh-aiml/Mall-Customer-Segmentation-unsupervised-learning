<div align="center">

<img src="banner.svg" alt="Mall Customer Segmentation" width="100%"/>

<br/>

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-ML-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=for-the-badge&logo=jupyter&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)

**Who are your customers — and how should you market to each of them?**
<br/>
An end-to-end **unsupervised learning** project that groups 200 mall shoppers into 5 actionable segments.

👨‍💻 **Author: Mahesh Lohar**

[📓 Notebook](Mall_Customer_Segmentation.ipynb) · [📂 Dataset](Mall_Customers.csv) · [🚀 Quick Start](#-quick-start) · [🎥 Video](#-video-explanation) · [💡 Insights](#-business-insights)

</div>

---

## 📌 Table of Contents

- [Overview](#-overview)
- [Video Explanation](#-video-explanation)
- [Pipeline](#-pipeline)
- [Dataset](#-dataset)
- [Exploratory Data Analysis](#-exploratory-data-analysis)
- [Choosing k](#-choosing-k)
- [K-Means in Action](#-k-means-in-action)
- [The 5 Segments](#-the-5-segments)
- [Algorithm Comparison](#-algorithm-comparison)
- [Business Insights](#-business-insights)
- [Quick Start](#-quick-start)
- [Project Structure](#-project-structure)
- [Author](#-author)

---

## 🎯 Overview

A mall wants to stop marketing to "everyone". This project uses **clustering** on customer income and spending behaviour to discover natural groups, then turns each group into a concrete marketing action.

| | |
|---|---|
| **Goal** | Segment customers without labels |
| **Algorithms** | K-Means · Agglomerative (Ward) · DBSCAN |
| **Features used** | Annual Income, Spending Score (scaled) |
| **Result** | 5 segments · Silhouette = **0.555** |

## 🎥 Video Explanation

<div align="center">

<!--
  VIDEO LINK OPTION
  Jab video ready ho jaye:
  1. Neeche wali "Coming Soon" line delete karo
  2. Uske neeche wali line se comment ke start aur end ke tags hata do
  3. VIDEO_LINK ki jagah apna YouTube / Drive link paste karo
-->

![Video Coming Soon](https://img.shields.io/badge/▶_Video_Explanation-Coming_Soon-lightgrey?style=for-the-badge&logo=youtube&logoColor=white)

<!-- [![Watch the video](https://img.shields.io/badge/▶_Watch_Video_Explanation-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](VIDEO_LINK) -->

*Full walkthrough of the project, code and results.*

</div>

## 🔄 Pipeline

<div align="center">
<img src="pipeline.svg" alt="Project pipeline" width="100%"/>
</div>

## 📊 Dataset

[`Mall_Customers.csv`](Mall_Customers.csv) — **200 customers, 0 missing values, 0 duplicates.**

| Column | Description |
|---|---|
| `CustomerID` | Unique ID (dropped before modelling) |
| `Gender` | Female (112) / Male (88), label-encoded |
| `Age` | 18 – 70 years (mean 38.9) |
| `Annual Income (k$)` | 15 – 137 (mean 60.6) |
| `Spending Score (1-100)` | Mall-assigned score (mean 50.2) |

## 🔍 Exploratory Data Analysis

- **Age** and **Income** are slightly right-skewed; **Spending Score** spans the full 1–99 range.
- Correlations are weak. The strongest is **Age vs Spending Score (≈ −0.33)**; Gender is uncorrelated with everything.
- Income and Spending Score are uncorrelated, so they carry *independent* information: how much people **can** spend vs how much they **do** spend.
- In the pairplot, **Income vs Spending Score shows 5 clear blobs**, and no other pair does. That is why these two features are used for clustering.

## 📐 Choosing k

<div align="center">
<img src="model_selection.svg" alt="Elbow method and silhouette score" width="100%"/>
</div>

The elbow could be read as k = 4, but the **silhouette score peaks at k = 5 (0.555)** versus 0.494 for k = 4, which settles it. The dendrogram of the hierarchical model agrees: cutting the longest gap (≈ 4.4 → 9.5) crosses 5 branches.

## 🎬 K-Means in Action

Watch the algorithm start from random centroids, assign points, and move the centroids until it converges.

<div align="center">
<img src="kmeans_animation.gif" alt="K-Means convergence animation" width="70%"/>
</div>

## 🧩 The 5 Segments

<div align="center">
<img src="clusters.svg" alt="Animated customer segments scatter plot" width="100%"/>
</div>

| Segment | Customers | Avg Age | Avg Income (k$) | Avg Spending |
|---|:---:|:---:|:---:|:---:|
| 🟦 **Everyday Shoppers** | 81 | 42.7 | 55.3 | 49.5 |
| 🟨 **VIP Spenders** | 39 | 32.7 | 86.5 | 82.1 |
| 🟩 **Trend Seekers** | 22 | 25.3 | 25.7 | 79.4 |
| 🟥 **Careful Earners** | 35 | 41.1 | 88.2 | 17.1 |
| 🟪 **Budget Savers** | 23 | 45.2 | 26.3 | 20.9 |

## ⚖️ Algorithm Comparison

<div align="center">
<img src="metrics.svg" alt="Algorithm comparison metrics" width="100%"/>
</div>

| Algorithm | Clusters | Silhouette ↑ | Davies-Bouldin ↓ | Calinski-Harabasz ↑ |
|---|:---:|:---:|:---:|:---:|
| **K-Means** ⭐ | 5 | **0.5547** | **0.5722** | **248.65** |
| Hierarchical (Ward) | 5 | 0.5538 | 0.5779 | 244.41 |
| DBSCAN (noise removed) | 4 | 0.4781 | 0.5912 | 146.89 |

- **K-Means wins on all three metrics**; Hierarchical is practically tied (only 4 of 200 customers are assigned differently).
- **DBSCAN** scores lowest because it merges neighbouring segments (4 clusters + 15 noise points), and these metrics favour compact, round clusters. That does not make it a worse algorithm in general, only a poorer fit for *this* data.

## 💡 Business Insights

| Segment | Marketing action |
|---|---|
| 🟨 **VIP Spenders** (39) — high income, high spending | VIP loyalty programme: early sale access, personal shopper, parking perks. |
| 🟥 **Careful Earners** (35) — high income, low spending | Survey them, then send personalised offers and premium events. **The biggest growth opportunity.** |
| 🟩 **Trend Seekers** (22) — low income, high spending | Budget-friendly promotions, student discounts and trend events. |
| 🟪 **Budget Savers** (23) — low income, low spending | Low-cost traffic: coupons for essentials and free community events. |
| 🟦 **Everyday Shoppers** (81) — average / average | Seasonal and family offers with a points-based reward scheme to lift spending. |

**Recommended algorithm: K-Means.** Best metrics, easy to explain to managers, and new customers can be assigned to a segment by nearest centroid. Use **Hierarchical** for management presentations (dendrogram) and **DBSCAN** when cluster shapes are unknown or outliers must be flagged.

## 🚀 Quick Start

```bash
# 1. Clone
git clone https://github.com/<your-username>/mall-customer-segmentation.git
cd mall-customer-segmentation

# 2. Install
pip install -r requirements.txt

# 3. Run
jupyter notebook Mall_Customer_Segmentation.ipynb
```

> ⚠️ The notebook currently reads the CSV from a local Windows path. Change the `pd.read_csv(...)` line to `pd.read_csv("Mall_Customers.csv")` before running.

## 📁 Project Structure

```text
mall-customer-segmentation/
├── 📂 assets/                       # Animated SVGs & GIF used in this README
├── 📊 Mall_Customers.csv
├── 📓 Mall_Customer_Segmentation.ipynb
├── 📄 requirements.txt
└── 📄 README.md
```

## 🛠️ Tech Stack

`Python` · `Pandas` · `NumPy` · `Matplotlib` · `Seaborn` · `scikit-learn` · `SciPy`

## 👨‍💻 Author

<div align="center">

**Mahesh Lohar**

<!-- [![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/YOUR_USERNAME) -->

</div>

---

<div align="center">

Made with ❤️ by **Mahesh Lohar**

⭐ **If you found this useful, give the repo a star!** ⭐

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=12,20,24&height=100&section=footer" width="100%"/>

</div>
