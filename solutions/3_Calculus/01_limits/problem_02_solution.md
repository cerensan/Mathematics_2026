## Exercise 2. Different Growth Rates

Compute the following limits. Compare the two cases and formulate a general observation about the degrees of the numerator and denominator polynomials.

$$
\lim_{n\to\infty}\frac{3n+1}{n^2+4}
$$

and

$$
\lim_{n\to\infty}\frac{2n^3-n}{5n^2+1}.
$$

### Solution

**First limit:**

The degree of the numerator is $1$, while the degree of the denominator is $2$.

We divide every term by $n^2$:

$$
\lim_{n\to\infty}
\frac{\frac{3}{n}+\frac{1}{n^2}}
{1+\frac{4}{n^2}}.
$$

As $n\to\infty$, the fractions approach zero.

$$
\frac{0+0}{1+0}=0.
$$

**Second limit:**

The degree of the numerator is $3$, while the degree of the denominator is $2$.

We divide every term by $n^2$:

$$
\lim_{n\to\infty}
\frac{2n-\frac{1}{n}}
{5+\frac{1}{n^2}}.
$$

The numerator approaches positive infinity, while the denominator approaches $5$.

Therefore,

$$
\lim_{n\to\infty}
\frac{2n^3-n}{5n^2+1}=+\infty.
$$

### Final Answers

$$
\boxed{0}
$$

$$
\boxed{+\infty}
$$

### Explanation

The degree of the numerator and denominator determines the behavior of a rational expression:

- If the numerator has a smaller degree, the limit is $0$.
- If both degrees are equal, the limit is the ratio of the leading coefficients.
- If the numerator has a greater degree, the expression may approach positive or negative infinity depending on the leading terms.