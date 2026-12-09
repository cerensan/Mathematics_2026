## Exercise 13. Fundamental Trigonometric Limit

Using the fundamental trigonometric limit

$$
\lim_{u\to 0}\frac{\sin u}{u}=1,
$$

compute both of the following limits:

**1.**

$$
\lim_{x\to 0}\frac{\sin 5x}{x}
$$

**2.**

$$
\lim_{x\to 0}\frac{\sin 2x}{\sin 3x}
$$

Reduce each expression to the given fundamental trigonometric limit and explain the transformations used.

### Solution

**1. First limit:**

$$
\lim_{x\to 0}\frac{\sin 5x}{x}
$$

We multiply and divide by $5$:

$$
=
5\lim_{x\to 0}\frac{\sin 5x}{5x}.
$$

Using the substitution $u=5x$, as $x\to 0$, we have $u\to 0$.

Therefore,

$$
=
5\lim_{u\to 0}\frac{\sin u}{u}
$$

$$
=5\cdot 1=5.
$$

**2. Second limit:**

$$
\lim_{x\to 0}\frac{\sin 2x}{\sin 3x}
$$

We rewrite the expression by introducing the required arguments in the denominators:

$$
=
\lim_{x\to 0}
\left(
\frac{\sin 2x}{2x}
\cdot
\frac{3x}{\sin 3x}
\cdot
\frac{2}{3}
\right).
$$

Using the fundamental trigonometric limit for both factors:

$$
=
1\cdot 1\cdot\frac{2}{3}.
$$

Therefore,

$$
=\frac{2}{3}.
$$

### Final Answers

$$
\boxed{
\lim_{x\to 0}\frac{\sin 5x}{x}=5
}
$$

$$
\boxed{
\lim_{x\to 0}\frac{\sin 2x}{\sin 3x}=\frac{2}{3}
}
$$

### Explanation

Both limits are reduced to the fundamental trigonometric limit:

$$
\lim_{u\to 0}\frac{\sin u}{u}=1.
$$

In the first limit, we introduce $5x$ in the denominator by multiplying and dividing by $5$.

In the second limit, we rewrite the expression as a product of two factors that approach $1$, multiplied by the constant $\frac{2}{3}$.