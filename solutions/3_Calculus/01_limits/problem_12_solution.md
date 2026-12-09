## Exercise 12. Exponential Function Limit

We need to compute

$$
\lim_{x\to 0}(1+3x)^{1/x}.
$$

Connect this limit to the classical limit from Exercise 5:

$$
\lim_{t\to 0}(1+t)^{1/t}=e.
$$

Show the appropriate substitution and transformation needed to express the given limit in terms of the classical limit.

### Solution

We use the classical limit from Exercise 5:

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

As $x\to 0$, we also have $t\to 0$.

Therefore,

$$
\lim_{x\to 0}(1+3x)^{1/x}
=
\lim_{t\to 0}(1+t)^{3/t}.
$$

Using exponent properties, we rewrite the expression:

$$
=
\lim_{t\to 0}
\left((1+t)^{1/t}\right)^3.
$$

Applying the classical limit from Exercise 5:

$$
=
\left(
\lim_{t\to 0}(1+t)^{1/t}
\right)^3.
$$

$$
=e^3.
$$

### Final Answer

$$
\boxed{e^3}
$$

### Explanation

This limit is directly connected to Exercise 5, where the classical limit defining the number $e$ was introduced.

By substituting $t=3x$, we transform the original expression into the classical limit raised to the third power. Since the classical limit equals $e$, the result is $e^3$.