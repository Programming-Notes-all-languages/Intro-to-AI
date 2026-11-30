# Chapter 19 — Learning from Examples

**Course:** CAI 4002 — Introduction to Artificial Intelligence (USF Fall 2026)

**Sections:** 19.1–19.2 Forms of Learning and Supervised Learning (pp. 669–675) · 19.4 Model Selection and Optimization (pp. 683–689), selections · 19.6 Linear Regression and Classification (pp. 695–704), selections · 19.7.1 Nearest-Neighbor Models (pp. 704–706), selections.

**Class notes:** *Day 12 — Intro to Machine Learning*, slides 29–45 · *Day 13 — Clustering & Perceptron & Logistic Regression*, slides 3–8 and 20–84. See [Chapter 21](chapter-21-learning-probabilistic-models.md) for k-means and [Chapter 23](chapter-23-reinforcement-learning.md) for reinforcement learning and its least-squares connection.

## Days 12–13 — Learning from Data

### 1. Learning Tasks

> **Definition (Machine learning).** Improving a model or behavior using observations or experience, rather than specifying every case by hand.

A model can learn parameter values, structure, or hidden groupings. Generalization to unseen inputs depends on how well the training data represent future cases; past patterns need not persist.

| Learning setting | Feedback | Typical goal |
|---|---|---|
| Supervised | input–output pairs | predict the label or value for a new input |
| Unsupervised | unlabeled inputs | discover structure, clusters, representations, or a data-generating model |
| Semi-supervised | a small labeled set plus unlabeled inputs | use both to improve learning |
| Reinforcement | rewards from interaction | learn behavior that earns cumulative reward |

**Classification** predicts a discrete class, such as spam or ham, a digit, or a diagnosis. **Regression** predicts a continuous numeric value. A feature is a measurable input property: email words and sender information, or image pixels and shape properties. Training examples give a learner evidence about a target function; the learned hypothesis need not match it exactly.

### 2. Parametric Models and k-Nearest Neighbors

A **parametric** model summarizes its learned hypothesis with a fixed number of parameters for a fixed input representation. A **nonparametric** model is not constrained to a fixed-size parameterization as the data grow; it may retain training examples. Nonparametric does not mean it has no settings or cannot learn parameters.

> **Definition (k-nearest neighbors, k-NN).** For a query, find the $k$ closest labeled training examples and predict the majority class; for regression, their mean is one possible prediction.

Distance and feature scaling matter: a large-scale feature can dominate Euclidean distance. Small $k$ can follow noise closely; large $k$ smooths predictions and can underfit. Choose $k$ and the distance measure using validation data. Ties need a consistent rule; odd $k$ avoids a two-class voting tie, not every multiclass tie. Unlike k-means, k-NN is supervised and uses neighbors at prediction time; their two meanings of $k$ differ.

### 3. Linear Classifiers

For a feature vector $f(x)$, a binary classifier assigns a score using weights $w$ and bias $b$:

$$
z=w\cdot f(x)+b,\qquad \widehat{y}=\begin{cases}+1 & z>0,\\ -1 & z<0.\end{cases}
$$

Choose a consistent tie rule for $z=0$. The boundary $z=0$ is a line in two feature dimensions and a hyperplane in higher dimensions. A constant feature equal to 1 incorporates the bias into the weight vector. Weights indicate how features affect the score; the decision depends on their combined weighted sum, not one feature in isolation.

For several classes, give each class $c$ a weight vector and predict the class with the highest score:

$$
s_c(x)=w_c\cdot f(x),\qquad \widehat{y}=\arg\max_c s_c(x).
$$

A linear boundary in feature space need not be linear in the original inputs if the features themselves are nonlinear.

### 4. Perceptron Learning

> **Definition (Perceptron).** A linear threshold classifier trained by adjusting weights when a training example is misclassified.

For binary labels $y\in\lbrace -1,+1\rbrace$, start with weights zero and repeatedly predict examples. If the prediction is wrong, update using a positive learning rate $\alpha$; otherwise leave the weights unchanged:

$$
w\leftarrow w+\alpha y f(x).
$$

Include the constant feature in $f$ to update the bias too. Adding a positive example's features raises its score; subtracting a negative example's features lowers it. The lecture uses unit-size updates; the textbook also gives a different-looking rule for labels 0 and 1, so do not mix label conventions.

