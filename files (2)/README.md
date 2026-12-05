<p align="center">
  <img src="assets/banner.svg" alt="Mall Customer Segmentation — animated banner" width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.11%2B-CC0000?style=for-the-badge&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/scikit--learn-K--Means%20%7C%20DBSCAN%20%7C%20Ward-CC0000?style=for-the-badge&logo=scikitlearn&logoColor=white" alt="scikit-learn">
  <img src="https://img.shields.io/badge/Jupyter-Notebook-CC0000?style=for-the-badge&logo=jupyter&logoColor=white" alt="Jupyter">
  <img src="https://img.shields.io/badge/Dataset-Kaggle%20(CC0)-CC0000?style=for-the-badge&logo=kaggle&logoColor=white" alt="Kaggle">
</p>

<p align="center">
  <b>Red &amp; White Skill Education · Unsupervised Learning · Practical Report 1 (PR 1)</b><br>
  Who are the mall's customers, and how should the mall treat each group?
</p>

<img src="assets/divider.svg" alt="" width="100%">

## 📑 Contents

[Overview](#-overview) · [Animated walkthrough](#-animated-walkthrough) · [Algorithms](#-the-three-algorithms) · [Results](#-results) · [Business insights](#-business-insights) · [Screenshots](#-screenshots) · [Video](#-video-explanation) · [Repository](#-repository-structure) · [Run it](#-how-to-run) · [Tools](#-tools-used)

## 🎯 Overview

A shopping mall has **200 customers** described by age, gender, annual income and a **spending score** (1–100). There are no labels, so this project uses **unsupervised learning** to let the data reveal its own customer segments.

Three clustering algorithms are applied to the same data and compared side by side:

| Algorithm | Idea in one line |
|---|---|
| **K-Means** | Move *k* centres until every customer sits near its nearest centre |
| **Agglomerative Hierarchical (Ward)** | Start with single customers and keep merging the most similar groups |
| **DBSCAN** | Grow clusters from dense regions and label lonely points as noise |

**Dataset:** [Mall Customer Segmentation Data (Kaggle, CC0)](https://www.kaggle.com/datasets/vjchoudhary7/customer-segmentation-tutorial-in-python) · `Mall_Customers.csv` · 200 rows × 5 columns · no missing values, no duplicates.

**Headline finding:** the customers fall into **5 clear segments** on *Annual Income vs Spending Score*, and all three algorithms recover them (K-Means and Hierarchical agree on 196 of 200 customers).

<img src="assets/divider.svg" alt="" width="100%">

## 🎬 Animated walkthrough

Every animation below is generated from the real dataset (scaled *Annual Income* and *Spending Score*).

### 1 · Choosing k — Elbow and Silhouette

<p align="center">
  <img src="assets/elbow_silhouette_animation.gif" alt="Elbow and silhouette curves being drawn for k = 1 to 10" width="85%">
</p>

The **elbow** (inertia stops dropping fast) and the **silhouette peak** (0.555) both land on **k = 5**.

### 2 · K-Means learning, step by step

<p align="center">
  <img src="assets/kmeans_animation.gif" alt="K-Means centroids moving over seven iterations until they settle on five clusters" width="65%">
</p>

K-Means starts from 5 random centroids, then repeats two moves: **assign** every customer to the nearest centroid, then **move** each centroid to the mean of its customers. It settles after 7 iterations and the inertia drops to ≈ 65.6.

### 3 · Hierarchical clustering — merging down to 5 segments

<p align="center">
  <img src="assets/hierarchical_animation.gif" alt="Ward linkage merging many small clusters into five segments, with a plot of merge distance" width="90%">
</p>

Ward linkage keeps merging the two most similar groups. The right-hand plot shows how *costly* each merge is: going from 5 to 4 clusters needs a big jump in distance, so the **dendrogram is cut at 5 clusters**.

### 4 · DBSCAN — what happens as eps grows

<p align="center">
  <img src="assets/dbscan_animation.gif" alt="DBSCAN clusters and noise points as eps grows from 0.15 to 0.65" width="65%">
</p>

With a tiny `eps` almost everything is noise (black ✕). With a huge `eps` everything merges into one cluster. **eps = 0.4, min_samples = 5** is the sweet spot: 4 clusters and only 15 noise points.

<img src="assets/divider.svg" alt="" width="100%">

## 🧠 The three algorithms

<details>
<summary><b>K-Means</b> — centroid-based</summary>

<br>

Partitions customers into *k* groups by repeatedly assigning each point to its nearest centroid and recomputing the centroids, minimising **inertia** (the within-cluster sum of squares).

- *k* chosen with the **Elbow Method** and the **Silhouette Score** → **k = 5**
- Best on every metric for this dataset, easy to explain, and can assign new customers to a segment
- Needs *k* in advance and assumes roughly round, similar-sized clusters
</details>

<details>
<summary><b>Agglomerative Hierarchical Clustering</b> — connectivity-based (Ward linkage)</summary>

<br>

Starts with every customer as its own cluster and repeatedly merges the pair whose union increases the total within-cluster variance the least (**Ward linkage**).

- The **dendrogram** shows every level of grouping; cutting across its longest vertical gap gives **5 clusters**
- Almost identical to K-Means: only **4 of 200** border customers are assigned differently
- Merges are permanent, so a border customer can stay with the group it joined early
</details>

<details>
<summary><b>DBSCAN</b> — density-based</summary>

<br>

A point with at least `min_samples` neighbours within radius `eps` is a **core point** and grows a cluster. Points that belong to no dense region are labelled **noise**.

- `eps` estimated from the **4-NN distance plot**, then checked with a **grid search** (eps × min_samples)
- Final model: `eps = 0.4`, `min_samples = 5` → **4 clusters + 15 noise points**
- Needs no *k* and flags outliers, but is very sensitive to `eps` and merged three touching segments into one cluster here
</details>

<details>
<summary><b>Why the data is scaled first</b></summary>

<br>

All three algorithms use distances. A feature with a larger range (such as `Annual_Income`, 15–137) would dominate the distance calculations, so `StandardScaler` gives every feature mean 0 and standard deviation 1. This matters most for DBSCAN, which applies a single `eps` radius to every feature.
</details>

<img src="assets/divider.svg" alt="" width="100%">

## 📊 Results

| Algorithm | Clusters | Noise | Silhouette ↑ | Davies-Bouldin ↓ | Calinski-Harabasz ↑ |
|---|:---:|:---:|:---:|:---:|:---:|
| 🏆 **K-Means** | 5 | 0 | **0.5547** | **0.5722** | **248.65** |
| Hierarchical (Ward) | 5 | 0 | 0.5538 | 0.5779 | 244.41 |
| DBSCAN (noise excluded) | 4 | 15 | 0.4781 | 0.5912 | 146.89 |

K-Means scores best on all three metrics and Hierarchical is practically tied. DBSCAN scores lowest because it chained neighbouring segments into one cluster, and these metrics favour compact, round clusters. That says K-Means fits *this* data best, not that DBSCAN is a worse algorithm in general.

<p align="center">
  <img src="assets/segments.svg" alt="Animated bar chart of the five K-Means customer segments and their sizes" width="80%">
</p>

<img src="assets/divider.svg" alt="" width="100%">

## 💼 Business insights

| Segment | Customers | Typical profile | Recommended marketing action |
|---|:---:|---|---|
| 💎 **High Income, High Spenders** | 39 | Age ≈ 33 · 86k$ · score ≈ 82 | **VIP loyalty programme** — early sale access, personal shopper, parking perks |
| 🎯 **High Income, Low Spenders** | 35 | Age ≈ 41 · 88k$ · score ≈ 17 | **Re-engage** — survey them, then personalised offers and premium events (biggest growth opportunity) |
| 🛍️ **Low Income, High Spenders** | 22 | Age ≈ 25 · 26k$ · score ≈ 79 | **Budget-friendly promotions** — student discounts, trend events, flash sales |
| 🏷️ **Low Income, Low Spenders** | 23 | Age ≈ 45 · 26k$ · score ≈ 21 | **Low-cost traffic** — coupons for essentials, free community events |
| 🧺 **Average Income, Average Spenders** | 81 | Age ≈ 43 · 55k$ · score ≈ 50 | **Seasonal and family offers** with a points-based reward scheme to lift spending |

**Recommended algorithm: K-Means.** It has the best metrics, is the easiest to explain to managers, and can place a new customer into a segment by nearest centroid. Hierarchical is best for a management presentation (the dendrogram), and DBSCAN is best when cluster shapes are unknown or outliers must be flagged.

<img src="assets/divider.svg" alt="" width="100%">

## 🖼️ Screenshots

<table>
  <tr>
    <td width="50%"><img src="screenshots/01_histograms_kde.png" alt="Histograms with KDE"><br><sub><b>Fig 1.</b> Distributions of Age, Annual Income and Spending Score with KDE curves</sub></td>
    <td width="50%"><img src="screenshots/02_pairplot.png" alt="Pairplot"><br><sub><b>Fig 2.</b> Pairplot — five visible blobs in Income × Spending</sub></td>
  </tr>
  <tr>
    <td><img src="screenshots/03_correlation_heatmap.png" alt="Correlation heatmap"><br><sub><b>Fig 3.</b> Correlation heatmap — features are only weakly correlated</sub></td>
    <td><img src="screenshots/04_elbow_method.png" alt="Elbow method"><br><sub><b>Fig 4.</b> Elbow Method — the curve bends at k = 5</sub></td>
  </tr>
  <tr>
    <td><img src="screenshots/05_silhouette_scores.png" alt="Silhouette scores"><br><sub><b>Fig 5.</b> Silhouette score peaks at k = 5 (0.555)</sub></td>
    <td><img src="screenshots/06_kmeans_clusters.png" alt="K-Means clusters"><br><sub><b>Fig 6.</b> K-Means clusters with centroids (black X)</sub></td>
  </tr>
  <tr>
    <td><img src="screenshots/07_dendrogram.png" alt="Dendrogram"><br><sub><b>Fig 7.</b> Ward dendrogram with the cut line (5 clusters)</sub></td>
    <td><img src="screenshots/08_hierarchical_clusters.png" alt="Hierarchical clusters"><br><sub><b>Fig 8.</b> Hierarchical clusters on Income vs Spending</sub></td>
  </tr>
  <tr>
    <td><img src="screenshots/09_kmeans_vs_hierarchical.png" alt="K-Means vs Hierarchical"><br><sub><b>Fig 9.</b> K-Means vs Hierarchical — only 4 customers differ</sub></td>
    <td><img src="screenshots/10_knn_distance_plot.png" alt="k-distance plot"><br><sub><b>Fig 10.</b> 4-NN distance plot used to estimate DBSCAN's eps</sub></td>
  </tr>
  <tr>
    <td><img src="screenshots/11_dbscan_clusters.png" alt="DBSCAN clusters"><br><sub><b>Fig 11.</b> DBSCAN clusters — black ✕ marks noise points</sub></td>
    <td><img src="screenshots/12_three_panel_comparison.png" alt="Three-panel comparison"><br><sub><b>Fig 12.</b> Three-panel comparison of all algorithms</sub></td>
  </tr>
</table>

<img src="assets/divider.svg" alt="" width="100%">

## 🎥 Video explanation

▶️ **Watch the walkthrough (face + screen):** `PASTE YOUR GOOGLE DRIVE / YOUTUBE (UNLISTED) LINK HERE`

The video covers why scaling is needed, how to read the Elbow and Silhouette plots, how to read a dendrogram, what `eps` and `min_samples` control, how the three algorithms differ, and what the segments mean for the business.

## 📁 Repository structure

```
├── UL_PR1.ipynb            # Complete notebook — all 7 tasks, runs top to bottom with no errors
├── UL_PR1.html             # HTML export of the executed notebook
├── Mall_Customers.csv      # Dataset (Kaggle, CC0)
├── requirements.txt        # Python dependencies with pinned versions
├── README.md               # This file
├── screenshots/            # Key plots used in this README
└── assets/                 # Animated banner, SVGs and GIFs used in this README
```

## ▶️ How to run

```bash
git clone <your-repo-url>
cd <your-repo-folder>

python -m venv .venv
# Windows:  .venv\Scripts\activate
# macOS/Linux:  source .venv/bin/activate

pip install -r requirements.txt jupyter
jupyter notebook UL_PR1.ipynb      # then: Kernel > Restart & Run All
```

> The notebook reads `Mall_Customers.csv` from the same folder, so run it from the repository root.

## 🛠️ Tools used

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![SciPy](https://img.shields.io/badge/SciPy-8CAAE6?style=flat-square&logo=scipy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557c?style=flat-square)
![seaborn](https://img.shields.io/badge/seaborn-4c72b0?style=flat-square)

## 📦 Requirements

```
pandas==3.0.3
numpy==2.4.6
matplotlib==3.11.0
seaborn==0.13.2
scikit-learn==1.9.0
scipy==1.18.0
```

These are the versions the notebook was run with (`requirements.txt` is generated by the notebook's last section). Older versions generally work too; relax the pins if installation fails on your Python version.

## 👤 Author

**YOUR NAME** · GRID: `YOUR_GRID` · Red &amp; White Skill Education

<p align="center"><sub>Red &amp; White Skill Education · Unsupervised Learning · PR 1</sub></p>
