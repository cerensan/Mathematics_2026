## Exercise 15. Observation Versus Proof

Choose one sequence and one function from the previous exercises.

- Sequence: $a_n=\left(1+\frac{1}{n}\right)^n$
- Function: $f(x)=\frac{1}{x-2}$

Complete the following tasks:

1. Calculate several terms of the chosen sequence for increasing values of $n$ and compare them with its limit.
2. Calculate function values as $x$ approaches $2$ from the left and from the right.
3. Draw a sketch of the sequence using discrete points approaching $y=e$.
4. Draw a sketch of the function $f(x)=\frac{1}{x-2}$, showing both branches and the vertical asymptote $x=2$.
5. Compare the numerical observations and sketches with the analytical limit results.
6. Explain why a finite number of observations cannot prove the existence of a limit.

### Part 1. Sequence

We choose the sequence

$$
a_n=\left(1+\frac{1}{n}\right)^n.
$$

We calculate several values:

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

We examine values approaching $x=2$ from both sides.

**From the left:**

| $x$ | $f(x)$ |
|---|---:|
| 1 | -1 |
| 1.5 | -2 |
| 1.9 | -10 |
| 1.99 | -100 |
| 1.999 | -1000 |

Thus,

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

Thus,

$$
\lim_{x\to 2^+}\frac{1}{x-2}=+\infty.
$$

Since the one-sided limits are different, the two-sided limit does not exist.

$$
\boxed{
\lim_{x\to 2}\frac{1}{x-2}
\text{ does not exist.}
}
$$

The vertical asymptote is

$$
\boxed{x=2}.
$$

### Part 3. Sketches

**1. Sequence sketch**

The discrete points approach the horizontal line $y=e$ as $n$ increases.

```text
a_n
3.0 |
2.8 |                         - - - - y = e
2.7 |              •    •  •
2.6 |         •
2.5 |      •
2.4 |
2.3 |   •
2.2 |
2.1 |
2.0 | •
    +-------------------------------- n
      1  2  5  10       100  1000
```

**2. Function sketch**

The graph has two branches separated by the vertical asymptote $x=2$.

```text
                 y
                 |
       x < 2     |       x > 2
                 |
                 |       /
                 |      /
                 |     /
-----------------+----|---------------- x
                 |    x = 2
                 |
             \   |
              \  |
               \ |
                \|
```

The left branch approaches $-\infty$ as $x$ approaches $2$ from the left. The right branch approaches $+\infty$ as $x$ approaches $2$ from the right.

The horizontal asymptote is $y=0$.

### Part 4. Observation Versus Proof

The numerical calculations and sketches help us understand the behavior of the sequence and the function.

However, a finite number of calculations can only show selected examples. They cannot establish what happens for every sufficiently large $n$ or for every value sufficiently close to a limit point.

For the sequence, the analytical result is

$$
\lim_{n\to\infty}
\left(1+\frac{1}{n}\right)^n=e.
$$

For the function, analyzing the denominator $x-2$ shows that it is negative on the left of $2$ and positive on the right. Its absolute value approaches zero from both sides, giving the two different one-sided limits.

### Conclusion

Numerical tables and sketches provide useful intuition about limits, but they cannot replace mathematical proof. Analytical reasoning is necessary to establish the behavior of a sequence or function rigorously.