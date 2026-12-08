# k-Nearest Neighbors (k-NN)

**TUM IN2064 — Machine Learning, Lecture 2**  
**Revision note based on the lecture slides**

## 1. Core idea

k-NN predicts the target of a new observation using nearby training observations.

The training set is

$$
\mathcal{D}=\{(\mathbf{x}_i,y_i)\}_{i=1}^{N},
\qquad \mathbf{x}_i\in\mathbb{R}^{D}.
$$

For classification, $y_i\in\{1,\ldots,C\}$ is a class label; for regression, $y_i$ is a real number. The method then:

- defines a distance measure,
- finds the nearest training points, and
- transfers information from those neighbors to the new point.

It therefore works for both classification and regression (Slide 4).

### 1-NN

For **1-nearest neighbor**, the new point receives the label (or value) of its single closest training sample. The resulting regions form a **Voronoi tessellation**: each training point owns the region in which it is the closest point. The boundary can follow individual training samples very closely, which the slides associate with poor generalization.

**Figure 1: 1-NN decision boundary** (slide 5)

<p align="center"><img src="./images/one_nn_boundary.png" alt="1-NN decision boundary" width="700"></p>

### k-NN classification by majority vote

Let $\mathcal{N}_k(\mathbf{x})$ denote the indices of the $k$ nearest training points to $\mathbf{x}$. For class $c$, the neighborhood vote can be written as

$$
p(y=c\mid \mathbf{x},k)
=\frac{1}{k}\sum_{i\in\mathcal{N}_k(\mathbf{x})} I(y_i=c),
$$

where the indicator is

$$
I(e)=
\begin{cases}
1,&\text{if }e\text{ is true},\\
0,&\text{if }e\text{ is false}.
\end{cases}
$$

The prediction is the class with the largest vote:

$$
\hat{y}=\arg\max_c p(y=c\mid\mathbf{x},k).
$$

The indicator counts neighbors belonging to class $c$; dividing by $k$ gives their relative frequency. The scores are nonnegative and sum to one over all classes, as required for a discrete probability mass function. Predict the mode of the neighbor labels. Using several neighbors is more robust to an erroneous training label than relying on one point (Slides 6–8).

### Distance-weighted classification

Instead of giving every neighbor the same vote, weight a neighbor by the inverse of its distance. With

$$
Z=\sum_{i\in\mathcal{N}_k(\mathbf{x})}\frac{1}{d(\mathbf{x},\mathbf{x}_i)},
$$

the weighted class score is

$$
p(y=c\mid\mathbf{x},k)
=\frac{1}{Z}\sum_{i\in\mathcal{N}_k(\mathbf{x})}
\frac{1}{d(\mathbf{x},\mathbf{x}_i)}I(y_i=c),
\qquad
\hat y=\arg\max_c p(y=c\mid\mathbf{x},k).
$$

Thus, closer neighbors have more influence. The normalization $Z$ is the sum of all neighbor weights; consequently, the class scores sum to one. The inverse-distance formula is defined for nonzero distances (Slide 8).

### k-NN regression

For regression, neighbor values are real numbers and the prediction is a distance-weighted mean:

$$
\hat y
=\frac{1}{Z}\sum_{i\in\mathcal{N}_k(\mathbf{x})}
\frac{1}{d(\mathbf{x},\mathbf{x}_i)}y_i.
$$

The normalization $Z$ is the same inverse-distance sum as above (Slide 9).

## 2. Choosing $k$: generalization and data splitting

$k$ is a **hyper-parameter**. The goal is not merely to fit the observed training points, but to perform well on unseen future data. Since future data is unavailable during model selection, split the data as shown below:

**Figure 2: Training / validation / learning / test split** (slide 12)

<p align="center"><img src="./images/train_validation_test_split.png" alt="Training, validation, learning, and test split" width="700"></p>

The full dataset is divided into a **learning set** $\mathcal{D}_L$ and a held-out **test set** $\mathcal{D}_t$. The learning set is divided into a **training set** $\mathcal{D}_T$ and a **validation set** $\mathcal{D}_V$.

The tuning procedure is:

