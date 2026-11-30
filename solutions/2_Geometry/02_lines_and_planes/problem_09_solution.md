# Exercise 9. Distances

## Question

Compute:

1. The distance from P = (2, 3) to the line 3x + 4y - 10 = 0.
2. The distance from Q = (2, -1, 3) to the plane 2x - 2y + z - 4 = 0.

Compare the two formulas and explain their common connection with the normal direction.

## Solution

### 1. Distance from a point to a line

The distance formula is:

$$
d=\frac{|ax_0+by_0+c|}{\sqrt{a^2+b^2}}
$$

The given line is:

$$
3x+4y-10=0
$$

The point is P = (2, 3).

Substitute the values:

$$
d=\frac{|3(2)+4(3)-10|}
{\sqrt{3^2+4^2}}
$$

$$
=\frac{|6+12-10|}{\sqrt{9+16}}
$$

$$
=\frac{8}{5}
$$

Therefore:

$$
\boxed{d(P,L)=\frac85}
$$

### 2. Distance from a point to a plane

The distance formula is:

$$
d=\frac{|ax_0+by_0+cz_0+d|}
{\sqrt{a^2+b^2+c^2}}
$$

The plane is:

$$
2x-2y+z-4=0
$$

The point is Q = (2, -1, 3).

Substitute the values:

$$
d=\frac{|2(2)-2(-1)+3-4|}
{\sqrt{2^2+(-2)^2+1^2}}
$$

$$
=\frac{|4+2+3-4|}{\sqrt{4+4+1}}
$$

$$
=\frac{5}{3}
$$

Therefore:

$$
\boxed{d(Q,\Pi)=\frac53}
$$

### 3. Comparing the two formulas

Both formulas use the normal direction to calculate distance.

For a line in 2D, the normal vector is (a, b).

For a plane in 3D, the normal vector is (a, b, c).

The numerator gives the absolute value of the displacement in the normal direction, while the denominator normalizes the result by the length of the normal vector.

Therefore, both formulas measure the shortest perpendicular distance from a point to a line or a plane.