# Machine Learning (IN2064): Introduction

**TUM Data Analytics and Machine Learning — Lecture 1**  
**Source:** `introduction.pdf` — Lecture 1, Winter Term 2026/2027 (slides 1–27).

## 1. Why machine learning appears everywhere

The slides introduce machine learning through examples from many areas:

| Area | Slide examples |
|---|---|
| Natural language processing | Code assistants, chat systems, and language understanding |
| Image and video generation | Generated images and visual content |
| Game playing | Board games, video games, and learned game strategies |
| Web, ads, and recommendations | Personalized content, advertising, and recommendations |
| Data science | Turning data into models and actionable insight |
| Physics, biology, and medicine | Scientific measurements, biological images, and medical analysis |

The common point is that computer vision, natural language processing, recommender systems, computational advertising, robotics, artificial intelligence, data science, bioinformatics, and many other fields use machine learning.

## 2. What is machine learning?

The lecture uses transaction screening as a simple example: classify transactions as **legitimate** or **fraudulent**.

- A **rule-based approach** uses rules handcrafted by human experts.
- **Machine learning** learns from data and uses the learned model to make decisions or predictions.

The distinction is about where the decision procedure comes from: it is manually written in the first case and learned from examples in the second.

**Figure 1: Rule-based screening versus learning from data** (Lecture 1, slide 11)

<p align="center"><img src="./images/ml_definition.png" alt="Rule-based screening versus learning from data" width="700"></p>

## 3. A data-science workflow

The slides show data science as an iterative process rather than a one-way sequence:

1. Start from a **question** and collect or identify the relevant **data**.
2. **Wrangle** and **clean** the data.
3. **Explore** the data to understand what it contains.
4. **Pre-process** it into a form suitable for modeling.
5. Build a **model**.
6. **Validate** the model.
7. **Tell the story** and turn the result into an **actionable insight**.

The arrows in the diagram emphasize iteration: exploration, preprocessing, modeling, and validation can send us back to earlier steps when the result is not yet satisfactory.

**Figure 2: Data-science workflow from question to actionable insight** (Lecture 1, slide 6)

<p align="center"><img src="./images/data_science_workflow.png" alt="Data-science workflow from question to actionable insight" width="700"></p>

## 4. Main types of machine-learning problems

The taxonomy in the slides groups machine learning into several families. The most important split for this lecture is between **supervised** and **unsupervised** learning, but the course also introduces reinforcement, semi-supervised, active, meta-, and ranking problems.

**Figure 3: Taxonomy of machine-learning problem types** (Lecture 1, slide 12)

<p align="center"><img src="./images/types_of_ml_problems.png" alt="Taxonomy of machine-learning problem types" width="520"></p>

| Problem family | Central idea in the slides | Typical tasks or examples |
|---|---|---|
| **Supervised learning** | Learn a relationship from inputs with corresponding targets. | Classification and regression |
| **Unsupervised learning** | Find structure in data without target labels. | Clustering, dimensionality reduction, generative modeling, topic models |
| **Reinforcement learning** | Learn by interacting with a dynamic environment. | Maximize rewards from desirable actions |
| **Semi-supervised learning** | Combine lots of unlabeled data with a few labeled examples. | Further prediction tasks |
| **Active learning** | Obtain labels by querying an oracle. | Learn while selecting which examples to label |
| **Learning to learn / meta-learning** | Construct better models for machine learning itself. | Operates one level above standard ML methods |
| **Learning to rank** | Decide which items are relevant for a query. | Web search, Netflix, and ad placement |

## 5. Supervised learning

In supervised learning, we observe training inputs and their corresponding targets:

$$
\mathbf{X}_{\mathrm{train}}=\{\mathbf{x}_1,\ldots,\mathbf{x}_N\}\subseteq\mathcal{X},
\qquad
\mathbf{y}_{\mathrm{train}}=\{y_1,\ldots,y_N\}\subseteq\mathcal{Y}.
$$

The goal is to find a function $f$ that generalizes the relationship between inputs and targets:

$$
f:\mathcal{X}\to\mathcal{Y},
\qquad
f(\mathbf{x}_i)\approx y_i.
$$

Once learned, $f$ is applied to the test inputs $\mathbf{X}_{\mathrm{test}}$:

$$
\widehat{\mathbf{y}}_{\mathrm{test}}
=f(\mathbf{X}_{\mathrm{test}}).
$$

The logic is therefore **training data → model → predictions on test data**. The model is learned from $\mathbf{X}_{\mathrm{train}}$ and $\mathbf{y}_{\mathrm{train}}$; the test inputs are then passed through the learned function.

**Figure 4: Supervised-learning training/test workflow** (Lecture 1, slide 13)

<p align="center"><img src="./images/supervised_workflow.png" alt="Supervised-learning training and test workflow" width="700"></p>

### Classification

If the targets $y_i$ represent **categories**, the supervised-learning problem is called classification. Examples from the slides include:

- handwritten digit recognition,
- transaction classification such as fraud versus valid,
- object classification such as cat, dog, or hotdog, and
- cancer detection.

### Regression

If the targets $y_i$ are **continuous numbers**, the problem is called regression. The slides list:

- stock-market prediction,
- demand forecasting,
- user-involvement measurement, and
- revenue analysis.

## 6. Unsupervised learning

Unsupervised learning finds structure in **unlabeled data**. There are no target values $y_i$ supplied for the model to reproduce.

### Clustering and dimensionality reduction

- **Clustering:** group similar objects together.
- **Dimensionality reduction:** project high-dimensional data into a lower-dimensional representation.

**Figure 5: Clustering and dimensionality-reduction examples** (Lecture 1, slide 16)

<p align="center"><img src="./images/unsupervised_tasks.png" alt="Clustering and dimensionality-reduction examples" width="700"></p>

### Generative modeling and topic models

- **Generative modeling:** (controllably) generate new “realistic” data.
- **Topic models:** discover hidden semantic structures in text.

**Figure 6: Generative modeling and topic-model examples** (Lecture 1, slide 17)

<p align="center"><img src="./images/generative_and_topic_models.png" alt="Generative modeling and topic-model examples" width="700"></p>
