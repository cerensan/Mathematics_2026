# Exercise 14. Contrast Intersection and Parallelism

## Question

From the point P = (0, 0, 1), two lines are drawn with direction vectors:

$$
v_1=(2,1,-1),\quad v_2=(2,1,0)
$$

For each line, analyze its position relative to the plane z = 0.

For the line that intersects the plane, find the intersection point. For the other line, explain how you can recognize parallelism without solving an equation.

## Solution

### 1. Analyzing the first line

The first line has direction vector:

$$
v_1=(2,1,-1)
$$

Its parametric equation is:

$$
(x,y,z)=(0,0,1)+t(2,1,-1)
$$

Therefore:

$$
x=2t,\quad y=t,\quad z=1-t
$$

To find the intersection with the plane z = 0, set:

$$
1-t=0
$$

$$
t=1
$$

Substitute t = 1:

$$
x=2,\quad y=1,\quad z=0
$$

Therefore, the intersection point is:

$$
\boxed{Q=(2,1,0)}
$$

### 2. Analyzing the second line

The second direction vector is:

$$
v_2=(2,1,0)
$$

Its z-component is zero.

This means the line moves only in the x and y directions, so its z-coordinate never changes.

The line starts at P = (0, 0, 1), where z = 1.

Therefore, every point on this line has z = 1.

The plane has equation z = 0, so the line never intersects it.

Since its direction is parallel to the plane and its starting point is not on the plane, the line is parallel and has no common points with the plane.

### 3. Final comparison

- The first line intersects the plane at (2, 1, 0).
- The second line is parallel to the plane and does not intersect it.

We can recognize the second case directly from the zero z-component of its direction vector, without solving an equation.