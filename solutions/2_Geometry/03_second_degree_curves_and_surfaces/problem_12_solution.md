# Exercise 12. Recognizing a Surface from Cross-Sections

## Question

Find and justify a suitable equation for a surface that satisfies all the following conditions:

1. The horizontal cross-section at $z=0$ is a single point at the origin.
2. For every $z>0$, the horizontal cross-sections are circles centered on the Oz axis, with radii increasing as $z$ increases.
3. The vertical cross-sections through the Oz axis are parabolas.

Choose a suitable equation and verify that it satisfies all three conditions.

## Solution

### 1. Choosing a suitable equation

A suitable equation for this surface is:

$$
\boxed{z=x^2+y^2}
$$

This equation represents an elliptic paraboloid with its vertex at the origin.

### 2. Checking the cross-section when $z=0$

Substitute $z=0$ into the equation:

$$
0=x^2+y^2
$$

Since both squared terms are non-negative, this is possible only when:

$$
x=0,\qquad y=0
$$

Therefore, the cross-section is a single point:

$$
\boxed{(0,0,0)}
$$

This satisfies the first condition.

### 3. Checking the cross-sections when $z>0$

For a horizontal cross-section, let $z=c$, where $c>0$.

Substitute into the equation:

$$
c=x^2+y^2
$$

Rearrange:

$$
\boxed{x^2+y^2=c}
$$

This represents a circle centered at the origin in the xy-plane.

Its radius is:

$$
\boxed{r=\sqrt{c}}
$$

As $c$ increases, the radius also increases.

For example:

* If $c=1$, then $r=1$.
* If $c=4$, then $r=2$.
* If $c=9$, then $r=3$.

Therefore, the horizontal cross-sections are circles with increasing radii as $z$ increases.

This satisfies the second condition.

### 4. Checking the vertical cross-sections through the Oz axis

Consider a vertical plane containing the Oz axis.

For example, choose the plane $y=0$.

Substitute into the equation:

$$
z=x^2+0^2
$$

Therefore:

$$
\boxed{z=x^2}
$$

This is an upward-opening parabola in the xz-plane.

More generally, a vertical plane through the Oz axis can be written as $y=mx$, where $m$ is a real number.

Substitute $y=mx$:

$$
z=x^2+(mx)^2
$$

$$
\boxed{z=(1+m^2)x^2}
$$

Since $1+m^2>0$, this is also an upward-opening parabola.

Therefore, every vertical plane through the Oz axis produces a parabolic cross-section.

This satisfies the third condition.

### 5. Identifying the surface

The equation

$$
z=x^2+y^2
$$

represents an elliptic paraboloid.

Its vertex is:

$$
\boxed{V=(0,0,0)}
$$

The surface opens upward along the positive z-axis.

Its horizontal cross-sections are circles, and its vertical cross-sections through the Oz axis are parabolas.

## Conclusion

A suitable equation satisfying all three given conditions is:

$$
\boxed{z=x^2+y^2}
$$

Verification:

1. At $z=0$, the cross-section is the single point $(0,0,0)$.
2. At $z=c>0$, the cross-sections are circles with radius $\sqrt{c}$, which increases as $c$ increases.
3. Vertical planes through the Oz axis produce upward-opening parabolas.

Therefore, the equation satisfies all the required conditions and represents an elliptic paraboloid.