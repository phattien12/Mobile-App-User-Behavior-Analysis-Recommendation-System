# 🚀 Mobile App User Behavior Analysis & Recommendation System

<p align="center">
  <b>Data Science • Machine Learning • Recommender System • Causal Inference</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Pandas-blue?style=flat-square">
  <img src="https://img.shields.io/badge/Scikit--Learn-orange?style=flat-square">
  <img src="https://img.shields.io/badge/Graph-Node2Vec-green?style=flat-square">
  <img src="https://img.shields.io/badge/Task-User_Analytics-red?style=flat-square">
</p>

---

## 📌 Overview

This project builds a **comprehensive user analytics & recommendation system** for mobile applications, covering the full pipeline:

### ✨ Core Tasks

* 📊 **Exploratory Data Analysis (EDA)**
* 📉 **Churn Prediction (Random Forest)**
* 👥 **User Segmentation (K-Means + PCA)**
* 📅 **Cohort Analysis (Retention Tracking)**
* 🕸️ **Graph Embeddings (Node2Vec)**
* 🧠 **Topic Modeling (LDA)**
* ⚖️ **Uplift Modeling (Causal ML)**

> ⚡ End-to-end pipeline from **raw data → insights → prediction → recommendation**

---

## ⚙️ Installation

```bash id="inst1"
pip install pandas numpy matplotlib seaborn scikit-learn
pip install joblib networkx node2vec causalml
```

---

## 📂 Dataset

### 📱 Mobile Interaction Data

Files:

* `mobilerec_interactions.csv`
* `mobilerec_final.csv`

### Features:

* `uid` – User ID
* `app_package` – App identifier
* `rating` – User rating
* `review` – User feedback
* `event_date` – Interaction timestamp
* `app_category` – App category

---

## 🧹 Data Preprocessing

### 1️⃣ Chunk Processing

```python id="chunk1"
pd.read_csv(..., chunksize=100000)
```

✔ Handle large-scale data (300k+ rows)
✔ Reduce RAM usage

---

### 2️⃣ Time Processing

✔ Convert timestamp → datetime
✔ Normalize timezone

---

### 3️⃣ Feature Engineering

✔ Recency
✔ Frequency
✔ Active days
✔ Avg events per day

---

## 🧠 Models

### 1️⃣ Churn Prediction (Random Forest)

```python id="rf1"
RandomForestClassifier()
```

✔ Predict 30-day churn probability
✔ Identify high-risk users

---

### 2️⃣ User Segmentation (K-Means + PCA)

```python id="cluster1"
KMeans()
PCA()
```

✔ Reduce dimensionality
✔ Cluster users into behavior groups

Examples:

* High-value users
* At-risk users

---

### 3️⃣ Topic Modeling (LDA)

```python id="lda1"
LatentDirichletAllocation()
```

✔ Extract key topics from reviews
✔ Track topic evolution over time

---

### 4️⃣ Graph Embedding (Node2Vec)

```python id="node1"
Node2Vec(graph)
```

✔ Learn user-app relationships
✔ Enable similarity search

---

### 5️⃣ Uplift Modeling (Causal ML)

```python id="uplift1"
causalml
```

✔ Measure campaign effectiveness
✔ Optimize intervention strategies

---

## 📊 Evaluation

### Metrics

* 📉 **Churn Probability**

  * Threshold: `> 0.7 = high risk`

* 📈 **Retention Rate**

  * Weekly cohort tracking

* ⚖️ **Qini AUC**

  * Uplift model performance

---

## 🎯 Example Pipeline

### 📉 Churn Prediction

```python id="ex1"
predict_churn_proba(100, 5, 15, 20)
```

Output:

```id="out1"
📉 Churn Probability (30 days): 1.50% → Stable user
```

---

### 🔍 App Recommendation

```python id="ex2"
most_similar_apps("com.snapchat.android")
```

✔ Returns similar apps based on user behavior graph

---

## ▶️ How to Run

### ✅ Google Colab / Local

1. Upload `.ipynb` and dataset
2. Load data using chunk processing
3. Train models:

   * Churn
   * Clustering
   * Node2Vec
4. Visualize:

   * Cohort retention
   * Topic evolution

Done ✅

---

## 📁 Project Structure

```id="struct1"
📦 mobile-user-analytics
 ┣ 📜 521H0126.ipynb           # MAIN NOTEBOOK
 ┣ 📜 churn_rf_model.pkl       # Churn model
 ┣ 📜 cluster_artifacts.joblib # PCA + KMeans
 ┗ 📜 README.md
```

---

## 🚀 Use Cases

* 📱 Predict user churn
* 🎯 Personalized marketing campaigns
* 📈 Product analytics & retention tracking
* 🔍 App recommendation system

---

## 💡 Key Highlights

* ✅ End-to-end data pipeline
* ✅ Combines ML + Graph + NLP + Causal ML
* ✅ Handles large-scale data efficiently
* ✅ Real-world business application
* ✅ Multi-model system

---

## 🚀 Future Improvements

* Deploy API (FastAPI)
* Real-time recommendation system
* Deep Learning models (DeepFM, GNN)
* Dashboard (Streamlit / Power BI)

---

<p align="center">
🔥 Full-stack Data Science system for real-world user analytics
</p>

<p align="center">
⭐ Star this repo if you found it useful!
</p>
