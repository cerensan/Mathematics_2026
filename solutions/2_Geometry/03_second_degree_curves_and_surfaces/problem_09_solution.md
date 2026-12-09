# Exercise 9. Ellipsoid and Its Cross-Sections

## Question

Given the ellipsoid

$$
\frac{x^2}{9}+\frac{y^2}{4}+\frac{z^2}{16}=1
$$

complete the following tasks:

1. Find the lengths of all three semiaxes.
2. Determine and describe the cross-section of the ellipsoid when $z=0$.
3. Determine the shape and semiaxis lengths of the cross-section when $z=c$, under the condition $|c|<4$.
4. Explain how the cross-sections change as $|c|$ increases toward 4.

## Solution

### 1. Finding the semiaxis lengths

The standard equation of an ellipsoid centered at the origin is:

$$
\frac{x^2}{a^2}+\frac{y^2}{b^2}+\frac{z^2}{d^2}=1
$$

Comparing this with the given equation, we obtain:

$$
a^2=9,\qquad b^2=4,\qquad d^2=16
$$

Taking the square roots:

$$
a=\sqrt{9}=3
$$

$$
b=\sqrt{4}=2
$$

$$
d=\sqrt{16}=4
$$

Therefore, the three semiaxis lengths are:

$$
\boxed{a=3,\quad b=2,\quad d=4}
$$

The ellipsoid is centered at:

$$
\boxed{C=(0,0,0)}
$$

### 2. Cross-section when $z=0$

To find the cross-section in the xy-plane, substitute $z=0$ into the original equation:

$$
\frac{x^2}{9}+\frac{y^2}{4}+\frac{0^2}{16}=1
$$

Simplifying:

$$
\boxed{\frac{x^2}{9}+\frac{y^2}{4}=1}
$$

This is an ellipse in the xy-plane.

Its semiaxis lengths are:

$$
\boxed{a=3,\quad b=2}
$$

This is the largest horizontal cross-section of the ellipsoid.

### 3. Cross-sections when $z=c$ and $|c|<4$

Substitute $z=c$ into the original equation:

$$
\frac{x^2}{9}+\frac{y^2}{4}+\frac{c^2}{16}=1
$$

Rearrange:

$$
\frac{x^2}{9}+\frac{y^2}{4}
=1-\frac{c^2}{16}
$$

Since $|c|<4$, we have:

$$
1-\frac{c^2}{16}>0
$$

Therefore, the cross-section is an ellipse.

Divide both sides by the right-hand side to obtain its canonical form:

$$
\boxed{
\frac{x^2}{9(1-c^2/16)}
+
\frac{y^2}{4(1-c^2/16)}
=1
}
$$

The semiaxis lengths of this ellipse are:

$$
\boxed{a_c=3\sqrt{1-\frac{c^2}{16}}}
$$

$$
\boxed{b_c=2\sqrt{1-\frac{c^2}{16}}}
$$

### 4. Behavior of the cross-sections as |c| increases

The semiaxis lengths depend on the value of $|c|$:

$$
a_c=3\sqrt{1-\frac{c^2}{16}}
$$

$$
b_c=2\sqrt{1-\frac{c^2}{16}}
$$

When $c=0$, the cross-section is the largest ellipse, with semiaxis lengths 3 and 2.

As $|c|$ increases toward 4, both semiaxis lengths decrease.

When $c=4$ or $c=-4$, the cross-section reduces to a single point:

$$
(0,0,4)\quad\text{or}\quad(0,0,-4)
$$

When $|c|>4$, there is no real cross-section because the right-hand side becomes negative.

## Conclusion

The surface is an ellipsoid centered at the origin, with semiaxis lengths:

$$
\boxed{3,\quad 2,\quad 4}
$$

The cross-section at $z=0$ is an ellipse with semiaxis lengths 3 and 2.

For $|c|<4$, the cross-sections at $z=c$ are smaller ellipses as $|c|$ increases. At $|c|=4$, each cross-section becomes a single point, and for $|c|>4$, no real points exist.