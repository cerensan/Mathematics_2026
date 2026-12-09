## Exercise 11. An n-th Root

We need to compute

$$
\lim_{n\to\infty}\sqrt[n]{5^n+2^n}.
$$

Explain which term dominates and why extracting a dominant term from an n-th root differs from the method used for quotients of polynomials.

### Solution

**1. Identifying the dominant term**

The term $5^n$ dominates because it grows faster than $2^n$ as $n$ approaches infinity.

We factor out $5^n$ from the expression inside the root:

$$
=
\lim_{n\to\infty}
\sqrt[n]{5^n\left(1+\left(\frac{2}{5}\right)^n\right)}.
$$

**2. Extracting the dominant term**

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

the remaining expression inside the root approaches $1$.

**3. Bounding the remaining expression**

Because

$$
0<\left(\frac{2}{5}\right)^n<1,
$$

we have

$$
1\leq
\sqrt[n]{1+\left(\frac{2}{5}\right)^n}
\leq 2^{1/n}.
$$

As $n\to\infty$,

$$
\lim_{n\to\infty}1=1
$$

and

$$
\lim_{n\to\infty}2^{1/n}=1.
$$

By the squeeze theorem,

$$
\lim_{n\to\infty}
\sqrt[n]{1+\left(\frac{2}{5}\right)^n}=1.
$$

Therefore,

$$
\lim_{n\to\infty}
5\sqrt[n]{1+\left(\frac{2}{5}\right)^n}
=5\cdot 1=5.
$$

### Final Answer

$$
\boxed{5}
$$

### Explanation

The term $5^n$ dominates because its base is greater than the base of $2^n$. Factoring out $5^n$ leaves an expression whose n-th root approaches $1$.

This method differs from the method used for quotients of polynomials. In polynomial quotients, we divide the numerator and denominator by the highest power of the variable. Here, we factor out the dominant exponential term from inside the root and use the property $\sqrt[n]{5^n}=5$.

We do not cancel powers between a numerator and a denominator. Instead, we use the dominant term and the squeeze theorem to evaluate the remaining root.