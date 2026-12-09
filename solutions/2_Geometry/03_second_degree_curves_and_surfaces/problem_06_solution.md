# Exercise 6. Shifted Ellipse

## Question

Given the equation

$$
4x^2+9y^2-16x+18y-11=0
$$

1. Reduce the equation to the canonical form of an ellipse by completing the square.
2. Find the center and the lengths of both semiaxes.
3. Substitute the center into the left-hand side of the original equation and explain why the result is consistent with the canonical form.

## Solution

### 1. Grouping the terms

Start with the original equation:

$$
4x^2+9y^2-16x+18y-11=0
$$

Group the terms containing the same variables:

$$
4(x^2-4x)+9(y^2+2y)-11=0
$$

### 2. Completing the square

Complete the square for each variable.

For the x-terms:

$$
x^2-4x=(x-2)^2-4
$$

For the y-terms:

$$
y^2+2y=(y+1)^2-1
$$

Substitute these expressions into the equation:

$$
4[(x-2)^2-4]+9[(y+1)^2-1]-11=0
$$

Expand:

$$
4(x-2)^2-16+9(y+1)^2-9-11=0
$$

Simplify:

$$
4(x-2)^2+9(y+1)^2=36
$$

### 3. Obtaining the canonical form

Divide both sides by 36:

$$
\boxed{
\frac{(x-2)^2}{9}+\frac{(y+1)^2}{4}=1
}
$$

This is the canonical form of an ellipse.

### 4. Finding the center and semiaxis lengths

The standard equation of an ellipse is:

$$
\frac{(x-h)^2}{a^2}+\frac{(y-k)^2}{b^2}=1
$$

Comparing it with our canonical equation:

$$
h=2,\qquad k=-1
$$

Therefore, the center is:

$$
\boxed{C=(2,-1)}
$$

The squared semiaxis lengths are:

$$
a^2=9,\qquad b^2=4
$$

Taking the square roots:

$$
a=\sqrt{9}=3
$$

$$
b=\sqrt{4}=2
$$

Therefore, the semiaxis lengths are:

$$
\boxed{a=3,\qquad b=2}
$$

The major axis is horizontal because the larger denominator, 9, is under the x-term.

### 5. Checking the center in the original equation

Substitute the center $(2,-1)$ into the left-hand side of the original equation:

$$
4(2)^2+9(-1)^2-16(2)+18(-1)-11
$$

Simplify:

$$
=16+9-32-18-11
$$

$$
\boxed{=-36}
$$

The result is not zero because the center of an ellipse does not lie on the ellipse itself.

Now consider the completed-square equation:

$$
4(x-2)^2+9(y+1)^2-36=0
$$

Substitute the center $(2,-1)$:

$$
4(2-2)^2+9(-1+1)^2-36
$$

$$
=0+0-36
$$

$$
\boxed{=-36}
$$

Both expressions give the same result, confirming that completing the square preserves the original equation.

## Conclusion

The canonical form is:

$$
\boxed{
\frac{(x-2)^2}{9}+\frac{(y+1)^2}{4}=1
}
$$

The center is:

$$
\boxed{C=(2,-1)}
$$

The semiaxis lengths are:

$$
\boxed{a=3,\qquad b=2}
$$

The ellipse is shifted from the origin and stretched horizontally along the x-axis.