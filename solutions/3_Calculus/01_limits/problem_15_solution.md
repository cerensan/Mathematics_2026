## Exercise 15. Observation Versus Proof

We choose one sequence and one function from the previous exercises.

- Sequence: $a_n=\left(1+\frac{1}{n}\right)^n$
- Function: $f(x)=\frac{1}{x-2}$

### Part 1. Sequence

We calculate several values of the sequence:

$$
a_n=\left(1+\frac{1}{n}\right)^n.
$$

| $n$ | $a_n$ |
|---|---:|
| 1 | 2 |
| 2 | 2.25 |
| 5 | 2.48832 |
| 10 | 2.59374 |
| 100 | 2.70481 |
| 1000 | 2.71692 |

The values approach approximately $2.71828$.

Therefore,

$$
\lim_{n\to\infty}
\left(1+\frac{1}{n}\right)^n=e.
$$

### Part 2. Function

We choose

$$
f(x)=\frac{1}{x-2}.
$$

We examine values approaching $x=2$ from the left and the right.

**From the left:**

| $x$ | $f(x)$ |
|---|---:|
| 1 | -1 |
| 1.5 | -2 |
| 1.9 | -10 |
| 1.99 | -100 |
| 1.999 | -1000 |

The function decreases without bound.

$$
\lim_{x\to 2^-}\frac{1}{x-2}=-\infty.
$$

**From the right:**

| $x$ | $f(x)$ |
|---|---:|
| 3 | 1 |
| 2.5 | 2 |
| 2.1 | 10 |
| 2.01 | 100 |
| 2.001 | 1000 |

The function increases without bound.

$$
\lim_{x\to 2^+}\frac{1}{x-2}=+\infty.
$$

Since the one-sided limits are different, the two-sided limit does not exist.

$$
\boxed{\lim_{x\to 2}\frac{1}{x-2}
\text{ does not exist.}}
$$

The vertical asymptote is

$$
\boxed{x=2}.
$$

### Part 3. Sketches

**Sequence:**

The sequence values approach $e\approx 2.71828$ as $n$ increases. A sketch would show discrete points getting closer to the horizontal line $y=e$.

**Function:**

The graph of $f(x)=\frac{1}{x-2}$ has two branches:

- For $x<2$, the graph is below the horizontal axis and approaches $-\infty$ near $x=2$.
- For $x>2$, the graph is above the horizontal axis and approaches $+\infty$ near $x=2$.

The vertical asymptote is $x=2$.

### Part 4. Observation Versus Proof

Numerical calculations and sketches help us understand the behavior of a sequence or function. However, they do not constitute a mathematical proof.

A finite number of calculations can only show selected examples. They cannot establish what happens for every sufficiently large $n$ or for every value sufficiently close to a limit point.

The sequence limit is established by the classical limit definition of $e$. The function's one-sided limits are established by analyzing the sign and size of the denominator near $x=2$.

### Conclusion

Observation helps us develop intuition, while mathematical reasoning establishes the result rigorously. Therefore, numerical tables and sketches are useful tools, but they cannot replace a mathematical proof.