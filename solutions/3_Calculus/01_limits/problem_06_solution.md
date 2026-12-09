## Exercise 6. From a Sequence to a Function — Limit at Infinity

Compute the following limit. Compare the method with Exercise 1 and explain what changes when moving from the integer variable $n$ to the real variable $x$, and what remains the same.

$$
\lim_{x\to\infty}
\frac{3x^2-x+1}{5x^2+4x-2}.
$$

### Solution

The highest-degree terms in the numerator and denominator are $3x^2$ and $5x^2$.

We divide every term by $x^2$:

$$
=
\lim_{x\to\infty}
\frac{3-\frac{1}{x}+\frac{1}{x^2}}
{5+\frac{4}{x}-\frac{2}{x^2}}.
$$

As $x\to\infty$, the fractions containing $x$ in the denominator approach zero.

Therefore,

$$
=
\frac{3-0+0}{5+0-0}
=
\frac{3}{5}.
$$

### Final Answer

$$
\boxed{\frac{3}{5}}
$$

### Explanation

The method is the same as in Exercise 1. In Exercise 1, we use the integer variable $n$, while here we use the real variable $x$.

The main difference is that a sequence is defined for integer values, whereas a function can be defined for real values. However, the same dominant-term technique applies in both cases.

In both limits, we divide by the highest power of the variable. The lower-degree terms approach zero, so the ratio of the leading coefficients determines the result.s