# **Volume I — Data Science**

# **Chapter 11 — Classical Machine Learning**

Classical Machine Learning (ML) is the branch of artificial intelligence concerned with developing algorithms that learn patterns, relationships, and decision functions from data.

Rather than explicitly programming every rule, machine-learning systems estimate relationships from observations and use the learned representations to make predictions, classify observations, discover groups, or identify hidden structures.

Classical ML provides the theoretical and practical foundations for modern deep learning, reinforcement learning, generative AI, and intelligent decision systems.

Its central question is:

**How can computational systems learn useful patterns from observations and generalize those patterns to previously unseen data?**

## **11.01 — Foundations, Philosophy, and Evolution of Machine Learning**

### **A. What is machine learning?**

A classical definition, associated with Tom Mitchell, describes a computer program as learning from experience \\(E\\), with respect to a task \\(T\\) and performance measure \\(P\\), when its performance at \\(T\\), measured by \\(P\\), improves with experience \\(E\\).

For example:

- Task: Predict whether a payment transaction is fraudulent.
- Experience: Historical labeled transaction records.
- Performance: Precision, recall, and financial loss avoided.
- Learning: Improving predictions from additional observations.

### **B. Evolution of machine learning**

| Period      | Development                                             |
| ----------- | ------------------------------------------------------- |
| 1940s–1950s | Early computational models of learning                  |
| 1950s–1960s | Perceptrons and early pattern recognition               |
| 1970s–1980s | Statistical learning and expert systems                 |
| 1990s       | SVMs, decision trees, ensemble methods                  |
| 2000s       | Kernel methods, boosting, large-scale learning          |
| 2010s       | Deep learning becomes dominant in many perception tasks |
| 2020s       | Foundation models, multimodal learning, hybrid AI       |

### **C. Relationship between AI, ML, and deep learning**

**Artificial Intelligence**

The broader field of intelligent computational systems

**Machine Learning**

Learning patterns and decision functions from data

**Deep Learning**

Learning hierarchical representations using multilayer neural networks

This is a simplified conceptual hierarchy. AI also includes symbolic reasoning, planning, search, and other approaches that are not necessarily machine learning.

### **D. Machine learning as function approximation**

A machine-learning model can be represented as:

\\[ \hat{y}=f\_\theta(x) \\]

Where:

- \\(x\\): Input features.
- \\(\hat y\\): Prediction.
- \\(f\\): Model family.
- \\(\theta\\): Learned parameters.

Training attempts to identify parameters that minimize an objective:

\\[ \theta^\*= \arg\min\_\theta \frac{1}{n}\sum\_{i=1}^{n} L(f\_\theta(x_i),y_i) \\]

Where \\(L\\) is a loss function.

### **E. Fundamental learning principles**

- Learning from examples.
- Generalization beyond training data.
- Inductive bias.
- Representation.
- Optimization.
- Regularization.
- Statistical inference.
- Empirical risk minimization.
- Model complexity control.

### **F. Machine learning versus conventional programming**

| Conventional programming                      | Machine learning                                          |
| --------------------------------------------- | --------------------------------------------------------- |
| Rules are explicitly designed                 | Rules are inferred from data                              |
| Inputs and rules produce outputs              | Inputs and examples produce a learned model               |
| Behavior depends on programmed logic          | Behavior depends on training data and model parameters    |
| Suitable for well-defined deterministic rules | Useful for complex patterns difficult to specify manually |

ML is not automatically superior. Explicit rules are often better for deterministic business logic, protocol validation, and safety constraints.

## **11.02 — Machine-Learning Paradigms and Problem Formulations**

Machine learning is classified according to the type of learning signal and the objective of the problem.

### **A. Supervised learning**

The model learns from labeled examples:

\\[ D=\\{(x_i,y_i)\\}\_{i=1}^{n} \\]

The objective is to learn a mapping from inputs to known targets.

Main tasks:

- Regression.
- Classification.
- Ranking.
- Probability estimation.

Examples:

- Predict transaction processing time.
- Classify fraudulent transactions.
- Estimate future electricity demand.
- Predict equipment failure.

### **B. Unsupervised learning**

The model learns from data without predefined target labels.

\\[ D=\\{x_1,x_2,\ldots,x_n\\} \\]

Objectives include:

- Clustering.
- Density estimation.
- Dimensionality reduction.
- Representation discovery.
- Anomaly detection.
- Association discovery.

### **C. Semi-supervised learning**

Combines a relatively small labeled dataset with a larger unlabeled dataset.

Useful when labeling is expensive.

Examples include medical imaging, document classification, and industrial inspection.

### **D. Self-supervised learning**

Creates learning signals from the data itself.

Examples:

- Predicting masked tokens.
- Predicting missing image patches.
- Contrastive representation learning.
- Predicting future observations.

Self-supervised learning is especially important in modern language and multimodal models.

### **E. Reinforcement learning**

An agent interacts with an environment and receives rewards or penalties.

The agent learns a policy to maximize expected cumulative reward.

\\[ \pi^\*= \arg\max\_\pi \mathbb{E}\_\pi \left[ \sum\_{t=0}^{T}\gamma^t r_t \right] \\]

Where:

- \\(\pi\\): Policy.
- \\(r_t\\): Reward.
- \\(\gamma\\): Discount factor.

This is treated in greater detail in Chapter 18.

### **F. Other learning paradigms**

- Online learning.
- Active learning.
- Transfer learning.
- Multi-task learning.
- Meta-learning.
- Federated learning.
- Continual learning.
- Weakly supervised learning.
- Cost-sensitive learning.

