## Exercise 12. Exponential Function Limit

We need to compute

$$
\lim_{x\to 0}(1+3x)^{1/x}.
$$

### Solution

We use the classical limit

$$
\lim_{t\to 0}(1+t)^{1/t}=e.
$$

We make the substitution

$$
t=3x.
$$

Then

$$
x=\frac{t}{3}
\qquad\text{and}\qquad
\frac{1}{x}=\frac{3}{t}.
$$

Therefore,

$$
\lim_{x\to 0}(1+3x)^{1/x}
=
\lim_{t\to 0}(1+t)^{3/t}.
$$

Using exponent properties:

$$
=
\lim_{t\to 0}
\left((1+t)^{1/t}\right)^3.
$$

Applying the classical limit:

$$
=e^3.
$$

### Final Answer

$$
\boxed{e^3}
$$

### Explanation

This limit follows the same pattern as Exercise 5. By substituting $t=3x$, we transform the expression into the classical limit that defines $e$, raised to the third power.