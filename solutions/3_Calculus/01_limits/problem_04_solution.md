## Exercise 4. Powers and Oscillation

We analyze the following sequences:

$$
\left(\frac{2}{3}\right)^n,\quad
\left(\frac{3}{2}\right)^n,\quad
(-1)^n,\quad
\frac{(-1)^n}{n}.
$$

### Solution

**1. First sequence:**

$$
a_n=\left(\frac{2}{3}\right)^n
$$

Since the base is between $0$ and $1$, the sequence approaches zero.

$$
\boxed{\lim_{n\to\infty}\left(\frac{2}{3}\right)^n=0}
$$

It is convergent and decreasing.

**2. Second sequence:**

$$
b_n=\left(\frac{3}{2}\right)^n
$$

Since the base is greater than $1$, the sequence increases without bound.

$$
\boxed{\lim_{n\to\infty}\left(\frac{3}{2}\right)^n=+\infty}
$$

It diverges to positive infinity.

**3. Third sequence:**

$$
c_n=(-1)^n
$$

The terms alternate between $-1$ and $1$.

$$
1,-1,1,-1,\ldots
$$

Therefore, the sequence oscillates and has no limit.

$$
\boxed{\text{The limit does not exist.}}
$$

**4. Fourth sequence:**

$$
d_n=\frac{(-1)^n}{n}
$$

The terms alternate between positive and negative values, but their absolute values approach zero.

$$
\lim_{n\to\infty}\frac{1}{n}=0.
$$

Therefore,

$$
\boxed{\lim_{n\to\infty}\frac{(-1)^n}{n}=0}
$$

The sequence is oscillating but convergent.

### Final Summary

- The first sequence converges to $0$.
- The second sequence diverges to $+\infty$.
- The third sequence oscillates and does not converge.
- The fourth sequence oscillates but converges to $0$.

### Explanation

Oscillation does not always prevent convergence. If the oscillating terms become smaller and approach zero, the sequence can still converge.