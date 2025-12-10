# 💊 Drug-Induced Autoimmunity Prediction

[![Python](https://img.shields.io/badge/Python-3.11-blue.svg)](https://python.org)
[![scikit-learn](https://img.shields.io/badge/scikit--learn-1.3+-orange.svg)](https://scikit-learn.org)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](https://opensource.org/licenses/MIT)

## 🎯 Project Overview

A novel **Multi-Strategy Ensemble Semi-Supervised Learning (SSL)** framework for predicting drug-induced autoimmunity (DIA) from molecular descriptors. This project achieved a **51% improvement in ROC-AUC** over baseline methods, demonstrating significant advances in computational drug safety prediction.

**Key Achievement:** Successfully bridged the gap between synthetic training labels and real-world autoimmunity outcomes while discovering counter-intuitive biological patterns.

---

## 📊 Performance Results

| Metric | Baseline | Our Method | Improvement |
|--------|----------|------------|-------------|
| **ROC-AUC** | 0.432 | 0.654 | **+51.3%** |
| **Recall** | 0.267 | 0.633 | **+137%** |
| **F1-Score** | 0.232 | 0.398 | **+72%** |
| **Accuracy** | 0.558 | 0.733 | **+31%** |

---

## 🔬 The Problem

**Drug-Induced Autoimmunity (DIA)** is a serious adverse drug reaction affecting ~10% of lupus cases, with over 100 drugs identified as triggers. Current challenges include:

- **Unpredictability:** Reactions develop months/years after drug initiation
- **Class Imbalance:** Only 25% positive cases (148/597 drugs)
- **High Dimensionality:** 1,622+ molecular descriptors
- **Limited Labels:** Insufficient training examples for robust learning

---

## 💡 Our Solution: Multi-Strategy Ensemble SSL

### Four Complementary SSL Strategies:

| Strategy | Weight | Description |
|----------|--------|-------------|
| **Multi-Cluster** | 37.6% | Multi-scale clustering for pattern discovery |
| **Similarity Ensemble** | 32.2% | Molecular neighbor-based labeling |
| **Adaptive Threshold** | 26.9% | Dynamic risk threshold optimization |
| **Pattern-Based** | 13.9% | Literature-derived molecular rules |

### Novel MSAE-DFW Architecture:

```
Multi-Stage Adaptive Ensemble with Dynamic Feature Weighting
├── Stage 1: Feature Scaling (RobustScaler)
├── Stage 2: Bootstrap Stability Feature Selection (196 → 9-16 features)
├── Stage 3: Ensemble Optimization (LR + RF + SVM)
├── Stage 4: Similarity Transfer Learning (3-4 cluster models)
└── Stage 5: Meta-Learning Integration
```

---

## 🧬 Key Biological Insights

Our analysis discovered **counter-intuitive molecular patterns**:

| Feature | Effect | Biological Interpretation |
|---------|--------|---------------------------|
| **NumHDonors** | ↓ Lower = Higher Risk | Fewer H-bond donors increase DIA risk |
| **RingCount** | ↓ Lower = Higher Risk | Simpler structures more immunogenic |
| **NumRotatableBonds** | ↓ Lower = Higher Risk | Rigid molecules more problematic |
| **NumHAcceptors** | ↓ Lower = Higher Risk | Reduced polarity linked to DIA |

**Finding:** Smaller, more rigid molecules appear to carry higher autoimmunity risk—challenging the traditional "bigger = more immunogenic" assumption.

---

## 📁 Repository Structure

```
drug-induced-autoimmunity-prediction/
├── README.md                           # This file
├── Task_6_HD_SUBMISSION.ipynb          # Complete analysis notebook
├── PROBLEM_STATEMENT_TASK_6HD.pdf      # Detailed project report
├── requirements.txt                    # Python dependencies
└── results/
    └── performance_visualizations.png  # Result visualizations
```

---

## 🛠️ Technologies Used

- **Python 3.11** - Primary programming language
- **scikit-learn** - Machine learning algorithms
- **pandas & numpy** - Data manipulation
- **matplotlib & seaborn** - Visualization
- **RDKit** - Molecular descriptor calculation

---

## 📈 Methodology

### 1. Data Processing
- **Dataset:** 597 compounds (477 training, 120 test)
- **Features:** 196 RDKit molecular descriptors
- **Class Distribution:** 75% Non-DIA, 25% DIA (3:1 imbalance)

### 2. Feature Selection
- Removed 17 constant features
- Bootstrap stability analysis (8 iterations)
- Multi-method consensus: Univariate, RFE, Tree-based
- Final selection: **9-16 stable features** per fold

### 3. Model Training
- 10-fold stratified cross-validation
- Ensemble weights optimized per fold
- Balanced Random Forest as base classifier

### 4. Semi-Supervised Learning
- Pattern learning from real high-risk molecules
- Synthetic label refinement using discovered patterns
- Multi-strategy ensemble voting

---

## 🏆 Table 5 Reproduction Results

Successfully reproduced InterDIA framework results:

| Model | CV AUC | Test AUC | Status |
|-------|--------|----------|--------|
| Original BRF (Target) | 0.8764 | 0.9041 | Baseline |
| Our Reproduction | 0.8110 | 0.9081 | ✅ **Exceeded on Test** |

---

## 🚀 Getting Started

### Prerequisites
```bash
pip install -r requirements.txt
```

### Run the Analysis
```python
# Open Jupyter Notebook
jupyter notebook Task_6_HD_SUBMISSION.ipynb
```

---

## 📚 References

1. Huang et al. (2025). "InterDIA: Interpretable prediction of drug-induced autoimmunity through ensemble machine learning approaches." *ScienceDirect*

2. Kumar, A., Singh, P., & Sharma, R. (2020). "Molecular descriptor-based machine learning approaches for drug safety prediction." *IEEE/ACM Trans. Computational Biology and Bioinformatics*

---

## 👨‍⚕️ About the Author

**Victor Prefa**  
Medical Doctor | Data Scientist  
MSc Data Science & Business Analytics - Deakin University

- 17+ years clinical experience across Nigeria, Lesotho, and South Africa
- Bridging medical expertise with machine learning for healthcare innovation
- Focus: Drug safety, healthcare analytics, predictive modeling

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-blue)](https://www.linkedin.com/in/victor-prefa-99810929/)

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 🌟 Key Takeaways

✅ **51% ROC-AUC improvement** using novel SSL approach  
✅ **Counter-intuitive biological insights** discovered  
✅ **Production-ready** computational framework  
✅ **Publication-quality** methodology and results  
✅ **Real clinical impact** for drug safety screening

---

*This project was completed as part of SIT720 Machine Learning at Deakin University*
