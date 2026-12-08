## Exercise 14. A 0 / 0 Limit with Trigonometry

We need to compute

$$
\lim_{x\to 0}\frac{1-\cos x}{x^2}.
$$

We must justify the result without using l'Hôpital's rule.

### Solution

We use the trigonometric identity

$$
1-\cos x=2\sin^2\left(\frac{x}{2}\right).
$$

Substituting this identity:

$$
=
\lim_{x\to 0}
\frac{2\sin^2\left(\frac{x}{2}\right)}{x^2}.
$$

We rewrite the expression:

$$
=
\lim_{x\to 0}
\frac{1}{2}
\left(
\frac{\sin(x/2)}{x/2}
\right)^2.
$$

Using the fundamental trigonometric limit:

$$
\lim_{x\to 0}
\frac{\sin(x/2)}{x/2}=1.
$$

Therefore,

$$
=
\frac{1}{2}\cdot 1^2.
$$

### Final Answer

$$
\boxed{\frac{1}{2}}
$$

### Explanation

We use the identity $1-\cos x=2\sin^2(x/2)$ to transform the original expression into the fundamental trigonometric limit. This allows us to calculate the result without using l'Hôpital's rule.