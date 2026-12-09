## Exercise 5. The Classical Limit Leading to the Number e

Compute the following limit. Calculate several terms for increasing values of $n$, compare the observed behavior with the value of the limit, and explain why a finite number of calculations does not constitute a mathematical proof.

$$
\lim_{n\to\infty}
\left(1+\frac{1}{n}\right)^n.
$$

### Solution

This is a classical limit that defines the mathematical constant $e$.

For increasing values of $n$, we obtain approximately:

| $n$ | $\left(1+\frac{1}{n}\right)^n$ |
|---|---:|
| 1 | 2 |
| 2 | 2.25 |
| 5 | 2.48832 |
| 10 | 2.59374 |
| 100 | 2.70481 |
| 1000 | 2.71692 |
| 10000 | 2.71815 |

As $n$ increases, the values approach approximately $2.71828$.

By the definition of the number $e$:

$$
\lim_{n\to\infty}
\left(1+\frac{1}{n}\right)^n=e.
$$

### Final Answer

$$
\boxed{e\approx 2.71828}
$$

### Explanation

The expression approaches the constant $e$ as $n$ becomes infinitely large. Calculating several values helps us observe this behavior, but numerical approximations alone do not constitute a mathematical proof. A finite table only shows selected values and cannot prove the behavior for all sufficiently large $n$. The result follows from the classical limit definition of $e$.