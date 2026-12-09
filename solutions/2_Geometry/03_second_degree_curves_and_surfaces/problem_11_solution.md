# Exercise 11. One-Sheet and Two-Sheet Hyperboloids

## Question

Consider the following two surfaces:

Surface 1:

$$
x^2+y^2-z^2=1
$$

Surface 2:

$$
x^2+y^2-z^2=-1
$$

For EACH surface, complete the following tasks:

1. Determine the existence and radius of several horizontal cross-sections by substituting different values of $z=c$.
2. Identify the type and orientation of the surface.
3. Compare the cross-sections and explain how their radii change as $|c|$ increases.
4. Draw a labelled qualitative sketch of each surface.
5. Compare the shapes of the two hyperboloids and explain the difference between a one-sheet and a two-sheet hyperboloid.

## Solution

### 1. First surface: One-sheet hyperboloid

The first surface is:

$$
x^2+y^2-z^2=1
$$

A. Finding the horizontal cross-sections

Substitute $z=c$ into the equation:

$$
x^2+y^2-c^2=1
$$

Rearrange:

$$
\boxed{x^2+y^2=1+c^2}
$$

This is a circle with radius:

$$
\boxed{r=\sqrt{1+c^2}}
$$

Since $1+c^2$ is positive for every real value of $c$, a circular cross-section exists for every real $c$.

B. Examining several values of c

When $c=0$:

$$
x^2+y^2=1
$$

$$
\boxed{r=1}
$$

When $c=1$ or $c=-1$:

$$
x^2+y^2=2
$$

$$
\boxed{r=\sqrt{2}}
$$

When $c=2$ or $c=-2$:

$$
x^2+y^2=5
$$

$$
\boxed{r=\sqrt{5}}
$$

The results can be summarized as follows:

Height $z=c$	Cross-section	Radius
$c=0$	Circle	$1$
$c=\pm1$	Circle	$\sqrt{2}$
$c=\pm2$	Circle	$\sqrt{5}$

As $|c|$ increases, the radius of the circle increases.

C. Identifying the surface

The surface is a one-sheet hyperboloid.

It is connected and has its smallest circular cross-section at:

$$
z=0
$$

The minimum radius is:

$$
\boxed{r=1}
$$

The surface expands in both the positive and negative z-directions.

D. Labelled qualitative sketch

                    z
                    ^
                    |
                 .-----.
              .-'       '-.
            .'             '.
           /                 \
          /                   \
         /                     \
        |                       |
        |                       |
         \                     /
          \                   /
           '.               .'
             '-.         .-'
                 '-----'
                    |
                    |
              ONE-SHEET
              HYPERBOLOID
       Smallest section: z=0, radius=1
       Connected surface, expanding both ways

The sketch represents one continuous surface with a narrow middle section at $z=0$ and wider circular sections as $|z|$ increases.

### 2. Second surface: Two-sheet hyperboloid

The second surface is:

$$
x^2+y^2-z^2=-1
$$

Rearrange:

$$
\boxed{z^2-x^2-y^2=1}
$$

A. Finding the horizontal cross-sections

Substitute $z=c$:

$$
x^2+y^2-c^2=-1
$$

Rearrange:

$$
\boxed{x^2+y^2=c^2-1}
$$

The existence of a real circular cross-section depends on the value of $c$.

If $c^2-1>0$, the cross-section is a circle with radius:

$$
\boxed{r=\sqrt{c^2-1}}
$$

B. Examining several values of c

When $c=0$:

$$
x^2+y^2=-1
$$

There are no real points because the sum of two squares cannot be negative.

When $c=1$ or $c=-1$:

$$
x^2+y^2=0
$$

The cross-section is a single point:

$$
(0,0,1)\quad\text{or}\quad(0,0,-1)
$$

Its radius is zero.

When $c=2$ or $c=-2$:

$$
x^2+y^2=3
$$

$$
\boxed{r=\sqrt{3}}
$$

The results can be summarized as follows:

Height $z=c$	Cross-section	Radius
$c=0$	No real points	Does not exist
$c=\pm1$	Single point	$0$
$c=\pm2$	Circle	$\sqrt{3}$

The cross-sections exist as circles only when:

$$
\boxed{|c|>1}
$$

At $|c|=1$, each cross-section is a single point. For $|c|<1$, there are no real points.

As $|c|$ increases beyond 1, the radius of the circular cross-sections increases.

C. Identifying the surface

The surface is a two-sheet hyperboloid.

It consists of two separate parts:

* One sheet extends in the positive z-direction.
* The other sheet extends in the negative z-direction.

The two sheets begin at:

$$
(0,0,1)\quad\text{and}\quad(0,0,-1)
$$

There is no part of the surface between $z=-1$ and $z=1$.

D. Labelled qualitative sketch

                    z
                    ^
                    |
                 .-----.
               .'       '.
              /           \
             /             \
            /               \
           *                 *
         z=1               Upper sheet
           |
           |   No surface
           |
         z=-1
           *                 *
            \               /
             \             /
              \           /
               '.       .'
                 '-----'
                    |
                    v
              TWO-SHEET
              HYPERBOLOID

The two separate sheets open in opposite directions along the z-axis. Their smallest cross-sections occur at $z=1$ and $z=-1$.

### 3. Comparison of the two surfaces

Feature	One-sheet hyperboloid	Two-sheet hyperboloid
Equation	$x^2+y^2-z^2=1$	$x^2+y^2-z^2=-1$
Number of connected parts	One	Two
Horizontal sections	Circles for every $c$	Circles only for $
Smallest section	Circle of radius 1 at $z=0$	Points at $z=\pm1$
Middle region	Surface exists	No surface for $
Orientation	Along z-axis	Along z-axis

The main difference is that the one-sheet hyperboloid is connected and has circular cross-sections at every height.

The two-sheet hyperboloid consists of two disconnected parts, with no real cross-sections between $z=-1$ and $z=1$.

## Conclusion

The first equation,

$$
\boxed{x^2+y^2-z^2=1}
$$

represents a one-sheet hyperboloid. Its circular cross-sections exist for every real value of $z$, and their radii increase as $|z|$ increases.

The second equation,

$$
\boxed{x^2+y^2-z^2=-1}
$$

represents a two-sheet hyperboloid. Its circular cross-sections exist only for $|z|>1$, with single-point sections at $z=\pm1$ and no real points for $|z|<1$.