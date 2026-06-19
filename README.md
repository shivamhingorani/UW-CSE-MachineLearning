# CSE 416: Introduction to Machine Learning

**Institution:** University of Washington  
**Term:** Summer 2021

---

## About the Course

CSE 416 is UW's introductory ML course, covering the full supervised and unsupervised learning pipeline through a combination of mathematical foundations and hands-on Python implementation. The course moves from linear and logistic regression through regularization, tree-based models, clustering, dimensionality reduction, and matrix factorization, with a section handout on deep learning with PyTorch.

A consistent theme throughout is the bias-variance tradeoff: every method is analyzed both in terms of what it optimizes and how it generalizes, with regularization and cross-validation as the tools for navigating the tradeoff in practice. Assignments apply each technique to a real-world dataset — home prices, Amazon reviews, loan records, Wikipedia articles, COVID-19 tweets — making the modeling decisions feel grounded rather than abstract.

---

## Assignments

Seven assignments progressing from simple linear regression to NMF topic modeling. Each is a Jupyter Notebook in Python using scikit-learn, pandas, and NumPy.

| # | Assignment | Dataset | Key Technique |
|---|-----------|---------|---------------|
| 1 | [House Prices](<Assignments/(1) House Prices>) | King County home sales | `LinearRegression`, basic vs. advanced features, RMSE |
| 2 | [Ridge and LASSO](<Assignments/(2) Ridge and LASSO>) | King County homes (1% subsample) | Feature engineering, `Ridge`/`Lasso`, `StandardScaler`, λ sweep |
| 3 | [Sentiment Analysis with Logistic Regression](<Assignments/(3) Sentiment Analysis with Logistic Regression>) | Amazon food reviews | `CountVectorizer`, `LogisticRegression`, confusion matrix, L2 regularization |
| 4 | [Loan Safety with Decision Trees](<Assignments/(4) Loan Safety with Decision Trees>) | LendingClub loan data | `DecisionTreeClassifier`, `GridSearchCV`, custom `RandomForest416` |
| 5 | [Education Data](<Assignments/(5) Education Data>) | edX student enrollment (Kaggle) | Preprocessing pipeline, `RandomForestClassifier`, Kaggle submission |
| 6 | [k-means with Text Data](<Assignments/(6) k-means with Text Data>) | Wikipedia people articles | From-scratch k-means, k-means++, TF-IDF, heterogeneity metric |
| 7 | [Recommendation with Text Data](<Assignments/(7) Recommendation with Text Data>) | COVID-19 tweets (Apr 30, 2020) | NMF topic modeling, `TfidfVectorizer`, topic inspection |

---

## Section Handouts

Weekly TA-led section notebooks reinforcing lecture concepts through guided exercises.

| # | Title | Topics |
|---|-------|--------|
| 1 | Pandas Practice | DataFrame manipulation, filtering, groupby, aggregation |
| 2 | Regularization with Ridge and LASSO | Effect of λ on coefficient shrinkage; Ridge vs. LASSO |
| 3 | Classification | Decision tree construction; accuracy, precision, recall |
| 4 | Logistic Regression | Sigmoid, log-loss, gradient descent, decision boundaries |
| 6 | PCA | Covariance matrix, eigendecomposition, explained variance |
| 7 | Clustering and NumPy | k-means step-by-step, vectorized distance computation |
| 9 | Deep Learning with PyTorch | `nn.Module`, training loop, backpropagation |

---

## Learning Reflections

Short written assignments consolidating lecture material, submitted after each module.

| # | Title | Topics |
|---|-------|--------|
| 1 | Regression and Assessing Performance | Linear regression, RSS/MSE, train/test splits, overfitting |
| 2 | Assessing Performance | Cross-validation, bias-variance tradeoff, validation curves |
| 3 | Classification | k-NN, decision trees, accuracy/precision/recall/F1 |
| 4 | Logistic Regression & Other Classification Methods | Logistic regression, SVMs, kernel methods, multi-class |
| 5 | Document Retrieval, Local Methods, and LSH | TF-IDF, cosine similarity, nearest neighbor retrieval |
| 6 | Locality Sensitive Hashing and Clustering | LSH, k-means, hierarchical clustering, choosing k |
| 7 | Clustering, PCA and Recommender Systems | PCA, collaborative filtering, matrix factorization |

---

## Repository Structure

```
(416) Introduction to Machine Learning/
├── Assignments/               ← 7 assignments (each with private src/ submodule)
│   ├── (1) House Prices/
│   ├── (2) Ridge and LASSO/
│   ├── (3) Sentiment Analysis with Logistic Regression/
│   ├── (4) Loan Safety with Decision Trees/
│   ├── (5) Education Data/
│   ├── (6) k-means with Text Data/
│   └── (7) Recommendation with Text Data/
├── Section Handouts/          ← 7 Jupyter notebooks (public)
└── Learning Reflections/      ← 7 Word documents (public)
```

Each assignment folder contains a public README and a private `src/` submodule with the notebook and dataset.

---

## Tech Stack

| Tool | Purpose |
|------|---------|
| Python 3 | Implementation language for all assignments |
| Jupyter Notebook | Interactive development environment |
| scikit-learn | `LinearRegression`, `Ridge`, `Lasso`, `LogisticRegression`, `DecisionTreeClassifier`, `RandomForestClassifier`, `GridSearchCV`, `TfidfVectorizer`, `NMF` |
| pandas | Data loading, preprocessing, one-hot encoding |
| NumPy | Vectorized computation, matrix operations |
| PyTorch | Deep learning (Section 9 handout) |
