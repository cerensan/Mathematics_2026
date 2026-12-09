# Exercise 15. Recognition and Sketch Without a Given Name

## Question

We are given the following two equations:

Equation 1:

$$
4x^2+9y^2-8x+36y+4=0
$$

Equation 2:

$$
4x^2+y^2=z^2
$$

For the first equation:

1. Convert the equation into canonical form.
2. Identify the type of curve.
3. Find its center and semiaxis lengths.
4. Find its vertices and endpoints of the minor axis.
5. Draw a labelled sketch with coordinate axes and scales.

For the second equation:

1. Examine the horizontal cross-sections when $z=c$.
2. Examine the vertical cross-sections when $x=0$ and $y=0$.
3. Identify the type of surface and its important features.
4. Draw a labelled qualitative sketch showing the axis and the cross-sections.

## Solution

Part 1. Analyze the first equation

The given equation is:

$$
4x^2+9y^2-8x+36y+4=0
$$

### 1. Group the terms

Group the terms containing $x$ and $y$:

$$
4(x^2-2x)+9(y^2+4y)+4=0
$$

### 2. Complete the square

For the $x$-terms:

$$
x^2-2x=(x-1)^2-1
$$

For the $y$-terms:

$$
y^2+4y=(y+2)^2-4
$$

Substitute these expressions:

$$
4[(x-1)^2-1]+9[(y+2)^2-4]+4=0
$$

Expand:

$$
4(x-1)^2-4+9(y+2)^2-36+4=0
$$

Simplify:

$$
4(x-1)^2+9(y+2)^2=36
$$

### 3. Write the canonical form

Divide both sides by 36:

$$
\boxed{
\frac{(x-1)^2}{9}+
\frac{(y+2)^2}{4}=1
}
$$

This is the canonical form of an ellipse.

### 4. Find the center and semiaxis lengths

Compare the equation with the standard form:

$$
\frac{(x-h)^2}{a^2}+
\frac{(y-k)^2}{b^2}=1
$$

We obtain:

* Center: $C=(1,-2)$
* Horizontal semiaxis: $a=\sqrt{9}=3$
* Vertical semiaxis: $b=\sqrt{4}=2$

Since $3>2$, the ellipse is stretched more along the x-axis.

### 5. Find the vertices and endpoints of the minor axis

The horizontal vertices are:

$$
(h+a,k)=(1+3,-2)=(4,-2)
$$

$$
(h-a,k)=(1-3,-2)=(-2,-2)
$$

Therefore:

$$
\boxed{(4,-2),\quad(-2,-2)}
$$

The endpoints of the vertical minor axis are:

$$
(h,k+b)=(1,-2+2)=(1,0)
$$

$$
(h,k-b)=(1,-2-2)=(1,-4)
$$

Therefore:

$$
\boxed{(1,0),\quad(1,-4)}
$$

### 6. Labelled sketch of the ellipse

The coordinate scales are:

* x-axis: one unit per interval.
* y-axis: one unit per interval.
* Center: $(1,-2)$.
* Horizontal vertices: $(-2,-2)$ and $(4,-2)$.
* Vertical endpoints: $(1,0)$ and $(1,-4)$.

                  y
                  ^
             0 ---+--- (1,0)
                  |    *
                  |  *   *
                  | *     *
                  |*       *
     (-2,-2) -----*---C-----*----> x
                  |  (1,-2) (4,-2)
                  |*       *
                  | *     *
                  |  *   *
            -4 ---+--- (1,-4)
                  |

The sketch represents a horizontally stretched ellipse centered at $(1,-2)$.

## Part 2. Analyze the second equation

The second equation is:

$$
4x^2+y^2=z^2
$$

We examine its horizontal and vertical cross-sections before identifying the surface.

### 1. Horizontal cross-sections when $z=c$

Substitute $z=c$:

$$
4x^2+y^2=c^2
$$

For $c\neq0$, divide both sides by $c^2$:

$$
\frac{x^2}{c^2/4}+\frac{y^2}{c^2}=1
$$

This is an ellipse centered at the origin.

Its semiaxis lengths are:

$$
\boxed{a_x=\frac{|c|}{2}}
$$

$$
\boxed{a_y=|c|}
$$

For example:

Horizontal plane	x-semiaxis	y-semiaxis
$z=0$	0	0
$z=2$	1	2
$z=-2$	1	2
$z=4$	2	4
$z=-4$	2	4

When $c=0$:

$$
4x^2+y^2=0
$$

This is possible only when:

$$
x=0,\quad y=0
$$

Therefore, the cross-section is a single point at the origin.

As $|c|$ increases, both semiaxis lengths increase.

### 2. Vertical cross-section when $x=0$

Substitute $x=0$:

$$
4(0)^2+y^2=z^2
$$

Therefore:

$$
y^2=z^2
$$

Taking square roots:

$$
\boxed{y=z\quad\text{or}\quad y=-z}
$$

These are two straight lines in the yz-plane.

### 3. Vertical cross-section when $y=0$

Substitute $y=0$:

$$
4x^2+0^2=z^2
$$

Therefore:

$$
4x^2=z^2
$$

Taking square roots:

$$
\boxed{z=2x\quad\text{or}\quad z=-2x}
$$

These are two straight lines in the xz-plane.

### 4. Identify the surface and its important features

The horizontal cross-sections are ellipses centered at the origin. Their sizes increase as $|z|$ increases.

The vertical cross-sections through the z-axis are pairs of intersecting straight lines.

Therefore, the surface is an elliptical double cone.

Its important features are:

* Vertex: $(0,0,0)$
* Axis: z-axis
* Upper part: opens in the positive z-direction.
* Lower part: opens in the negative z-direction.
* Horizontal cross-sections: ellipses.
* The x-direction is narrower than the y-direction.

### 5. Labelled qualitative sketch of the elliptical double cone

The horizontal cross-sections have the following scales:

* At $z=0$: both semiaxes are 0.
* At $z=\pm2$: x-semiaxis is 1 and y-semiaxis is 2.
* At $z=\pm4$: x-semiaxis is 2 and y-semiaxis is 4.

                       z
                       ^
                       |
                  z = 4
                .-------.
              /           \
             /             \
            /               \
           /                 \
          /                   \
         /                     \
        /                       \
       /                         \
      /                           \
     /                             \
    /                               \
   /                                 \
  /                                   \
 /                                     \
------------------- V --------------------> x
                 (0,0,0)
 \                                     /
  \                                   /
   \                                 /
    \                               /
     \                             /
      \                           /
       \                         /
        \                       /
         \                     /
          \                   /
           \                 /
            \               /
             \             /
              \           /
                '-------'
                       |
                       |
                       v
                       z

The cone has two parts meeting at the origin. Its cross-sections become wider in both the positive and negative z-directions.

## Conclusion

The first equation:

$$
4x^2+9y^2-8x+36y+4=0
$$

represents an ellipse with canonical form:

$$
\boxed{
\frac{(x-1)^2}{9}+
\frac{(y+2)^2}{4}=1
}
$$

Its center is $(1,-2)$, and its semiaxis lengths are 3 and 2.

The second equation:

$$
4x^2+y^2=z^2
$$

represents an elliptical double cone with its vertex at $(0,0,0)$ and its axis along the z-axis.

The first surface is a closed two-dimensional curve, while the second is a three-dimensional surface.