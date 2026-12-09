## Exercise 1. Dominant Terms in a Sequence

Compute the following limit and explain why the highest-degree terms determine the result.

$$
\lim_{n\to\infty}
\frac{4n^2-3n+1}{2n^2+5n-7}.
$$

### Solution

The highest-degree terms in the numerator and denominator are $4n^2$ and $2n^2$.

We divide every term by $n^2$:

$$
\lim_{n\to\infty}
\frac{4-\frac{3}{n}+\frac{1}{n^2}}
{2+\frac{5}{n}-\frac{7}{n^2}}.
$$

As $n\to\infty$, all fractions containing $n$ in the denominator approach zero.

Therefore,

$$
\frac{4}{2}=2.
$$

### Final Answer

$$
\boxed{2}
$$

### Explanation

The highest-degree terms determine the limit because they grow faster than the lower-degree terms. As $n$ becomes very large, the lower-degree terms become negligible. Therefore, the limit is the ratio of the leading coefficients.