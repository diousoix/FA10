**1. [7 points]** From past experience, a professor knows that the test score of a student taking her final examination is a random variable with mean $75$.

---

#### **a. (2 points)** Give an upper bound for the probability that a student's test score will exceed $85$.

Let $X$ be a student's test score. Since $X \geq 0$ and $E[X] = 75$, we can use Markov's Inequality, $P(X \geq a) \leq \dfrac{E[X]}{a}$, with $a = 85$:

$$
\begin{aligned}
P(X > 85) \leq P(X \geq 85) &\leq \dfrac{75}{85} \\[6pt]
&= \dfrac{15}{17} \approx 0.8824
\end{aligned}
$$

**Final Answer:** The upper bound is **$\dfrac{15}{17}$** (or about **$0.8824$**).

---

#### **b. (2 points)** Suppose, in addition, that the professor knows that the variance of a student's test score is equal to $25$. What can be said about the probability that a student will score between $65$ and $85$?

Here, $\mu = 75$ and $\sigma^2 = 25$, so the standard deviation is $\sigma = 5$. Using Chebyshev's Inequality, $P(|X - \mu| < k\sigma) \geq 1 - \dfrac{1}{k^2}$:

$$
\begin{aligned}
P(65 < X < 85) &= P(|X - 75| < 10) \\[6pt]
&= P(|X - 75| < 2(5)) \quad (k = 2) \\[6pt]
&\geq 1 - \dfrac{1}{2^2} \\[6pt]
&= 1 - \dfrac{1}{4} = \dfrac{3}{4} = 0.75
\end{aligned}
$$

**Final Answer:** The probability that a student scores between $65$ and $85$ is **at least $\dfrac{3}{4}$** (or **$0.75$**).

---

#### **c. (3 points)** How many students would have to take the examination to ensure with probability at least $.9$ that the class average would be within $5$ of $75$? Do not use the central limit theorem.

Let $\bar{X}_n$ be the class average for $n$ students. Assuming independent scores, we have $E[\bar{X}_n] = 75$ and $\text{Var}(\bar{X}_n) = \dfrac{25}{n}$. Applying Chebyshev's Inequality, $P(|\bar{X}_n - \mu| < \epsilon) \geq 1 - \dfrac{\text{Var}(\bar{X}_n)}{\epsilon^2}$, with $\epsilon = 5$:

$$
\begin{aligned}
P(|\bar{X}_n - 75| < 5) &\geq 1 - \dfrac{\frac{25}{n}}{5^2} \\[8pt]
&= 1 - \dfrac{25}{25n} \\[6pt]
&= 1 - \dfrac{1}{n}
\end{aligned}
$$

Now, set this probability to be at least $0.9$ and solve for $n$:

$$
\begin{aligned}
1 - \dfrac{1}{n} &\geq 0.9 \\[6pt]
0.1 &\geq \dfrac{1}{n} \\[6pt]
n &\geq 10
\end{aligned}
$$

**Final Answer:** At least **$10$ students** must take the examination.