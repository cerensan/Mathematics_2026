## Exercise 10. Continuity of a Piecewise Function

We are given

$$
f(x)=
\begin{cases}
ax+1, & x<2,\\
x^2-1, & x\geq 2.
\end{cases}
$$

We need to find $a$ so that the function is continuous at $x=2$.

### Solution

For continuity, the left-hand limit, right-hand limit, and function value must all be equal.

**1. Left-hand limit:**

$$
\lim_{x\to 2^-}f(x)=2a+1.
$$

**2. Right-hand limit:**

$$
\lim_{x\to 2^+}f(x)=2^2-1=3.
$$

**3. Function value:**

Since the second branch includes $x=2$:

$$
f(2)=2^2-1=3.
$$

**4. Continuity condition:**

$$
2a+1=3.
$$

$$
2a=2
$$

$$
a=1.
$$

### Final Answer

$$
\boxed{a=1}
$$

### Verification

When $a=1$:

$$
\lim_{x\to 2^-}f(x)
=
\lim_{x\to 2^+}f(x)
=
f(2)=3.
$$

Therefore, the function is continuous at $x=2$.