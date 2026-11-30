# Chapter 21 — Learning Probabilistic Models

**Course:** CAI 4002 — Introduction to Artificial Intelligence (USF Fall 2026)

**Sections:** 21.3.1 Unsupervised Clustering: Learning Mixtures of Gaussians (pp. 789–791), concept connection.

**Class notes:** *Day 12 — Intro to Machine Learning*, slide 39 · *Day 13 — Clustering & Perceptron & Logistic Regression*, slides 9–19. See [Chapter 19](chapter-19-learning-from-examples.md) for supervised k-nearest neighbors and linear classifiers.

## Days 12–13 — k-Means Clustering

### 1. Clustering and Its Objective

> **Definition (Clustering).** Group unlabeled examples according to similarity, so that examples within a group are relatively close under a chosen representation and distance measure.

In **k-means**, choose $k$ centers and assign each point to its nearest center. The lecture's objective is the sum of squared Euclidean distances from points to their assigned centers:

$$
J=\sum_{i=1}^{k}\sum_{x\in C_i}\lVert x-c_i\rVert^2.
$$

Here $C_i$ is cluster $i$ and $c_i$ is its centroid. The centroid is the mean of its assigned points, not necessarily a point in the data. Squaring penalizes large distances more heavily. Choice of features and their scales affects the result; large-magnitude features can dominate distance.

### 2. Alternating Assignments and Centers

1. Choose $k$ and initialize $k$ centers, often randomly.
2. Assign each point to its nearest current center.
3. Replace each nonempty cluster's center by the mean of its assigned points.
4. Repeat assignment and update until assignments or centers stop changing, or another stopping condition is met.

For fixed centers, nearest-center assignment does not increase the objective; for fixed nonempty assignments, their means minimize squared distance. Standard k-means converges to a stable assignment with suitable tie handling; initialization can lead to different local solutions rather than the global minimum. An empty cluster has no mean, so it needs separate handling, such as reinitializing its center; the chosen handling and stopping rule affect convergence. Several initializations can improve the chance of a lower objective. The algorithm requires $k$ in advance and is sensitive to outliers and feature scaling.

### 3. k-Means versus k-NN and Probabilistic Clustering

| | k-means | k-nearest neighbors |
|---|---|---|
| Setting | unsupervised: no class labels | supervised: labeled training examples |
| Meaning of $k$ | number of clusters | number of neighbors considered |
| Operation | alternate point assignments and centroid updates | predict a query from nearby examples |
| Output | cluster assignments and centers | predicted class or value |

The textbook's Gaussian-mixture clustering instead models each group as a probability distribution. Its expectation–maximization procedure alternates **soft** probabilities of component membership with weighted parameter updates. k-means uses **hard** nearest-center assignments and means; it is not itself the same as fitting an unrestricted Gaussian mixture. Neither automatically determines the true number of groups.

## Quick Reference

| Term | Meaning |
|---|---|
| Cluster | group of similar unlabeled examples |
| Centroid | mean of the points assigned to a cluster |
| k-means objective | sum of squared distances to assigned centers |
| Assignment step | give each point to its nearest center |
| Update step | move each nonempty center to its assigned points' mean |
| Local solution | stable result that need not be the global minimum |
| k in k-means / k-NN | cluster count / neighbor count |
| Hard / soft membership | a single assigned cluster / probabilities across components |
