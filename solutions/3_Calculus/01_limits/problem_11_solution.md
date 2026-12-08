## Exercise 11. An n-th Root

We need to compute

$$
\lim_{n\to\infty}\sqrt[n]{5^n+2^n}.
$$

### Solution

We factor out $5^n$ inside the root:

$$
=
\lim_{n\to\infty}
\sqrt[n]{5^n\left(1+\left(\frac{2}{5}\right)^n\right)}.
$$

Using the properties of roots:

$$
=
\lim_{n\to\infty}
5\sqrt[n]{1+\left(\frac{2}{5}\right)^n}.
$$

Since

$$
\left(\frac{2}{5}\right)^n\to 0,
$$

we obtain

$$
\lim_{n\to\infty}
5\sqrt[n]{1+\left(\frac{2}{5}\right)^n}
=5\cdot 1.
$$

### Final Answer

$$
\boxed{5}
$$

### Explanation

The term $5^n$ dominates because it grows faster than $2^n$. After factoring out the dominant term, the remaining expression inside the root approaches $1$. Therefore, the limit is $5$.