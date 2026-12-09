# Exercise 13. Intersection of a Sphere and a Plane

## Question

Given the sphere

$$
x^2+y^2+z^2=25
$$

complete the following tasks:

1. Find the equation of the intersection between the sphere and the plane $z=3$.
2. Determine the shape and center of the intersection curve.
3. Calculate the radius of the intersection circle.
4. For a general horizontal plane $z=c$, derive the intersection equation and describe all possible cases depending on the value of $c$.

## Solution

### 1. Finding the intersection when $z=3$

The sphere is:

$$
x^2+y^2+z^2=25
$$

The given plane is:

$$
z=3
$$

Substitute $z=3$ into the sphere equation:

$$
x^2+y^2+3^2=25
$$

Simplify:

$$
x^2+y^2+9=25
$$

Therefore:

$$
\boxed{x^2+y^2=16}
$$

This is the equation of a circle in the plane $z=3$.

### 2. Finding the center and radius

The standard equation of a circle is:

$$
(x-a)^2+(y-b)^2=r^2
$$

Comparing it with:

$$
x^2+y^2=16
$$

we obtain:

$$
a=0,\qquad b=0
$$

Therefore, the center of the intersection circle in three-dimensional space is:

$$
\boxed{C=(0,0,3)}
$$

The radius is:

$$
r^2=16
$$

$$
\boxed{r=4}
$$

### 3. General horizontal cross-sections when $z=c$

For a general horizontal plane:

$$
z=c
$$

Substitute $z=c$ into the original sphere equation:

$$
x^2+y^2+c^2=25
$$

Rearrange:

$$
\boxed{x^2+y^2=25-c^2}
$$

There are three possible cases.

Case 1: When $|c|<5$

In this case:

$$
25-c^2>0
$$

The intersection is a circle with radius:

$$
\boxed{r=\sqrt{25-c^2}}
$$

Case 2: When $|c|=5$

In this case:

$$
25-c^2=0
$$

Therefore:

$$
x^2+y^2=0
$$

The intersection is a single point.

These points are:

$$
(0,0,5)\quad\text{and}\quad(0,0,-5)
$$

Case 3: When $|c|>5$

In this case:

$$
25-c^2<0
$$

Since the sum of two squares cannot be negative, there are no real intersection points.

### 4. Behavior of the intersection circles

The radius of the intersection circle is:

$$
r=\sqrt{25-c^2}
$$

When $c=0$, the circle has its maximum radius:

$$
r=5
$$

As the absolute value of $c$ increases toward 5, the radius decreases.

At $c=5$ or $c=-5$, the circle shrinks to a single point. Beyond these values, there is no real intersection.

## Conclusion

The intersection of the sphere with the plane $z=3$ is:

$$
\boxed{x^2+y^2=16}
$$

It is a circle centered at:

$$
\boxed{C=(0,0,3)}
$$

with radius:

$$
\boxed{r=4}
$$

For a general plane $z=c$:

* If $|c|<5$, the intersection is a circle with radius $\sqrt{25-c^2}$.
* If $|c|=5$, the intersection is a single point.
* If $|c|>5$, there is no real intersection.