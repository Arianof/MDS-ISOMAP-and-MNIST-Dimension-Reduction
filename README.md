# Multidimensional Scaling & Dimension Reduction

This repository contains two analytical projects focused on classical and modern dimensionality reduction methods. The first part explores **MDS** and **Isomap** applied to geographical distance data, while the second part applies **PCA** and **t-SNE** to the MNIST dataset and evaluates embedding quality using trustworthiness and divergence metrics.

---

## **Part 1 — MDS & Isomap on Iranian Cities**

This section examines how cities in Iran can be embedded into a 2-dimensional space based on their pairwise distances.

### **Overview**

* A provided file containing the pairwise distances between Iranian cities (`distances.csv`) is used.
* **Isomap** is implemented from scratch to compute a low-dimensional representation.
* **Isomap using Scikit-Learn** is applied for comparison.
* After obtaining the 2D embeddings, the resulting coordinates are analyzed and plotted.
* The recovered map is compared visually with the actual geographic positions to assess the quality of the embedding.

---

## **Part 2 — Dimension Reduction on MNIST**

This section applies dimensionality reduction algorithms to the MNIST handwritten digits dataset and evaluates how effectively each method preserves structure.

### **Overview**

* The MNIST dataset (28×28 grayscale images) is reshaped and preprocessed for use in reduction methods.
* **PCA** and **t-SNE** are applied using Scikit-Learn to project the data into 2 dimensions.
* A **trustworthiness** metric is computed to assess how well local neighborhoods are preserved after reduction.
* PCA and t-SNE results are compared both visually and quantitatively.
* The effect of **t-SNE perplexity** on performance is analyzed:

  * Investigating how varying the perplexity parameter influences the embedding.
  * Examining the **KL divergence** of the t-SNE optimization process.

This part demonstrates the behavior of linear vs. nonlinear dimension reduction methods and highlights the sensitivity of t-SNE to hyperparameters.

