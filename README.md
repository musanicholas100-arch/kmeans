# K-Means Clustering of Dense Network Topology with Energy Analysis

## Project Overview

This project applies **K-Means Clustering** to a dense synthetic network consisting of **600 interconnected nodes**. Each node has spatial coordinates (X, Y) and a hidden energy value, simulating real-world systems such as wireless sensor networks and IoT environments.

The goal is to analyze how K-Means groups nodes based on position and to investigate how these clusters relate to energy distribution within a complex network structure.

---

## Objectives

- Apply K-Means clustering using `scikit-learn`
- Analyse a dense network topology (600+ nodes)
- Interpret clustering results using data-driven reasoning
- Visualize networks using:
  - 2D graph layouts
  - 3D energy scatter plots
  - Smooth interpolated energy surfaces
- Investigate energy distribution across clusters
- Understand limitations of K-Means clustering

---

## Key Concepts Demonstrated

- Distance-based clustering (K-Means)
- Graph theory using NetworkX
- Stochastic block model networks
- Data visualization in 2D and 3D
- Energy distribution analysis
- Limitations of unsupervised learning algorithms

---

## Requirements

Make sure you have the following Python libraries installed:

```bash
pip install numpy pandas matplotlib networkx scikit-learn scipy

##How to Run the Project

1. Clone the repository:
git clone https://github.com/musanicholas100-arch/kmeans.git

2.Navigate into the project folder:
cd kmeans

3.Run the script:
python kmeans.py

##The model allows experimentation by modifying:
k = 7   # original value
change to k = 3



