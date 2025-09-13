# SVM Workshop: Comprehensive Support Vector Machine Analysis

A systematic exploration of Support Vector Machines (SVM) through practical experiments and real-world datasets. This project provides hands-on experience with different SVM kernels, parameter tuning, and advanced machine learning concepts.

## 🎯 Project Overview

This workshop consists of comprehensive experiments analyzing SVM performance across various scenarios:

- **Linear vs Non-linear data classification**
- **Real-world dataset analysis** (Iris, Breast Cancer, Wine)
- **Noise robustness testing**
- **Large dataset performance evaluation**
- **Regularization parameter optimization**
- **Multi-class classification challenges**
- **Advanced comparisons and optimizations**

## 📚 Project Structure

### Main Experiments (`main.ipynb`)

#### Part 1: Linear vs Non-Linear Data
- Understanding when linear separators fail
- Working with circular and moon-shaped datasets
- Kernel selection for complex data patterns

#### Part 2: Iris Dataset Analysis
- Three-class classification using two features
- Kernel comparison (Linear, RBF, Polynomial)
- Decision boundary visualization

#### Part 3: Breast Cancer Dataset Analysis
- Binary classification with medical data
- Feature selection (mean smoothness & compactness)
- Best kernel identification (RBF achieved 83.04% accuracy)

#### Part 4: Noise Impact Analysis
- Systematic noise addition to datasets
- Robustness comparison across kernels
- **Key Finding**: Linear kernel most robust to noise

#### Part 5: Large Dataset Performance
- 10,000 sample synthetic dataset analysis
- Parameter impact study (`class_sep`, `n_informative`)
- Scalability assessment

#### Part 6: Regularization Parameter (C) Analysis
- C value optimization [0.01, 0.1, 1, 10, 100, 1000]
- Overfitting vs underfitting analysis
- Support vector count variation

#### Part 7: Multi-Class Classification
- Wine dataset (3 classes) classification
- One-vs-rest strategy implementation
- **Surprising Result**: Linear kernel outperformed RBF (94.44% vs 92.59%)

### Additional Experiments (`additional.ipynb`)

#### Advanced Comparisons and Optimizations

**Part 1: SVM vs Logistic Regression**
- Performance comparison on 3 different datasets
- Kernel advantage demonstration
- **Result**: SVM significantly outperformed LR on non-linear data

**Part 2: Feature Scaling Impact**
- StandardScaler vs MinMaxScaler comparison
- Dramatic performance improvements demonstrated
- Critical importance for SVM performance

**Part 3: Unbalanced Dataset Handling**
- `class_weight='balanced'` parameter analysis
- Precision/Recall trade-off evaluation
- Confusion matrix optimization

**Parts 4-9: Extended Analysis**
- Categorical feature handling
- Curse of dimensionality exploration
- Grid search hyperparameter tuning
- Outlier impact assessment
- Time series data application
- Custom kernel implementation

## 📊 Key Datasets Used

- **Synthetic Datasets**: Blobs, moons, circles for visualization
- **Iris Dataset**: Classic 3-class classification
- **Breast Cancer Dataset**: Medical binary classification
- **Wine Dataset**: Multi-class quality prediction
- **Custom Generated**: Large-scale and noisy datasets