For a multiclass mistake with true class $y$ and predicted class $\widehat{y}$, raise the true score and lower the mistaken score:

$$
w_y\leftarrow w_y+\alpha f(x),\qquad w_{\widehat{y}}\leftarrow w_{\widehat{y}}-\alpha f(x).
$$

If a finite binary training set is linearly separable, the standard perceptron makes finitely many mistakes with a fixed positive learning rate; its mistake bound depends on feature magnitudes and separation margin. It need not find a maximum-margin separator. With nonseparable or noisy data, weights can keep changing; averaging weights can help. More passes are not automatically better: select training duration using held-out performance to limit overfitting.

### 5. Logistic Regression and Softmax

A perceptron makes a hard decision; logistic regression turns the linear score into a smooth estimated class probability:

$$
P(y=+1\mid x;w)=\sigma(z)=\frac{1}{1+e^{-z}},\qquad P(y=-1\mid x;w)=1-\sigma(z).
$$

At $z=0$, both probabilities are 0.5; as the score grows positive or negative, the corresponding probability approaches 1 or 0. The **odds**, not the probability itself, grow exponentially with the score. Thresholding at 0.5 gives a linear decision boundary. Probabilities are model estimates, not guaranteed calibrated confidence.

For multiclass scores, **softmax** exponentiates and normalizes across classes:

$$
P(y=c\mid x;W)=\frac{e^{s_c(x)}}{\sum_j e^{s_j(x)}}.
$$

The probabilities sum to 1, and the largest score has the largest probability. Binary softmax reduces to a sigmoid of the difference between the two class scores. Logistic regression can be used with nonseparable data, but no linear boundary can perfectly separate a nonseparable training set.

The lecture chooses weights by **maximum conditional likelihood**, equivalently maximizing the sum of log probabilities of the observed labels (or minimizing cross-entropy):

$$
\ell(W)=\sum_{i=1}^{N}\log P(y_i\mid x_i;W).
$$

The textbook illustrates a squared-error objective for logistic regression; its gradient includes an extra sigmoid-derivative factor. Do not substitute that update for the lecture's log-likelihood gradient.

### 6. Gradient Optimization

The gradient is the vector of partial derivatives and points in the local steepest-increase direction for the usual Euclidean geometry. Gradient **ascent** increases an objective; gradient **descent** decreases a loss:

$$
W\leftarrow W+\alpha\nabla_W\ell(W),\qquad
W\leftarrow W-\alpha\nabla_W L(W).
$$

The learning rate $\alpha$ controls step size: too large can overshoot or destabilize; too small can make progress slow. Batch updates use all examples, stochastic updates use one randomly chosen example, and mini-batch updates use a subset. Mini-batches can exploit parallel computation, but their gradients vary with the sample.

For one example, the multiclass log-likelihood gradient for class $c$ is:

$$
\nabla_{w_c}\log P(y\mid x;W)=\left[\mathbf{1}(y=c)-P(c\mid x;W)\right]f(x).
$$

Thus ascent adds the features to the true class and subtracts them from **every** class in proportion to its predicted probability. Compare with the multiclass perceptron, which updates only on a wrong prediction and changes the true and predicted classes. Full-batch ascent sums the per-example gradients. A differentiable objective alone does not guarantee that arbitrary step sizes converge, and unregularized logistic regression on separable data may have no finite maximum-likelihood weights.

## Quick Reference

| Term | Meaning |
|---|---|
| Classification / regression | discrete label / continuous value |
| Supervised / unsupervised | labeled examples / unlabeled input structure |
| Parametric / nonparametric | fixed-size parameterization / capacity not bounded by a fixed parameter count |
| k-NN | predict from nearby labeled examples; $k$ counts neighbors |
| Linear boundary | points where the weighted feature score is zero |
| Binary perceptron | on a mistake add $\alpha y f(x)$ to the weights |
| Multiclass perceptron | promote true class and demote predicted class on mistakes |
| Sigmoid / softmax | map binary score / multiclass scores to probabilities |
| Log likelihood | sum of log probabilities assigned to observed labels |
| Gradient ascent / descent | step up an objective / down a loss |
| Batch / stochastic / mini-batch | use all / one / a subset of examples per update |