1. Learn the model using $\mathcal{D}_T$.
2. Try different values of $k$ and evaluate them on $\mathcal{D}_V$.
3. Select the $k$ with the best predefined metric (for example, accuracy).
4. Report the final performance once on the untouched test set $\mathcal{D}_t$.

The validation set is for **choosing** $k$; the test set is for the final performance report.

**Figure 3: Validation accuracy versus the number of neighbors** (slide 13)

<p align="center"><img src="./images/validation_accuracy.png" alt="Validation accuracy versus the number of neighbors" width="700"></p>

In the slide example, the validation-accuracy curve is highest around $k=7$, so the selected value is $k=7$.

### 1-NN versus 3-NN

The two slide frames show the same training data with different neighborhood sizes:

| $k$ | What the slide illustrates |
|---|---|
| $1$ | A highly local boundary, equivalent to a Voronoi tessellation; individual samples can strongly affect the regions. |
| $3$ | A smoother boundary obtained from a majority vote over three neighbors; using multiple neighbors is more robust to training-set errors. |

**Figure 4: 3-NN decision boundary** (slide 10)

<p align="center"><img src="./images/three_nn_boundary.png" alt="3-NN decision boundary" width="700"></p>

## 3. Measuring classification performance

For binary classification, compare the **predicted** label with the **true** condition. The four outcomes are:

**Figure 5: Binary-classification outcomes** (slide 14)

<p align="center"><img src="./images/confusion_matrix.png" alt="Binary-classification outcomes" width="420"></p>

| Predicted label | True positive class ($y=1$) | True negative class ($y=0$) |
|---|---|---|
| $\hat y=1$ | TP (true positive) | FP (false positive) |
| $\hat y=0$ | FN (false negative) | TN (true negative) |

The slide defines the following metrics:

$$
\begin{aligned}
\text{Accuracy}\quad &\mathrm{acc}=\frac{TP+TN}{TP+TN+FP+FN},\\[2pt]
\text{Precision}\quad &\mathrm{prec}=\frac{TP}{TP+FP},\\[2pt]
\text{Sensitivity/Recall}\quad &\mathrm{rec}=\frac{TP}{TP+FN},\\[2pt]
\text{Specificity}\quad &\mathrm{tnr}=\frac{TN}{FP+TN},\\[2pt]
\text{False Negative Rate}\quad &\mathrm{fnr}=\frac{FN}{TP+FN},\\[2pt]
\text{False Positive Rate}\quad &\mathrm{fpr}=\frac{FP}{FP+TN},\\[2pt]
F_1\text{ score}\quad &f_1=\frac{2\,\mathrm{prec}\,\mathrm{rec}}{\mathrm{prec}+\mathrm{rec}}.
\end{aligned}
$$

Precision conditions on predicted positives: among the samples predicted positive, how many are actually positive? Recall conditions on actual positives: among the truly positive samples, how many did the classifier detect? Specificity similarly conditions on actual negatives. Consequently, $\mathrm{rec}+\mathrm{fnr}=1$ and $\mathrm{tnr}+\mathrm{fpr}=1$.

Precision and recall usually trade off: increasing one often decreases the other. Accuracy can be misleading when the classes are imbalanced, so the metric should match the task.

## 4. Distance measures

k-NN is flexible because the notion of “near” can be changed. For vectors $\mathbf{u}$ and $\mathbf{v}$, the slides give:

| Measure | Definition |
|---|---|
| Euclidean / $L_2$ | $\displaystyle d_{L_2}(\mathbf{u},\mathbf{v})=\sqrt{\sum_i (u_i-v_i)^2}$ |
| Manhattan / $L_1$ | $\displaystyle d_{L_1}(\mathbf{u},\mathbf{v})=\sum_i\lvert u_i-v_i\rvert$ |
| $L_\infty$ | $\displaystyle d_{L_\infty}(\mathbf{u},\mathbf{v})=\max_i\lvert u_i-v_i\rvert$ |
| Angle | $\displaystyle \cos\alpha=\frac{\mathbf{u}^{T}\mathbf{v}}{\lVert\mathbf{u}\rVert\,\lVert\mathbf{v}\rVert}$ |
| Mahalanobis | $\displaystyle d_{\Sigma}(\mathbf{u},\mathbf{v})=\sqrt{(\mathbf{u}-\mathbf{v})^{T}\Sigma^{-1}(\mathbf{u}-\mathbf{v})}$ |

