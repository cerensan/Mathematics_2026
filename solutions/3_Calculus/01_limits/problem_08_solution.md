## Exercise 8. A Square Root in a Function Limit

We need to compute

$$
\lim_{x\to 4}
\frac{\sqrt{x}-2}{x-4}.
$$

### Solution

Direct substitution gives

$$
\frac{\sqrt{4}-2}{4-4}
=
\frac{0}{0}.
$$

This is an indeterminate form.

We multiply the numerator and denominator by the conjugate expression:

$$
=
\lim_{x\to 4}
\frac{\sqrt{x}-2}{x-4}
\cdot
\frac{\sqrt{x}+2}{\sqrt{x}+2}.
$$

Using the difference of squares:

$$
=
\lim_{x\to 4}
\frac{x-4}{(x-4)(\sqrt{x}+2)}.
$$

For $x\neq 4$, we cancel the common factor:

$$
=
\lim_{x\to 4}
\frac{1}{\sqrt{x}+2}.
$$

Substituting $x=4$:

$$
=
\frac{1}{2+2}
=
\frac{1}{4}.
$$

### Final Answer

$$
\boxed{\frac{1}{4}}
$$

### Explanation

Multiplying by the conjugate removes the square root from the numerator and transforms the expression into a simpler form. This is the same algebraic technique used in Exercise 3, but here it is applied to a function limit instead of a sequence limit.