## Exercise 6. From a Sequence to a Function — Limit at Infinity

We need to compute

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
\frac{3-0+0}{5+0-0}.
$$

### Final Answer

$$
\boxed{\frac{3}{5}}
$$

### Explanation

The method is the same as in Exercise 1. The only difference is that we use a real variable $x$ instead of the integer variable $n$. In both cases, the highest-degree terms determine the limit of a rational expression.