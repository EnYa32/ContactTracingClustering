---
title: ContactTracingClustering
emoji: 🗺️🧠
colorFrom: red
colorTo: red
sdk: docker
app_port: 8501
tags:
- streamlit
pinned: false
short_description: Interactive GPS contact tracing with DBSCAN and Streamlit
license: mit
---

# 📍 GPS Contact Tracing with DBSCAN

## 🧠 Overview
This project demonstrates how **clustering techniques** can be used for **GPS-based contact tracing**.  
A **DBSCAN clustering model** is applied to spatial location data to identify potential contact groups and to classify isolated points as noise.

The application is implemented using **Streamlit** and allows users to upload their own GPS data for interactive exploration.

---

## 🔍 Methodology
- **Task type:** Unsupervised Learning (Clustering)
- **Baseline model:** KMeans (used for comparison)
- **Main model:** DBSCAN
- **Distance metric:** Haversine (GPS-based distance)
- **Noise detection:** Supported (`-1` label)

DBSCAN was selected as the main model because it does not require a predefined number of clusters and can identify noise, which is essential for realistic contact tracing.

---

## 📂 Input Data
The uploaded CSV file must contain the following columns:

latitude
longitude

yaml
Code kopieren

Each row represents a GPS location point.

---

## 🚀 Streamlit Application
The Streamlit app:
- Loads a **pre-configured DBSCAN model**
- Applies the model to uploaded GPS data
- Detects potential contact clusters
- Visualizes clusters and noise points
- Displays cluster distribution and noise ratio

---

## 📊 Output
- Cluster labels (`-1` indicates noise)
- Cluster size distribution
- Proportion of noise points
- Scatter plot of GPS contact clusters

---

## 🛠️ Technologies Used
- Python
- Streamlit
- scikit-learn
- pandas
- numpy
- matplotlib

---

## 📌 Notes
- DBSCAN does not use prediction in the traditional sense.
- Clusters are computed dynamically using fixed, pre-selected parameters.
- The focus is on spatial proximity rather than forcing all points into clusters.

---

## ✅ Conclusion
This project shows that **DBSCAN is well suited for GPS-based contact tracing**, as it identifies meaningful close-contact groups while ignoring isolated locations.  
The Streamlit interface makes the clustering results easy to explore and understand.