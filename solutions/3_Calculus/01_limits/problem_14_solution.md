## Exercise 14. A 0 / 0 Limit with Trigonometry

Compute the following limit:

$$
\lim_{x\to 0}\frac{1-\cos x}{x^2}.
$$

Justify your result without using l'Hôpital's rule.

Use the trigonometric identity

$$
1-\cos x=2\sin^2\left(\frac{x}{2}\right)
$$

and the fundamental trigonometric limit

$$
\lim_{u\to 0}\frac{\sin u}{u}=1.
$$

Show how these two formulas can be used to transform and evaluate the given limit.

### Solution

We start with the given limit:

$$
\lim_{x\to 0}\frac{1-\cos x}{x^2}.
$$

Using the trigonometric identity:

$$
1-\cos x=2\sin^2\left(\frac{x}{2}\right),
$$

we obtain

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
\frac{1}{2}\cdot 1^2
=
\frac{1}{2}.
$$

### Final Answer

$$
\boxed{\frac{1}{2}}
$$

### Explanation

We use the identity

$$
1-\cos x=2\sin^2\left(\frac{x}{2}\right)
$$

to transform the original expression into a form involving the fundamental sine limit. Since the transformed sine ratio approaches $1$, the original limit equals $\frac{1}{2}$. This method does not require l'Hôpital's rule.