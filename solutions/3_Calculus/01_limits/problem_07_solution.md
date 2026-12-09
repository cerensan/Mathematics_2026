## Exercise 7. Limit at a Point and Canceling a Factor

Compute the following limit. Explain why the value of the function at $x=3$ is not needed to compute the limit.

$$
\lim_{x\to 3}
\frac{x^2-4x+3}{x-3}.
$$

### Solution

Direct substitution gives

$$
\frac{3^2-4(3)+3}{3-3}
=
\frac{0}{0}.
$$

This is an indeterminate form.

We factor the numerator:

$$
x^2-4x+3=(x-1)(x-3).
$$

Therefore,

$$
\lim_{x\to 3}
\frac{(x-1)(x-3)}{x-3}.
$$

For $x\neq 3$, we can cancel the common factor:

$$
=
\lim_{x\to 3}(x-1).
$$

Substituting $x=3$:

$$
3-1=2.
$$

### Final Answer

$$
\boxed{2}
$$

### Explanation

The value of the function at $x=3$ is not needed because a limit describes the behavior of the function near a point, not necessarily at the point itself. Canceling the common factor allows us to calculate the limit.

Even though the original function is undefined at $x=3$, its limit exists because the simplified expression approaches $2$.