The slide specifies a symmetric positive (semi-)definite $\Sigma$. The displayed inverse formula requires nonsingular $\Sigma$ (positive definite); a singular matrix has no ordinary inverse. The slides also list Hamming distance and edit distance as possible alternatives.

**Figure 6: Geometric comparison of $L_1$, $L_2$, $L_\infty$, and angle** (slide 16)

<p align="center"><img src="./images/distance_geometry.png" alt="Geometric comparison of L1, L2, Linfinity, and angle" width="385"></p>

## 5. Scaling features before measuring distance

Distance calculations are sensitive to feature units. In the slide example, one feature is on the order of meters and the other on the order of centimeters. With $k=1$, the larger-scale coordinate dominates the nearest-neighbor decision and produces distorted regions.

**Figure 7: Scaling issue when one feature has a much larger numerical scale** (slide 17)

<p align="center"><img src="./images/scaling_issue.png" alt="Scaling issue when one feature has a much larger numerical scale" width="700"></p>

A standard remedy is **data standardization**: transform each feature to zero mean and unit variance,

$$
x_{i,\mathrm{std}}=\frac{x_i-\mu_i}{\sigma_i}.
$$

The slides also connect standardization to Mahalanobis distance. If

$$
\Sigma=\mathrm{diag}(\sigma_1^2,\ldots,\sigma_n^2),
$$

with positive feature standard deviations, then the Mahalanobis distance is equivalent to Euclidean distance on standardized data. In fact,

$$
d_\Sigma^2(\mathbf{u},\mathbf{v})=\sum_{j=1}^{D}\frac{(u_j-v_j)^2}{\sigma_j^2}.
$$

Subtracting the same feature mean from both points cancels it, so the right-hand side is the squared Euclidean distance after standardization (Slide 18).

## 6. The curse of dimensionality

The slide uses a discrete input space with ten possible values per dimension and $N=20$ uniformly distributed samples:

- In the illustrated one-dimensional sample, the data cover **100%** of the input space.
- In the two-dimensional example, the same number of samples covers only **18%**.
- In the three-dimensional example, coverage falls to **2%**.

**Figure 8: The 1D, 2D, and 3D coverage illustration** (slide 19)

<p align="center"><img src="./images/curse_of_dimensionality.png" alt="The 1D, 2D, and 3D coverage illustration" width="420"></p>

These percentages describe the illustrated sample, not a guarantee for every random sample. With ten possible values per feature, there are $10^D$ distinct input configurations. As the number of features grows, the nearest neighbor becomes relatively far away. To maintain comparable coverage, the number of samples $N$ must grow exponentially with the number of features. This is a central limitation to consider when using k-NN on high-dimensional data.

## 7. Practical considerations

Naive k-NN is expensive in two ways:

- **Memory:** the entire training set must be stored, giving $O(N)$ storage for fixed feature dimension.
- **Inference:** a new point is compared with all training instances to find its nearest neighbors, giving $O(N)$ work in the slide's analysis.

Tree-based search structures, such as a **k-d tree**, can make nearest-neighbor search more efficient (possibly approximate). The additional tree-building computation is performed once.

**Figure 9: Tree-based nearest-neighbor search example** (slide 21)

<p align="center"><img src="./images/kd_tree_search.png" alt="Tree-based nearest-neighbor search example" width="420"></p>

## Exam checklist

1. Define a distance and identify the $k$ nearest training points.
2. For classification, use a majority vote or inverse-distance weighted vote; for regression, use a weighted mean.
3. Treat $k$ as a hyper-parameter: choose it on validation data and evaluate final performance on the test set.
4. Match the performance metric to the classification problem, especially when classes are imbalanced.
5. Check feature scales and standardize when necessary.
6. Remember that high dimensionality makes neighborhoods sparse and naive inference costly.

