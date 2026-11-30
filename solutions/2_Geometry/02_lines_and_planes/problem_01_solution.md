# Exercise 1. Line Through Two Points

## Question

Find the equation of the line through A = (1, 2) and B = (4, -1) in parametric and general form.

Identify a direction vector and an example of a normal vector. Check that both points satisfy the equation you obtain.

## Solution

### 1. Finding the direction vector

The direction vector is found by subtracting A from B.

$$
d=B-A
$$

$$
d=(4-1,-1-2)
$$

$$
\boxed{d=(3,-3)}
$$

We can also use the simpler direction vector (1, -1).

### 2. Parametric equation

Using point A and direction vector d = (1, -1):

$$
(x,y)=(1,2)+t(1,-1)
$$

Therefore:

$$
\boxed{
\begin{cases}
x=1+t\\
y=2-t
\end{cases}}
$$

### 3. Finding a normal vector

A normal vector must be perpendicular to the direction vector.

We can choose n = (1, 1), because:

$$
(1,-1)\cdot(1,1)=1-1=0
$$

So n = (1, 1) is a normal vector.

### 4. General equation

Using the normal vector and point A:

$$
1(x-1)+1(y-2)=0
$$

$$
\boxed{x+y-3=0}
$$

### 5. Checking both points

For A = (1, 2):

$$
1+2-3=0
$$

For B = (4, -1):

$$
4-1-3=0
$$

Both points satisfy the equation.

Therefore, the final equations are:

$$
\boxed{x=1+t,\quad y=2-t}
$$

$$
\boxed{x+y-3=0}
$$