## Exercise 13. Fundamental Trigonometric Limit

Using the fundamental limit

$$
\lim_{x\to 0}\frac{\sin x}{x}=1,
$$

we compute the following limits.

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

$$
=5\cdot 1=5.
$$

Therefore,

$$
\boxed{5}
$$

**2. Second limit:**

$$
\lim_{x\to 0}\frac{\sin 2x}{\sin 3x}
$$

We rewrite the expression:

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

Using the fundamental trigonometric limit:

$$
=1\cdot 1\cdot\frac{2}{3}.
$$

Therefore,

$$
\boxed{\frac{2}{3}}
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

Both limits are reduced to the fundamental trigonometric limit. The key idea is to transform the expressions so that the arguments of the sine functions also appear in the denominators.