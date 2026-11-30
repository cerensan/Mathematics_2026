# Exercise 6. Projection and Perpendicular Component

## Question

Find the projection of u = (4, 2) onto the direction v = (1, 1).

Then compute:

$$
r=u-\operatorname{proj}_{v}u
$$

Verify that r · v = 0 and explain this result geometrically.

## Solution

### 1. Finding the projection

The projection formula is:

$$
\operatorname{proj}_{v}u=
\frac{u\cdot v}{v\cdot v}v
$$

First, calculate the dot products:

$$
u\cdot v=4(1)+2(1)=6
$$

$$
v\cdot v=1^2+1^2=2
$$

Now substitute into the formula:

$$
\operatorname{proj}_{v}u=
\frac{6}{2}(1,1)
$$

$$
\boxed{\operatorname{proj}_{v}u=(3,3)}
$$

### 2. Finding the perpendicular residual

We use the formula:

$$
r=u-\operatorname{proj}_{v}u
$$

$$
r=(4,2)-(3,3)
$$

$$
\boxed{r=(1,-1)}
$$

### 3. Checking perpendicularity

To check the result, calculate the dot product of r and v.

$$
r\cdot v=1(1)+(-1)(1)
$$

$$
=1-1
$$

$$
\boxed{r\cdot v=0}
$$

Therefore, the residual is perpendicular to v.

### 4. Geometric explanation

The projection is the part of u that lies in the direction of v.

The residual r is the part that remains after subtracting the projection from u.

Geometrically, the residual represents the perpendicular component of u relative to the direction of v. It is the shortest vector from the tip of u to the line in the direction of v.

Since the residual is perpendicular to v, their dot product is zero.

This shows that the original vector is divided into two perpendicular components: one parallel to v and one perpendicular to v.