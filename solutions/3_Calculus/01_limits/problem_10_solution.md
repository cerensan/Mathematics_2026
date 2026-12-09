## Exercise 10. Continuity of a Piecewise Function

We are given

$$
f(x)=
\begin{cases}
ax+1, & x<2,\\
x^2-1, & x\geq 2.
\end{cases}
$$

Find the value of $a$ that makes the function continuous at $x=2$. Explicitly calculate and compare the left-hand limit, the right-hand limit, and the function value at $x=2$.

### Solution

For the function to be continuous at $x=2$, the following three values must be equal:

- The left-hand limit as $x\to 2^-$.
- The right-hand limit as $x\to 2^+$.
- The function value $f(2)$.

**1. Left-hand limit:**

For $x<2$, we use the first branch:

$$
\lim_{x\to 2^-}f(x)
=
\lim_{x\to 2^-}(ax+1)
=
2a+1.
$$

**2. Right-hand limit:**

For $x\geq 2$, we use the second branch:

$$
\lim_{x\to 2^+}f(x)
=
\lim_{x\to 2^+}(x^2-1)
=
2^2-1
=
3.
$$

**3. Function value:**

Since the second branch includes $x=2$:

$$
f(2)=2^2-1=3.
$$

**4. Comparing the three values:**

For continuity, the left-hand limit must equal the right-hand limit and the function value:

$$
2a+1=3=3.
$$

Therefore,

$$
2a+1=3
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

When $a=1$, the three values are:

$$
\lim_{x\to 2^-}f(x)=3,
$$

$$
\lim_{x\to 2^+}f(x)=3,
$$

$$
f(2)=3.
$$

Thus,

$$
\lim_{x\to 2^-}f(x)
=
\lim_{x\to 2^+}f(x)
=
f(2)=3.
$$

Therefore, the function is continuous at $x=2$.