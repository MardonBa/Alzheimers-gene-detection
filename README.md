# Alzheimer's Gene Detection

This project performs **gene expression analysis** to identify genes that are differentially expressed in individuals with Alzheimer's disease compared to healthy controls. Using single-cell RNA sequencing (scRNA-seq) data, it applies clustering and statistical analysis techniques to highlight key genetic markers that may play a role in Alzheimer's pathology.

---

## 🧠 Overview

The notebook explores gene expression patterns in neuronal cell populations to detect potential biomarkers for Alzheimer's disease.  
By comparing clusters of healthy and affected individuals, the analysis identifies genes with the most significant differences in expression levels.

A presentation baed on this project can be found here: https://docs.google.com/presentation/d/1QQA53TNse5Zj5LnLgpLwAFMxvzn_2e0J2vLEmdZmahs/edit?usp=sharing

Key findings include:
- **RPL24P4** as highly expressed in the cluster of **healthy individuals**
- **SNORD116 family genes** as highly expressed in the cluster of **Alzheimer’s patients**

These results may contribute to understanding molecular mechanisms underlying Alzheimer’s progression and support future therapeutic research.

---

## ⚙️ Tools & Libraries

- **Python 3**
- **Pandas** — data manipulation and preprocessing  
- **Scanpy** — single-cell RNA sequencing analysis  
- **Matplotlib** — visualization of gene expression and clustering results  
- **Seaborn** — statistical data visualization  

---

## 📊 Methods

1. **Data Preprocessing:**  
   Cleaning and normalization of scRNA-seq data using `scanpy` workflows.

2. **Dimensionality Reduction & Clustering:**  
   Techniques such as PCA, UMAP, and clustering (KMeans, Louvain, Leiden, Linkage) were applied to identify meaningful subpopulations.

3. **Differential Expression Analysis:**  
   Statistical tests were conducted to identify genes differentially expressed between clusters.

4. **Visualization:**  
   Cluster maps and t-test results were used to visualize most differentially expressed genes and how and where they are expresssed.

---

## 📈 Results

- Identification of genes significantly associated with Alzheimer’s pathology.  
- Visualization of gene expression trends across cell clusters.  
- Highlighted candidate biomarkers for further validation.

---

## 🚀 Getting Started

1. Clone the repository  
   ```bash
   git clone https://github.com/your-username/alzheimers-gene-detection.git
   cd alzheimers-gene-detection
   pip install pandas scanpy matplotlib seaborn
   jupyter notebook "Alzheimer's_Gene_Detection.ipynb"
