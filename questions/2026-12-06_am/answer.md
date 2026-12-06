# Answer: Indicator Regression: Fitted Probabilities Sum to One

## Key Idea / Intuition

Least squares is **linear in the response**. Summing the $K$ separate regressions therefore gives the regression of the summed response. Every row of $\mathbf{Y}$ is one-hot, so that summed response is the constant vector $\mathbf{1}$. Regressing a constant on a model that contains an intercept reproduces that constant exactly, at every input $x$.

Nothing in this argument forces each individual $\hat f_k$ to stay in $[0,1]$. The fitted values are linear functions of $x$, and a linear function cannot stay between $0$ and $1$ everywhere. So the outputs behave like probabilities in their sum but not in their individual values.

---

## Formal Proof / Solution

### Part 1: the sum is identically $1$

Let $\mathbf{1}_K\in\mathbb{R}^K$ and $\mathbf{1}_N\in\mathbb{R}^N$ be all-ones vectors.

- Each row of $\mathbf{Y}$ has exactly one $1$, so
$$\mathbf{Y}\mathbf{1}_K=\mathbf{1}_N.$$
- The first column of $\mathbf{X}$ is $\mathbf{1}_N$, so
$$\mathbf{1}_N=\mathbf{X}e_1, \qquad e_1=(1,0,\dots,0)^\top\in\mathbb{R}^{p+1}.$$

Combining these two facts:
$$
\hat{\mathbf{B}}\mathbf{1}_K=(\mathbf{X}^\top\mathbf{X})^{-1}\mathbf{X}^\top\mathbf{Y}\mathbf{1}_K
=(\mathbf{X}^\top\mathbf{X})^{-1}\mathbf{X}^\top\mathbf{X}\,e_1=e_1 .
$$
Hence, for any $x\in\mathbb{R}^p$,
$$
\sum_{k=1}^K\hat f_k(x)=(1,x^\top)\,\hat{\mathbf{B}}\,\mathbf{1}_K=(1,x^\top)\,e_1=1. \qquad\blacksquare
$$

In words, the coefficient vector of the summed regression is "intercept $=1$, all slopes $=0$." That is the exact fit to the constant response $1$.

**Remark.** The proof only uses that $\mathbf{1}_N$ lies in the column space of $\mathbf{X}$. For example, a full one-hot encoding of a categorical predictor with no separate intercept also works. More generally, any linear smoother $\hat{\mathbf y}=\mathbf{S}\mathbf y$ that reproduces constants ($\mathbf{S}\mathbf 1=\mathbf 1$) gives fitted class scores summing to $1$. A Nadaraya–Watson kernel smoother is one example.

### Part 2: without an intercept the identity fails

Take $p=1$, no intercept, and two training points:

- $x=1$ in class 1,
- $x=2$ in class 2.

Then
$$\mathbf{X}=\begin{pmatrix}1\\2\end{pmatrix},\qquad \mathbf{Y}=\begin{pmatrix}1&0\\0&1\end{pmatrix},$$
and
$$\hat{\mathbf{B}}=\frac{1}{5}\,(1,\;2).$$
Therefore
$$\hat f_1(x)+\hat f_2(x)=\frac{x}{5}+\frac{2x}{5}=\frac{3x}{5},$$
which equals $1$ only at $x=5/3$. A line through the origin cannot represent the constant $1$, so the argument of Part 1 breaks down.

### Part 3: yes, individual fits can leave $[0,1]$, even on training data

Take $p=1$ with an intercept and three training points:

- $x=0$ in class 1,
- $x=1$ in class 1,
- $x=2$ in class 2.

The class-2 indicator response is $y=(0,0,1)$. Compute the simple linear regression:

- The means are $\bar x=1$ and $\bar y=\tfrac13$.
- The slope is
$$\hat\beta=\frac{\sum_i (x_i-\bar x)(y_i-\bar y)}{\sum_i (x_i-\bar x)^2}=\frac{(-1)(-\tfrac13)+0+(1)(\tfrac23)}{2}=\frac12 .$$

So
$$\hat f_2(x)=\tfrac13+\tfrac12(x-1).$$
At the training point $x=0$:
$$\hat f_2(0)=-\tfrac16<0,\qquad \hat f_1(0)=1-\hat f_2(0)=\tfrac76>1 .$$
The scores still sum to $1$, but they are not probabilities. Away from the data the problem is unavoidable: any non-constant linear $\hat f_k$ is unbounded on $\mathbb{R}$.

### Takeaway

Indicator regression produces scores that look like probabilities in aggregate but can individually be negative or exceed $1$. This rigidity is related to the *masking* problem in ESL §4.2: with $K\ge 3$ classes lined up along a direction, the middle class's linear fit can be dominated everywhere by the other two, so that class is never predicted. This is one motivation for LDA and logistic regression, which model class probabilities directly.
