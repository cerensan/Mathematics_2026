# Exercise 15. Complete Classification of a Line Relative to a Plane

## Question

Let:

$$
L:p+tv,\qquad \Pi:n\cdot x=d
$$

State the conditions distinguishing the three cases:

1. One intersection point.
2. Parallel with no common points.
3. The line contained in the plane.

Then illustrate each case with your own simple numerical example.

## Solution

### 1. Case 1: One intersection point

If:

$$
n\cdot v\neq0
$$

the line is not parallel to the plane and intersects it at exactly one point.

To find the intersection parameter, substitute the line into the plane equation:

$$
n\cdot(p+tv)=d
$$

Expand:

$$
n\cdot p+t(n\cdot v)=d
$$

Therefore:

$$
\boxed{t=\frac{d-n\cdot p}{n\cdot v}}
$$

Example:

Consider the plane:

$$
x+y+z=1
$$

and the line:

$$
(x,y,z)=(0,0,0)+t(1,0,0)
$$

The normal vector is n = (1, 1, 1).

Calculate the dot product:

$$
n\cdot v=1
$$

Since it is not zero, the line intersects the plane.

Substitute into the plane equation:

$$
t+0+0=1
$$

$$
t=1
$$

The intersection point is:

$$
\boxed{(1,0,0)}
$$

### 2. Case 2: Parallel with no common points

If:

$$
n\cdot v=0
$$

and:

$$
n\cdot p\neq d
$$

the direction vector is parallel to the plane, but the starting point does not belong to the plane.

Therefore, the line is parallel to the plane and has no common points with it.

Example:

Consider the plane:

$$
z=0
$$

and the line:

$$
(x,y,z)=(0,0,1)+t(1,0,0)
$$

Here:

$$
n=(0,0,1)
$$

$$
v=(1,0,0)
$$

Calculate:

$$
n\cdot v=0
$$

Also:

$$
n\cdot p=1\neq0
$$

Therefore:

$$
\boxed{\text{The line is parallel to the plane.}}
$$

There are no common points.

### 3. Case 3: The line is contained in the plane

If:

$$
n\cdot v=0
$$

and:

$$
n\cdot p=d
$$

the direction vector is parallel to the plane and the starting point lies in the plane.

Therefore, the entire line is contained in the plane.

Example:

Consider the plane:

$$
z=0
$$

and the line:

$$
(x,y,z)=(1,2,0)+t(1,0,0)
$$

Here:

$$
n=(0,0,1)
$$

$$
v=(1,0,0)
$$

Calculate:

$$
n\cdot v=0
$$

And:

$$
n\cdot p=0=d
$$

Therefore:

$$
\boxed{\text{The line is contained in the plane.}}
$$

### 4. Conclusion

The dot product between the normal vector and the direction vector helps us classify the position of a line relative to a plane.

- If n · v is not zero, there is exactly one intersection point.
- If n · v = 0 and n · p is not equal to d, the line is parallel to the plane without common points.
- If n · v = 0 and n · p = d, the entire line lies in the plane.

These three conditions describe all possible positions of a line relative to a plane.