### **G. Problem formulation**

Before selecting an algorithm, define:

1. What is the prediction or discovery objective?
2. What constitutes one observation?
3. What are the available features?
4. What is the target variable?
5. What is the prediction horizon?
6. What information is available at prediction time?
7. How will success be measured?
8. What are the operational constraints?

Incorrect problem formulation cannot be corrected simply by choosing a more sophisticated algorithm.

## **11.03 — Dataset Preparation, Feature Engineering, and Representation**

Machine-learning performance depends heavily on how data is represented.

A feature is a measurable attribute supplied to a model.

Feature engineering transforms raw data into representations that make useful patterns easier to learn.

### **A. Feature types**

- Numerical.
- Categorical.
- Binary.
- Ordinal.
- Temporal.
- Textual.
- Geospatial.
- Aggregated.
- Domain-specific.

### **B. Feature preprocessing**

**Numerical scaling**

Min-max normalization:

\\[ x'=\frac{x-x\_{\min}}{x\_{\max}-x\_{\min}} \\]

Standardization:

\\[ z=\frac{x-\mu}{\sigma} \\]

Robust scaling:

\\[ x'=\frac{x-\operatorname{median}(x)}{IQR} \\]

The appropriate method depends on the algorithm and data distribution.

**Categorical encoding**

- One-hot encoding.
- Ordinal encoding.
- Binary encoding.
- Frequency encoding.
- Target encoding.

Target encoding must be implemented carefully to avoid leakage, usually with cross-fitting or training-fold-specific statistics.

### **C. Feature transformations**

Examples:

- Log transformations.
- Polynomial features.
- Interaction features.
- Binning.
- Aggregations.
- Ratios.
- Rolling statistics.
- Lag features.
- Date/time decomposition.

### **D. Feature selection**

Feature selection reduces the number of input variables.

Three major approaches:

| Method   | Principle                                      |
| -------- | ---------------------------------------------- |
| Filter   | Statistical relationship with target           |
| Wrapper  | Evaluates feature subsets using a model        |
| Embedded | Feature selection occurs during model training |

Examples:

- Correlation screening.
- Mutual information.
- Recursive Feature Elimination.
- L1 regularization.
- Tree-based feature importance.

### **E. Feature extraction versus selection**

- Feature selection keeps a subset of existing features.
- Feature extraction constructs new representations from existing features.

PCA is a feature extraction method.

### **F. Leakage prevention**

Feature transformations must be fitted only on training data.

For example:

1. Split training and test datasets.
2. Fit the scaler using training data.
3. Transform training data.
4. Transform test data using the same fitted scaler.

Using test-set statistics during preprocessing leaks information from the evaluation dataset.

### **G. Feature engineering example: energy demand**

Raw variables:

- Timestamp.
- Temperature.
- Humidity.
- PV generation.
- Consumption.
- Battery state of charge.

Derived features:

- Hour of day.
- Day of week.
- Month.
- Weekend indicator.
- Previous-hour consumption.
- Previous-day consumption.
- Rolling demand average.
- PV-to-load ratio.

These features encode temporal and physical context that may be useful for prediction.

## **11.04 — Supervised Learning and Regression**

Regression predicts continuous numerical values.

It estimates a relationship between explanatory variables and a numerical outcome.

### **A. Simple linear regression**

\\[ y=\beta_0+\beta_1x+\epsilon \\]

Where:

- \\(y\\): Target.
- \\(x\\): Predictor.
- \\(\beta_0\\): Intercept.
- \\(\beta_1\\): Slope.
- \\(\epsilon\\): Error term.

The fitted prediction is:

\\[ \hat y=\hat\beta_0+\hat\beta_1x \\]

### **B. Multiple linear regression**

\\[ y=\beta_0+\beta_1x_1+\cdots+\beta_px_p+\epsilon \\]

It models a target using multiple predictors.

The ordinary least squares objective is:

\\[ \hat\beta= \arg\min\_\beta \sum\_{i=1}^{n}(y_i-\hat y_i)^2 \\]

### **C. Regression assumptions**

Classical linear regression inference commonly relies on assumptions such as:

- Appropriate linear specification.
- Independent errors.
- Zero conditional mean.
- No perfect multicollinearity.
- Constant error variance for conventional standard errors.
- Normal errors for exact small-sample classical inference.

Prediction can still be useful when some assumptions are violated, but interpretation and inference may be affected.

### **D. Polynomial regression**

Polynomial regression models nonlinear relationships using transformed features:

\\[ y=\beta_0+\beta_1x+\beta_2x^2+\cdots+\beta_dx^d+\epsilon \\]

Although nonlinear in \\(x\\), this model remains linear in its coefficients.

### **E. Regularized regression**

**Ridge regression**

\\[ L(\beta)= \sum_i(y_i-\hat y_i)^2+ \lambda\sum_j\beta_j^2 \\]

Penalizes large coefficients using an L2 penalty.

**Lasso regression**

\\[ L(\beta)= \sum_i(y_i-\hat y_i)^2+ \lambda\sum_j|\beta_j| \\]

Encourages sparse coefficients and can perform feature selection.

**Elastic Net**

Combines L1 and L2 penalties.

### **F. Other regression methods**

- Quantile regression.
- Robust regression.
- Generalized Linear Models.
- Poisson regression.
- Gamma regression.
- Support Vector Regression.
- Tree-based regression.
- Gaussian Process Regression.

### **G. Regression evaluation**

Mean Absolute Error:

\\[ MAE=\frac{1}{n}\sum_i|y_i-\hat y_i| \\]

Mean Squared Error:

\\[ MSE=\frac{1}{n}\sum_i(y_i-\hat y_i)^2 \\]

Root Mean Squared Error:

\\[ RMSE=\sqrt{MSE} \\]

Coefficient of determination:

\\[ R^2=1-\frac{\sum_i(y_i-\hat y_i)^2} {\sum_i(y_i-\bar y)^2} \\]

A negative test \\(R^2\\) is possible and means the model performs worse than predicting the test-set target mean under this metric.

## **11.05 — Classification Algorithms and Decision Boundaries**

Classification predicts discrete categories.

Examples:

- Fraudulent versus legitimate.
- Approved versus declined.
- Faulty versus normal.
- Disease present versus absent.
- Low, medium, or high risk.

### **A. Binary classification**

A binary classifier estimates:

\\[ P(Y=1\mid X=x) \\]

A threshold converts probability into a class decision.

For example:

\\[ \hat y= \begin{cases} 1 & p\geq 0.5\\\ 0 & p<0.5 \end{cases} \\]

The threshold need not be 0.5. It should reflect operational costs and the required precision-recall trade-off.

### **B. Logistic regression**

Despite its name, logistic regression is primarily a classification algorithm.

It uses the logistic function:

\\[ \sigma(z)=\frac{1}{1+e^{-z}} \\]

With:

\\[ P(Y=1\mid X)= \sigma(\beta_0+\beta^TX) \\]

The log-odds are modeled linearly:

\\[ \log\left(\frac{p}{1-p}\right) =\beta_0+\beta^TX \\]

### **C. Classification categories**

**Binary:** Two classes.

**Multiclass:** More than two mutually exclusive classes.

**Multilabel:** Each observation can have multiple labels.

**Ordinal classification:** Classes have an ordered relationship.

### **D. Decision boundaries**

A decision boundary separates regions assigned to different classes.

It may be:

- Linear.
- Nonlinear.
- Axis-aligned.
- Piecewise.
- Kernel-induced.

### **E. Naive Bayes**

Based on Bayes' theorem and conditional independence assumptions:

\\[ P(C\mid X)\propto P(X\mid C)P(C) \\]

Types:

- Gaussian Naive Bayes.
- Multinomial Naive Bayes.
- Bernoulli Naive Bayes.
- Complement Naive Bayes.

It is particularly useful for some text-classification tasks and high-dimensional sparse data.

### **F. Classification evaluation**

Confusion matrix:

|                 | Predicted positive | Predicted negative |
| --------------- | ------------------ | ------------------ |
| Actual positive | TP                 | FN                 |
| Actual negative | FP                 | TN                 |

Accuracy:

\\[ Accuracy=\frac{TP+TN}{TP+TN+FP+FN} \\]

Precision:

\\[ Precision=\frac{TP}{TP+FP} \\]

Recall:

\\[ Recall=\frac{TP}{TP+FN} \\]

Specificity:

\\[ Specificity=\frac{TN}{TN+FP} \\]

F1 score:

\\[ F1=2\frac{Precision\cdot Recall} {Precision+Recall} \\]

### **G. ROC and Precision-Recall curves**

ROC plots true positive rate against false positive rate across thresholds.

Precision-Recall curves plot precision against recall.

For highly imbalanced problems, Precision-Recall analysis is often more informative than ROC analysis.

Also consider:

- PR-AUC.
- ROC-AUC.
- Log loss.
- Brier score.
- Calibration.
- Cost-sensitive performance.

## **11.06 — Decision Trees, Random Forests, and Ensemble Learning**

Tree-based models learn decision rules by recursively splitting the feature space.

They are widely used because they support nonlinear relationships and mixed feature types.

### **A. Decision trees**

A decision tree contains:

- Root node.
- Internal decision nodes.
- Branches.
- Leaf nodes.

Each split partitions observations according to a feature condition.

Transaction amount greater than threshold?

No

Check device history

Lower-risk classification

Yes

Check transaction behavior

Further risk assessment

Illustrative decision structure, not a production fraud rule.

### **B. Split criteria**

For classification:

**Gini impurity**

\\[ Gini=1-\sum\_{k=1}^{K}p_k^2 \\]

**Entropy**

\\[ H=-\sum\_{k=1}^{K}p_k\log_2p_k \\]

For regression, splits commonly minimize within-node squared error or variance.

### **C. Tree limitations**

- Overfitting.
- Instability.
- High variance.
- Greedy optimization.
- Bias from limited split structures.

Regularization methods include maximum depth, minimum samples per leaf, and pruning.

### **D. Random forests**

Random Forests combine multiple decision trees trained using bootstrap samples and randomized feature selection.

Classification commonly uses voting; regression commonly averages predictions.

Benefits:

- Reduced variance.
- Nonlinear modeling.
- Robust baseline performance.
- Limited feature preprocessing requirements.

### **E. Bagging**

Bootstrap aggregating trains models on resampled datasets and combines their predictions.

It primarily aims to reduce variance.

### **F. Boosting**

Boosting builds models sequentially so that later learners improve on earlier errors or gradients.

Important algorithms:

- AdaBoost.
- Gradient Boosting.
- XGBoost.
- LightGBM.
- CatBoost.

[XGBoost Logo PNG Vector, Icon Free Download](https://images.openai.com/static-rsc-4/2dNJY87FWZdCTXL3KUHrkeemMBZHFkwh9puFAnRhvnD8brWku9py3sT4Qru550sgzz81lgRlSltBBKQpNRA9X3EyWifiiTuhnUeoYHSGRF_AB83i57eQtba-uXZKcobg7mIoVXMCk52wTtcEhowI7l1AVWxxnWeISZ0_1HIr0xQ?purpose=inline)

**XGBoost**

Efficient gradient-boosted trees with regularization and scalable training.

[Official website](https://xgboost.ai/?utm_source=chatgpt.com)

[How to run a LightGBM model (and any Sklearn model) in PySpark — Databricks | by Alexis Carrillo | Medium](https://images.openai.com/static-rsc-4/pQSoMoTOY-_2FV8croOLuoiyfuMZpIb5CTqN5SuWNyQi8xDOugU7ZruIWtgQAS7KzIp82z3zu-UUk3gtmM7bsBFtsEDAx3FEur4WBqRHe1K6YsFML0YSWA02TarwcB64Ao7tXw22AUPeap7JDP0c6Hf4QK3ZNVFORkHANVTznl4?purpose=inline)

**LightGBM**

Efficient gradient boosting, particularly for larger datasets and high-dimensional features.

[Official documentation](https://lightgbm.readthedocs.io/?utm_source=chatgpt.com)

[CatBoost Logo PNG Vector (SVG) Free Download](https://images.openai.com/static-rsc-4/MoEnMu6JlR4Ir00hCxN8jHsMbcJFQNRq3BV1k_WcIOL6NkpVzR0tG1BydBzvW9bGlMZVR4eqKHUA8KiUrhZpNmweKLXKjiFc-PwF5I0AM0OSeDyEYj8bwYX6YywKVflTe_B0RvXvs0YJCLHzgmUUxHjGUGOWKSYV87X293bf1gg?purpose=inline)

**CatBoost**

Gradient boosting with specialized handling of categorical features.

[Official website](https://catboost.ai/?utm_source=chatgpt.com)

### **G. Ensemble learning strategies**

| Strategy  | Principle                                       |
| --------- | ----------------------------------------------- |
| Bagging   | Train models independently on resampled data    |
| Boosting  | Train sequentially to improve performance       |
| Voting    | Combine class predictions                       |
| Averaging | Combine numerical predictions                   |
| Stacking  | Train a meta-model using base-model predictions |

Ensembles often improve predictive performance but can increase complexity and reduce interpretability.

## **11.07 — Support Vector Machines and Kernel Methods**

Support Vector Machines (SVMs) are supervised learning algorithms that construct decision boundaries with an emphasis on maximizing the margin between classes.

### **A. Maximum-margin classification**

A linear SVM seeks a separating hyperplane:

\\[ w^Tx+b=0 \\]

The classification function is:

\\[ f(x)=\operatorname{sign}(w^Tx+b) \\]

The margin is maximized by minimizing:

\\[ \frac{1}{2}\\|w\\|^2 \\]

subject to appropriate classification constraints.

### **B. Support vectors**

Support vectors are observations that influence the position of the decision boundary.

They are generally the closest training observations to the separating hyperplane.

### **C. Soft-margin SVM**

Real-world datasets are rarely perfectly separable.

Soft-margin SVM introduces slack variables:

\\[ \min\_{w,b,\xi} \frac{1}{2}\\|w\\|^2+C\sum_i\xi_i \\]

subject to:

\\[ y_i(w^Tx_i+b)\geq1-\xi_i \\]

Where \\(C\\) controls the trade-off between margin size and classification violations.

### **D. Kernel trick**

A kernel allows the algorithm to model nonlinear boundaries without explicitly constructing every transformed feature.

Common kernels:

| Kernel     | Formula or behavior              |
| ---------- | -------------------------------- |
| Linear     | \\(K(x,z)=x^Tz\\)                |
| Polynomial | \\((\gamma x^Tz+r)^d\\)          |
| RBF        | \\(\exp(-\gamma\\\|x-z\\\|^2)\\) |
| Sigmoid    | Hyperbolic tangent-based kernel  |

### **E. Support Vector Regression**

SVR adapts the SVM concept to regression.

It uses an epsilon-insensitive loss, allowing prediction errors within a specified tolerance without penalty.

### **F. Strengths and limitations**

Strengths:

- Effective in high-dimensional feature spaces.
- Flexible nonlinear boundaries.
- Strong theoretical foundations.

Limitations:

- Scaling is important.
- Hyperparameter selection can be difficult.
- Large datasets can be computationally expensive.
- Probability estimates require additional calibration.

## **11.08 — Instance-Based Learning and Nearest-Neighbor Methods**

Instance-based learning stores observations and uses their similarity to make predictions.

It is often called lazy learning because substantial model computation is deferred until prediction time.

### **A. K-Nearest Neighbors**

KNN predicts an observation using the nearest \\(k\\) training examples.

For classification, majority voting is common.

For regression, a simple average or distance-weighted average can be used.

### **B. Distance measures**

Euclidean distance:

\\[ d(x,y)=\sqrt{\sum_i(x_i-y_i)^2} \\]

Manhattan distance:

\\[ d(x,y)=\sum_i|x_i-y_i| \\]

Minkowski distance:

\\[ d(x,y)= \left(\sum_i|x_i-y_i|^p\right)^{1/p} \\]

Other measures include:

- Cosine distance.
- Hamming distance.
- Mahalanobis distance.
- Jaccard distance.

### **C. Choosing&#x20;**\\(k\\)

Small \\(k\\):

- More sensitive to noise.
- Complex decision boundaries.
- Potentially high variance.

Large \\(k\\):

- Smoother boundaries.
- Greater bias.
- May overlook local structures.

The optimal value should be selected using appropriate validation.

### **D. Distance weighting**

Nearby observations can receive greater influence.

One common weighting strategy is:

\\[ w_i=\frac{1}{d(x,x_i)+\epsilon} \\]

### **E. Curse of dimensionality**

As dimensionality increases:

- Distances become less discriminative in many settings.
- Data becomes sparse.
- More observations may be required.
- Computation becomes more expensive.

### **F. Approximate nearest-neighbor search**

For large datasets, exact search may be too expensive.

Useful approaches:

- KD-trees.
- Ball trees.
- Locality-sensitive hashing.
- Hierarchical Navigable Small World graphs.
- Product quantization.

Applications include recommendation, similarity search, image retrieval, and embedding search.

## **11.09 — Unsupervised Learning and Clustering**

Clustering organizes observations into groups based on similarity or a defined structural objective.

Unlike supervised classification, clusters are not necessarily predefined categories.

### **A. K-means clustering**

K-means partitions observations into \\(K\\) clusters.

It minimizes within-cluster squared distances:

\\[ J=\sum\_{k=1}^{K} \sum\_{x_i\in C_k} \\|x_i-\mu_k\\|^2 \\]

Where \\(\mu_k\\) is the centroid of cluster \\(k\\).

### **B. K-means algorithm**

1. Select \\(K\\).
2. Initialize centroids.
3. Assign observations to nearest centroid.
4. Recalculate centroids.
5. Repeat until convergence or stopping criteria.

### **C. K-means limitations**

- Requires \\(K\\) in advance.
- Sensitive to initialization.
- Sensitive to scaling.
- Can be influenced by outliers.
- Assumes centroid-based cluster structure.
- Performs poorly on some non-convex clusters.

### **D. Hierarchical clustering**

Creates a hierarchy of nested clusters.

**Agglomerative:** Starts with individual observations and merges clusters.

**Divisive:** Starts with one large cluster and splits it.

Linkage methods include:

- Single.
- Complete.
- Average.
- Ward.

Dendrograms visualize hierarchical structure.

### **E. DBSCAN**

Density-Based Spatial Clustering of Applications with Noise identifies dense regions separated by sparse areas.

Important parameters:

- `eps`: Neighborhood radius.
- `min_samples`: Minimum neighborhood density requirement.

Advantages:

- Does not require a predefined cluster count.
- Can discover irregularly shaped clusters.
- Identifies noise observations.

Limitations include sensitivity to parameter selection and difficulty with clusters having very different densities.

### **F. Gaussian Mixture Models**

A Gaussian Mixture Model represents a distribution as a weighted combination of Gaussian components:

\\[ p(x)=\sum\_{k=1}^{K}\pi_k \mathcal N(x\mid\mu_k,\Sigma_k) \\]

It estimates probabilistic cluster membership rather than requiring hard assignments.

The Expectation-Maximization algorithm is commonly used for parameter estimation.

### **G. Other clustering methods**

- Mean Shift.
- Spectral Clustering.
- OPTICS.
- HDBSCAN.
- BIRCH.
- Affinity Propagation.
- Self-Organizing Maps.

### **H. Cluster evaluation**

Internal metrics:

- Silhouette coefficient.
- Davies–Bouldin index.
- Calinski–Harabasz index.

External metrics, when reference labels exist:

- Adjusted Rand Index.
- Normalized Mutual Information.
- Homogeneity.
- Completeness.
- V-measure.

A high clustering score does not automatically mean the resulting groups are useful or meaningful in the application domain.

## **11.10 — Dimensionality Reduction and Latent Representations**

Dimensionality reduction transforms high-dimensional observations into lower-dimensional representations.

It can improve visualization, reduce noise, simplify models, and reveal latent structures.

### **A. Why reduce dimensions?**

High-dimensional datasets can suffer from:

- Computational complexity.
- Redundant variables.
- Multicollinearity.
- Noise.
- Sparse observations.
- Difficulty of visualization.

### **B. Principal Component Analysis**

PCA identifies orthogonal directions that explain the greatest variance.

For covariance matrix \\(\Sigma\\):

\\[ \Sigma v_i=\lambda_i v_i \\]

Where:

- \\(v_i\\): Eigenvector.
- \\(\lambda_i\\): Corresponding eigenvalue.

The eigenvectors define principal directions.

### **C. Explained variance ratio**

\\[ EVR_i=\frac{\lambda_i}{\sum_j\lambda_j} \\]

Cumulative explained variance helps determine how many components to retain.

### **D. Linear Discriminant Analysis**

LDA is a supervised dimensionality-reduction method that seeks projections with high between-class separation relative to within-class variation.

It is also used as a classification algorithm under specific distributional assumptions.

### **E. Independent Component Analysis**

ICA seeks statistically independent latent components.

It is particularly associated with blind source separation, such as separating mixed audio signals.

### **F. Manifold learning**

Many datasets may lie near lower-dimensional nonlinear structures embedded in high-dimensional spaces.

Methods include:

- Isomap.
- Locally Linear Embedding.
- t-SNE.
- UMAP.

### **G. Random projections**

Random projection maps high-dimensional vectors into lower-dimensional spaces using random matrices.

Under suitable conditions, pairwise distances can be approximately preserved.

This connects to the Johnson–Lindenstrauss lemma.

### **H. Choosing a method**

| Objective                         | Candidate method               |
| --------------------------------- | ------------------------------ |
| Linear compression                | PCA                            |
| Supervised class separation       | LDA                            |
| Independent sources               | ICA                            |
| Nonlinear visualization           | UMAP or t-SNE                  |
| Approximate distance preservation | Random projection              |
| Noise reduction                   | PCA or domain-specific methods |

## **11.11 — Association-Rule Learning and Pattern Mining**

Association-rule learning discovers relationships among items or events.

It is particularly useful for transactional datasets and behavioral analysis.

### **A. Market basket analysis**

Suppose a dataset contains purchases from different customers.

An association rule may be:

\\[ A\rightarrow B \\]

Meaning transactions containing item \\(A\\) frequently also contain item \\(B\\).

This is an association, not necessarily a causal relationship.

### **B. Support**

\\[ Support(A\rightarrow B)=P(A\cap B) \\]

It measures the proportion of transactions containing both items.

### **C. Confidence**

\\[ Confidence(A\rightarrow B)= \frac{P(A\cap B)}{P(A)} \\]

It measures the conditional frequency of \\(B\\) among transactions containing \\(A\\).

### **D. Lift**

\\[ Lift(A\rightarrow B)= \frac{P(B\mid A)}{P(B)} \\]

Interpretation:

- Lift greater than 1: Positive association.
- Lift equal to 1: Independence.
- Lift less than 1: Negative association.

### **E. Apriori algorithm**

Apriori uses the downward-closure property:

If an itemset is frequent, all its subsets must also be frequent.

It progressively discovers frequent itemsets and generates association rules.

### **F. FP-Growth**

Frequent Pattern Growth compresses transactional data into an FP-tree and mines frequent patterns without generating large numbers of candidate itemsets in the same way as Apriori.

### **G. Applications**

- Product recommendations.
- Payment behavior analysis.
- Merchant purchasing patterns.
- Equipment fault combinations.
- Medical co-occurrence analysis.
- Web usage analysis.

## **11.12 — Semi-Supervised, Self-Supervised, and Weakly Supervised Learning**

In many real-world problems, labels are expensive, incomplete, or unreliable.

These approaches use alternative sources of supervision.

### **A. Semi-supervised learning**

Combines labeled and unlabeled data.

Methods include:

- Self-training.
- Pseudo-labeling.
- Consistency regularization.
- Graph-based label propagation.
- Semi-supervised SVMs.

### **B. Pseudo-labeling**

A model trained on labeled data generates labels for unlabeled observations.

High-confidence predictions may be added to training data.

The process can improve performance but may reinforce incorrect predictions.

### **C. Consistency regularization**

The model is encouraged to produce similar predictions for related transformations of the same observation.

This is especially useful when labels are scarce.

### **D. Self-supervised learning**

The system creates a pretext task from the structure of the data.

Examples:

- Predict masked words.
- Reconstruct missing features.
- Contrast related and unrelated observations.
- Predict future sensor states.

### **E. Contrastive learning**

The model learns representations by bringing related examples closer in embedding space and separating unrelated examples.

### **F. Weak supervision**

Uses noisy, approximate, or indirect labeling sources.

Examples:

- Rules.
- Heuristics.
- Existing databases.
- Knowledge bases.
- Crowdsourced labels.
- Programmatically generated labels.

### **G. Why these approaches matter**

They reduce dependence on expensive manual annotation and make large unlabeled datasets useful for representation learning.

## **11.13 — Model Evaluation, Validation, and Selection**

A model must be evaluated on data that was not used to fit it.

Training performance alone is not sufficient evidence of generalization.

### **A. Dataset splitting**

Common split:

- Training set.
- Validation set.
- Test set.

**Training:** Model parameter estimation.

**Validation:** Hyperparameter tuning and model selection.

**Test:** Final unbiased evaluation, provided it remains untouched during development.

### **B. Holdout validation**

A dataset is divided into separate subsets.

This is simple and computationally efficient, but results can be sensitive to the split.

### **C. K-fold cross-validation**

The dataset is divided into \\(K\\) folds.

Each fold is used once for validation while the remaining folds are used for training.

\\[ CV=\frac{1}{K}\sum\_{k=1}^{K}M_k \\]

Where \\(M_k\\) is the metric from fold \\(k\\).

### **D. Stratified cross-validation**

Maintains approximate class proportions across folds.

Useful for imbalanced classification.

### **E. Time-series validation**

Random splitting can leak future information into training.

Use chronological splitting or rolling-origin evaluation.

### **F. Nested cross-validation**

Separates hyperparameter selection from model performance estimation.

It uses:

- Inner loop for model selection.
- Outer loop for performance evaluation.

### **G. Model selection criteria**

Consider:

- Predictive performance.
- Generalization.
- Calibration.
- Interpretability.
- Training time.
- Inference latency.
- Memory consumption.
- Operational cost.
- Robustness.
- Fairness.

### **H. Threshold optimization**

A classifier's threshold should reflect the application.

For fraud detection, missing fraudulent activity may have a different cost from incorrectly blocking legitimate transactions.

Therefore, threshold selection should consider expected business or operational cost rather than accuracy alone.

## **11.14 — Generalization, Regularization, Bias-Variance, and Learning Theory**

A central challenge in ML is achieving good performance on unseen observations.

### **A. Underfitting**

A model is too simple to capture the relevant structure.

Characteristics:

- High training error.
- High validation error.
- Insufficient model capacity.

### **B. Overfitting**

A model learns training-specific patterns, including noise.

Characteristics:

- Very low training error.
- High validation error.
- Poor generalization.

### **C. Bias-variance decomposition**

For squared-error prediction under standard assumptions:

\\[ \mathbb E[(\hat f(x)-f(x))^2] = Bias^2+Variance+Noise \\]

- Bias: Error from simplifying assumptions.
- Variance: Sensitivity to training-data variation.
- Noise: Irreducible uncertainty.

### **D. Regularization**

Regularization constrains model complexity.

Methods:

- L1 penalty.
- L2 penalty.
- Elastic Net.
- Early stopping.
- Tree pruning.
- Feature selection.
- Dropout in neural networks.
- Data augmentation in appropriate settings.

### **E. Empirical risk minimization**

\\[ R\_{emp}(f)= \frac{1}{n}\sum\_{i=1}^{n} L(f(x_i),y_i) \\]

The model minimizes empirical loss on training data.

However, low empirical risk does not guarantee low true risk.

### **F. Structural risk minimization**

Structural Risk Minimization considers a balance between empirical error and model complexity.

It provides a conceptual basis for regularization and generalization control.

### **G. Learning curves**

Learning curves compare training and validation performance as the number of training observations increases.

They help diagnose:

- High bias.
- High variance.
- Data scarcity.
- Potential benefits of additional training examples.

### **H. Generalization bounds**

Statistical learning theory studies conditions under which empirical performance provides information about expected performance.

Important concepts:

- PAC learning.
- VC dimension.
- Rademacher complexity.
- Sample complexity.
- Uniform convergence.
- Stability.

These ideas help explain why model capacity, sample size, and complexity control matter.

## **11.15 — Interpretability, Feature Importance, and Error Analysis**

A predictive model should be understood in the context of its intended application.

Interpretability helps identify how predictions are produced, where models fail, and whether outputs are reasonable.

### **A. Model interpretability categories**

**Intrinsic interpretability**

The model structure is comparatively easy to understand.

Examples:

- Linear regression.
- Logistic regression.
- Small decision trees.

**Post-hoc interpretability**

Additional methods explain a model after training.

Examples:

- SHAP.
- LIME.
- Partial Dependence Plots.
- Individual Conditional Expectation.
- Permutation importance.

### **B. Feature importance**

Feature importance estimates how much features contribute to model behavior or performance.

Different methods answer different questions.

For example:

- Impurity-based importance measures tree split contributions.
- Permutation importance measures performance change after feature shuffling.
- SHAP provides feature attribution under a specified explanation framework.

Feature importance does not automatically establish causality.

### **C. SHAP**

SHapley Additive exPlanations uses concepts from cooperative game theory to attribute a prediction among input features.

A simplified representation:

\\[ f(x)=\phi_0+\sum\_{i=1}^{M}\phi_i \\]

Where:

- \\(\phi_0\\): Baseline prediction.
- \\(\phi_i\\): Attribution for feature \\(i\\).

### **D. LIME**

Local Interpretable Model-Agnostic Explanations approximates a complex model locally using a simpler interpretable model.

It explains behavior around a selected observation rather than describing the entire model.

### **E. Error analysis**

Investigate:

- False positives.
- False negatives.
- Residual distributions.
- Subgroup performance.
- Temporal performance.
- Geographic performance.
- Extreme cases.
- Calibration errors.

### **F. Residual analysis**

For regression:

\\[ e_i=y_i-\hat y_i \\]

Examine residuals for:

- Patterns.
- Heteroscedasticity.
- Autocorrelation.
- Outliers.
- Systematic bias.
- Nonlinear structure.

### **G. Model limitations**

An explanation does not prove a model is correct, fair, causal, or safe.

Interpretability should be combined with validation, robustness testing, domain knowledge, and appropriate governance.

## **11.16 — Modern Research: AutoML, Online Learning, Continual Learning, and Hybrid Machine-Learning Systems**

Classical machine learning continues to evolve through automation, scalable optimization, adaptive learning, and integration with domain-specific systems.

### **A. Automated Machine Learning**

AutoML automates parts of the model-development lifecycle:

- Preprocessing.
- Feature selection.
- Algorithm selection.
- Hyperparameter optimization.
- Ensemble construction.
- Model evaluation.

Examples:

- Auto-sklearn.
- H2O AutoML.
- FLAML.
- TPOT.
- AutoGluon.

AutoML can accelerate experimentation but still requires correct problem formulation, valid evaluation, and domain review.

### **B. Hyperparameter optimization**

Important methods:

**Grid search:** Evaluates a predefined parameter grid.

**Random search:** Samples parameter combinations.

**Bayesian optimization:** Uses a probabilistic model to guide the search.

**Successive halving:** Allocates resources adaptively, eliminating weaker candidates early.

### **C. Online learning**

Online learning updates models incrementally as new observations arrive.

Important applications:

- Streaming transactions.
- Network traffic.
- Industrial sensors.
- Adaptive recommendations.

Challenges include:

- Concept drift.
- Delayed labels.
- Feedback loops.
- Data quality.
- Model stability.

### **D. Concept drift**

Concept drift occurs when the relationship between inputs and targets changes over time.

Types include:

- Sudden drift.
- Gradual drift.
- Incremental drift.
- Recurring drift.

Monitoring and adaptation strategies include:

- Statistical drift detection.
- Sliding windows.
- Periodic retraining.
- Adaptive ensembles.
- Drift-aware validation.

### **E. Continual learning**

Continual learning attempts to acquire new knowledge without losing previously learned capabilities.

A major challenge is catastrophic forgetting.

Research approaches include:

- Replay-based methods.
- Regularization-based methods.
- Parameter isolation.
- Dynamic architectures.
- Memory-based learning.

### **F. Hybrid machine learning**

Hybrid systems combine multiple modeling paradigms.

Examples:

- Statistical models plus tree ensembles.
- Physics-based models plus ML.
- Rule systems plus probabilistic classifiers.
- Causal models plus predictive ML.
- Optimization plus machine-learning predictions.

For energy systems, a hybrid approach might combine physical battery constraints with ML-based demand forecasts and optimization-based control.

### **G. Emerging directions**

| Research area             | Focus                                                |
| ------------------------- | ---------------------------------------------------- |
| Causal ML                 | Learning treatment effects and causal structure      |
| Federated ML              | Learning across decentralized datasets               |
| Privacy-preserving ML     | Limiting information exposure                        |
| Explainable ML            | Understanding model behavior                         |
| Robust ML                 | Resilience to distribution shifts and perturbations  |
| Graph ML                  | Learning from relational structures                  |
| Tabular foundation models | Pretrained learning for structured data              |
| Automated scientific ML   | Assisting scientific discovery                       |
| Green ML                  | Reducing computational and energy costs              |
| Hybrid AI                 | Combining symbolic, statistical, and learned systems |

# **Chapter 11 — Algorithm Selection Reference**

The best algorithm depends on data structure, prediction requirements, interpretability, computational constraints, and validation results.

| Problem                      | Strong starting candidates                          |
| ---------------------------- | --------------------------------------------------- |
| Numerical regression         | Linear regression, Random Forest, Gradient Boosting |
| Binary classification        | Logistic regression, Random Forest, XGBoost         |
| Multiclass classification    | Logistic regression, SVM, tree ensembles            |
| High-dimensional sparse data | Linear models, Naive Bayes                          |
| Nonlinear classification     | SVM with RBF kernel, boosting                       |
| Customer segmentation        | K-means, GMM, HDBSCAN                               |
| Anomaly detection            | Isolation Forest, LOF, One-Class SVM                |
| Dimensionality reduction     | PCA, UMAP                                           |
| Association mining           | Apriori, FP-Growth                                  |
| Large-scale tabular learning | LightGBM, XGBoost, CatBoost                         |
| Incremental learning         | SGD-based estimators, online algorithms             |

These are starting points, not universal winners. Benchmark against a simple baseline using an evaluation design appropriate to the data.

# **Practical Machine-Learning Technology Ecosystem**

**Core numerical and statistical libraries**

NumPy

Pandas

Polars

SciPy

Statsmodels

**Classical ML**

Scikit-learn

XGBoost

LightGBM

CatBoost

Imbalanced-learn

**Optimization and experimentation**

Optuna

Hyperopt

Ray Tune

MLflow

Weights & Biases

**Interpretability and explainability**

SHAP

LIME

ELI5

InterpretML

**Automated ML**

AutoGluon

FLAML

Auto-sklearn

H2O AutoML

**Scientific experimentation**

JupyterLab

Matplotlib

Seaborn

Plotly

# **Applied Reference Projects**

These projects combine the chapter's concepts into practical learning exercises.

| Project                        | ML techniques                                | Main evaluation                 |
| ------------------------------ | -------------------------------------------- | ------------------------------- |
| Payment fraud detection        | Logistic regression, Random Forest, boosting | Precision, recall, PR-AUC       |
| Transaction latency prediction | Linear regression, Random Forest, boosting   | MAE, RMSE                       |
| Merchant segmentation          | K-means, GMM, HDBSCAN                        | Silhouette, domain usefulness   |
| Energy demand prediction       | Regression, tree ensembles                   | MAE, RMSE, temporal validation  |
| Network anomaly detection      | Isolation Forest, clustering                 | Detection quality, false alarms |
| Sensor failure classification  | SVM, Random Forest                           | Recall, F1, calibration         |
| Customer purchase patterns     | Apriori, FP-Growth                           | Support, confidence, lift       |

## **Chapter 11 — Progress**

**Classical Machine Learning**

# **16 / 16**

Chapter completed

All 16 sections completed.

## **Next — Chapter 12: Advanced Statistical and Bayesian Learning**

This chapter moves beyond conventional machine-learning algorithms into probabilistic modeling, Bayesian inference, statistical learning theory, and uncertainty-aware prediction.

1. Foundations of advanced statistical learning.
2. Frequentist and Bayesian statistical perspectives.
3. Bayesian inference and posterior computation.
4. Prior distributions and hierarchical modeling.
5. Bayesian regression and classification.
6. Generalized Linear Models and advanced regression.
7. Generalized Additive Models and nonparametric regression.
8. Gaussian Processes and probabilistic function modeling.
9. Probabilistic graphical models and Bayesian networks.
10. Hidden Markov Models and latent-variable models.
11. Expectation-Maximization and latent-variable estimation.
12. Approximate Bayesian inference and variational methods.
13. Markov Chain Monte Carlo and sampling algorithms.
14. Uncertainty quantification, calibration, and decision theory.
15. Statistical learning theory and advanced generalization.
16. Modern research: probabilistic programming, Bayesian deep learning, and uncertainty-aware AI.