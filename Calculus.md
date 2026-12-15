# Calculus

This module implements everything in the calculus module. Currently, the calculus module is the largest module in the entire library.

## `asymptote(f)`

Computes the asymptotes of a function $`f(x)`$, which is where a function goes to infinity at an isolated point. For a function of a single variable, the horizontal asymptotes is given by the limit $`\lim_{x\to\pm\infty}f(x)`$. 

For rational functions, a vertical asymptote appears when $`x`$ is one of the roots of the polynomial in the denominator. If $`f(x)`$ is a rational function and the degree of the numerator is exactly 1 greater than the degree of the denominator, there won't be a horizontal asymptote, but instead an oblique asymptote of the form $`y=ax+b`$. 

For non-rational functions, we can define a horizontal asymptote as any finite value of $`x`$ such that $`f(x)\to\infty`$. For conic sections, the only ones that have asymptotes are hyperbolas.

**Examples**

```
>>> asymptote(x**2 - y**2 / 4 - 1)
[Eq(y, -2*x), Eq(y, 2*x)]
>>> asymptote((x**3 - 2*x**2 - x + 4) / (2*x**2 - 2))
[Eq(x, -1), Eq(x, 1), Eq(y, x/2 - 1)]
```

## `BezierCurve(P0, P1, P2, P3)`

| Parameter | Value              |
| --------- | ------------------ |
| `P0`      | vector of length 2 |
| `P1`      | vector of length 2 |
| `P2`      | vector of length 2 |
| `P3`      | vector of length 2 |

Returns the equation for a cubic Bezier curve of degree 3 which passes through 4 points.

**Examples**

```
>>> BezierCurve(vector(1, -6), vector(-3, -3), vector(-3, -2), vector(5, -5))
t**3*vector(5, -5) + t**2*(3 - 3*t)*vector(-3, -2) + 3*t*(1 - t)**2*vector(-3, -3) + (1 - t)**3*vector(1, -6)
```

## `coefficients(f, variable=x)`

| Parameter  | Value                                                                   |
| ---------- | ----------------------------------------------------------------------- |
| `f`        | polynomial                                                              |
| `variable` | variable the expression is polynomial in (defaults to $`x`$ if omitted) |

Returns the coefficients of the polynomial $`f`$. If $`f(x, y) = Ax^2 + Bxy + Cy^2 + Dx + Ey + F`$ or a conic section, it returns the coefficients of the conic or the list `[A, B, C, D, E, F]`.

**Examples**

```
>>> coefficients(x**3 - 3*x**2 + 3*x)
[1, -3, 3, 0]
>>> coefficients(a**3 - 3*a**2 + 3*a, a)
[1, -3, 3, 0]
>>> coefficients(a**3 - 3*a**2 + 3*a, x)
[a**3 - 3*a**2 + 3*a]
```

## `curvature(a, x1, x2=None)`

| Parameter | Value                                               |
| --------- | --------------------------------------------------- |
| `a`       | number                                              |
| `x1`      | expression or $`x`$-component in a parametric curve |
| `x2`      | $`y`$-component in a parametric curve. Optional     |

Computes the curvature of a function or parametric curve in 2 dimensions.

For a cartesian curve, the curvature at $`x = a`$ or $`\kappa`$ is defined as

$`\kappa  = \frac{\left|f''\left(a\right)\right|}{\left(1 + f'\left(a\right)^2\right)^{\frac{3}{2}}}`$

For a parametric curve in the plane $`\begin{bmatrix}x(t) \\y(t)\end{bmatrix}`$, the curvature is

$`\frac{\left| x'(a)y''(a) - y'(a)x''(a)\right|}{(x'(a)^2+y'(a)^2)^{\frac{3}{2}}}`$

**Examples**

```
>>> curvature(0, x**2)
2
>>> curvature(0, cos(t), sin(2*t))
0
```

## `CurvatureVector(a, x1, x2=None)`

| Parameter | Value                                               |
| --------- | --------------------------------------------------- |
| `a`       | number                                              |
| `x1`      | expression or $`x`$-component in a parametric curve |
| `x2`      | $`y`$-component in a parametric curve. Optional     |

Computes the curvature vector of a function or parametric curve in 2 dimensions.

For a cartesian curve, the curvature at $`x = a`$ or $`\kappa`$ is defined as

$`\left[\begin{array}{cc}  - \frac{f'(a) \cdot f''(a)}{\left(1 + f'(a)^2\right)^{\frac{3}{2}}} \\ \frac{f''(a)}{\left(1 + f'\left(a\right)^2\right)^{\frac{3}{2}}} \\  \end{array}\right]`$

For a parametric curve in the plane $`\begin{bmatrix}x(t) \\y(t)\end{bmatrix}`$, the curvature is

$`\left[\begin{array}{cc} \frac{ - y'\left(t\right)x'\left(t\right)y''\left(t\right) + y'\left(t\right)^2x''\left(t\right)}{\left(x'\left(t\right)^2 + y'\left(t\right)^2\right)^{\frac{3}{2}}} \\ \frac{x'\left(t\right)^2y''\left(t\right) + y'\left(t\right)x''\left(t\right)}{\left(x'\left(t\right)^2 + y'\left(t\right)^2\right)^{\frac{3}{2}}} \\  \end{array}\right]`$

**Examples**

```
>>> CurvatureVector(0, x**2)
Matrix([[0], [2]])
>>> CurvatureVector(0, cos(t), sin(2*t))
Matrix([[0], [0]])
```

## `curve(x_t, y_t, variable, a, b)`

| Parameter  | Value                              |
| ---------- | ---------------------------------- |
| `x_t`      | $`x`$-component                    |
| `y_t`      | $`y`$-component                    |
| `variable` | parameter variable                 |
| `a`        | upper bound for parameter variable |
| `b`        | lower bound for parameter variable |

Returns a parametric curve in 2 dimensions.

**Examples**

```
>>> curve(2*cos(t), 2*sin(t), t, 0, 2*pi)
Curve((2*cos(t), 2*sin(t)), (t, 0, 2*pi))
```

## `degree(P, variable=None)`

| Parameter  | Value                                   |
| ---------- | --------------------------------------- |
| `P`        | expression                              |
| `variable` | variable (defaults to $`x`$ if omitted) |

Computes the degree of the polynomial which is the highest power of `variable` that occours in the expression. If it is a multivariable polynomial without the variable specified, it computes the total degree of the polynomial expression,

**Examples**

```
>>> degree(x**4 + 2*x**2)
4
>>> degree(x**6*y**3 + 2*x**2*y**3)
6
>>> degree(x**4*y**3 + 2*x**3*y**3, x)
4
>>> degree(x**4*y**3 + 2*x**2 + y**3, y)
3
```

## `denominator(f)`

Returns the denominator of $`f`$.

**Examples**

```
>>> denominator(5 / (x**2 + 2))
x**2 + 2
>>> denominator(5 / 3)
3
>>> denominator(10 / 6)
3
>>> denominator(15 / 3)
1
```

## `derivative(f, variable=None, n=None)`

| Parameter  | Value                                                                  |
| ---------- | ---------------------------------------------------------------------- |
| `f`        | expression                                                             |
| `variable` | variable differentiated with respect to (defaults to $`x`$ if omitted) |
| `n`        | integer (defaults to 1st derivative if omitted)                        |

Returns the $`n`$-th derivative of $`f`$ with respect to `variable`. The derivative of $`f(x)`$ is defined as

$`\lim_{\Delta x\rightarrow 0}\frac{f\left(x + \Delta x\right) - f\left(x\right)}{\Delta x}`$

If the limit evaluated at $`x = a`$ does not exist, we say the function is non-differentiable at $`x = a`$. The $`n`$-th derivative is simply differentiating the function recursively over and over. Note that in other literature, it may be denoted as $`\frac{dy}{dx}`$ or $`\frac{d}{dx}`$ and the $`n`$-th derivative as $`\frac{d^n}{dx^n}`$ or $`\frac{d^ny}{dx^n}`$. The partial derivative of $`f(x_1,..., x_n)`$ with respect to a variable $`x_i`$ for $`i = 1,...,n`$ is defined as

$`\lim_{\Delta x_i\rightarrow 0}\frac{f\left(x_1,\ldotp \ldotp \ldotp ,x_i + \Delta x,\ldotp \ldotp \ldotp ,x_n\right) - f\left(x_1,\ldotp \ldotp \ldotp ,x_i,\ldotp \ldotp \ldotp ,x_n\right)}{\Delta x_i}`$

But this limit must exist when approached from every possible direction, so multivariable differentiability is true at a point when the limit exists when all paths are approached.

For a parametric curve in 2 dimensions, the derivative of it is defined as

$`\frac{y'(t)}{x'(t)}`$

Higher derivatives as

$`\frac{y^{(n)}(t)}{x^{(n)}(t)}`$

**Examples**

```
>>> derivative(x**3 + x**2 + x)
3*x**2 + 2*x + 1
>>> derivative(x**3 + x**2 + x, 2)
2*(3*x + 1)
>>> derivative(x**3*y**2 + y**2 + x*y, y)
2*x**3*y + x + 2*y
>>> derivative(x**3 + 2*x*y, x, 2)
6*x
```

## `extremum(f, a=None, b=None)`

| Parameter | Value      |
| --------- | ---------- |
| `f`       | expression |
| `a`       | number     |
| `b`       | number     |

Computes the global extremum points of $`f(x)`$. If `a` and `b` are given, it computes the extremum of $`f`$ inside the interval $`[a, b]`$.

**Examples**

```
>>> extremum(x**3 + 3*x**2 - 2*x + 1)
[(-1 + sqrt(15)/3, -2*sqrt(15)/3 + (-1 + sqrt(15)/3)**3 + 3*(-1 + sqrt(15)/3)**2 + 3, 'Minimum'), (-sqrt(15)/3 - 1, (-sqrt(15)/3 - 1)**3 + 2*sqrt(15)/3 + 3 + 3*(-sqrt(15)/3 - 1)**2, 'Maximum')]
>>> extremum((x**4 - 3*x**3 - 4*x**2 + 4) / 2, 0, 5)
[(0, 2, 'maximum'), (9/8 - sqrt(209)/8, -2*(9/8 - sqrt(209)/8)**2 + (9/8 - sqrt(209)/8)**4/2 - 3*(9/8 - sqrt(209)/8)**3/2 + 2, 'minimum'), (9/8 + sqrt(209)/8, -3*(9/8 + sqrt(209)/8)**3/2 - 2*(9/8 + sqrt(209)/8)**2 + 2 + (9/8 + sqrt(209)/8)**4/2, 'minimum')]
>>> extremum(15/2 * sin(2/15 * pi*x) + 56/5)
[(15/4, 187/10, 'Maximum'), (45/4, 37/10, 'Minimum')]
```

## `factors(f)`

Returns a list of factors of $`f`$. If $`f`$ is a number, it returns a dictionary of prime factors of $`f`$ along with their multiplicities. If it's a polynomial, it returns a list of their irreducible factors over $`\mathbb{Q}`$.

**Examples**

```
>>> factors(x**8 - 1)
(1, [(x - 1, 1), (x + 1, 1), (x**2 + 1, 1), (x**4 + 1, 1)])
>>> factors(1024)
{2: 10}
>>> factors(42)
{2: 1, 3: 1, 7: 1}
>>> factors(a**8 - 1)
(1, [(a - 1, 1), (a + 1, 1), (a**2 + 1, 1), (a**4 + 1, 1)])
```

## `ImplicitCurve(f, degree=None)`

| Parameter | Value              |
| --------- | ------------------ |
| `f`       | expression or list |
| `degree`  | number             |

Creates an implicit curve through the points $`{(x_1, y_1),..., (x_n, y_n)}`$. If `f` is an expression, it returns the expression of an implicit curve, simplified.

**Examples**

```
>>> ImplicitCurve([(1, -4), (-6, -4), (-2, -5), (8, -8), (1, -5), (5, -8), (8, -4), (5, -5), (3, 0)])
x**3 + x**2*y + x**2 - 37*x*y**2/3 - 150*x*y - 1346*x/3 + 161*y**3/48 + 1371*y**2/16 + 7255*y/12 + 1310
>>> ImplicitCurve(-x**2 - 7*x*y - y**2 + 9*x - 7*y + 7)
-x**2 - 7*x*y + 9*x - y**2 - 7*y + 7
```

## `ImplicitDerivative(f)`

Returns the implicit derivative of $`f`$. Let $`f(x, y)`$ be a function of 2 variables, then the implicit derivative of $`f`$ is defined as

$`-\frac{f_x}{f_y}`$

Here, $`f_x = \frac{\partial f}{\partial x}`$ and $`f_y = \frac{\partial f}{\partial y}`$.

**Examples**

```
>>> ImplicitDerivative(x + 2*y)
-1/2
```

## `InflectionPoint(f)`

Computes the inflection points of $`f`$. 

If the 2nd derivative of $`f(x)`$ exists, the inflection points of $`f(x)`$ are where the 2nd derivative changes sign. The points themselves are given by $`(a, f(a))`$ where $`a`$ is a solution to $`f''(x) = 0`$.

**Examples**

```
>>> InflectionPoint(x**3)
[(0, 0)]
>>> InflectionPoint(x*exp(-x))
[(2, 2*exp(-2))]
```

## `integral(f, variable=None, start=None, end=None)`

| Parameter  | Value                                               |
| ---------- | --------------------------------------------------- |
| `f`        | expression                                          |
| `variable` | variable (defaults to $`x`$ if omitted)             |
| `start`    | number (defaults to indefinite integral if omitted) |
| `end`      | number (defaults to indefinite integral if omitted) |

Computes the integral of $`f(x)`$. Let $`f(x)`$ be a function that is continuous on $`[a, b]`$, then the integral of $`f(x)`$ from $`a`$ to $`b`$ is given by

$`\int_{a}^{b}f(x)dx = F(b) - F(a)`$

where $`F(x)`$ is the antiderivative of $`f(x)`$. The antiderivative of $`f(x)`$ is defined as a function $`F(x)`$ such that $`F'(x) = f(x)`$. 

This process of finding the antiderivative is often what we mean by integration. Computationally, it is generally extremely hard to find the antiderivative of a function as inverse problems generally are.

In many computer algebra systems such as `sympy`, indefinite integration is often implemented using specialized algorithms for known cases, pattern-matching to known integrals, heuristic methods and fallbacks to more general algorithms. We will explain some of them here.

For rational functions, they are integrated using the well known method of partial fraction decomposition. If $`f(x) = \frac{P(x)}{Q(x)}`$, it factors $`Q(x)`$ and rewrites $`f(x)`$ into the form $`\sum_{i=1}^{n}\frac{a_i}{(x - x_i)^k}`$ where $`a_i`$ are constants to be solved, $`x_i`$ are the roots of $`Q(x)`$ and $`k`$ is an integer. This is guaranteed by the Fundamental Theorem of algebra. If $`\text{deg}(P(x)) > \text{deg}(Q(x))`$, polynomial long division is first performed and partial fraction decomposition is performed on the remainder term. The result will then be a linear combination of the logarithms of linear functions which may involve complex numbers. This is implemented in the Lazard-Rioboo-Trager and Horowitz-Ostrogradsky algorithms.

For products of purely trigonometric functions, we can use a variety of methods such as integration by parts, substitution, rewriting using identities or formulas, Euler's formula and the tangent half-angle substitution (also known as the Weierstrass substitution).

If everything above fails, it falls back to the Risch algorithm which is a decision procedure that can determine whether any elementary function has an elementary antiderivative and if it does, construct an elementary antiderivative and prove it does not have an elementary antiderivative if not. It relies on result that Liouville showed which states that if there is an elementary solution to $`g'(x) = f(x)`$, $`g(x) = v(x) + \sum_{i<n}^{}\alpha_i\ln(u_i(x))`$ over the differential field generated by $`f(x)`$. It works by embedding the integrand into a differential field extension containing the relevant functions (rational, logarithmic, exponential, algebraic, trigonometric) and solves the Risch differential equation over the field.

If the Risch algorithm also fails, we rewrite the integrand in terms of the Meijer-G function which is a general special function that contains numerous special functions as special cases and then use an integration theorem to obtain the antiderivative which is generally expressed as another Meijer-G function. It is defined as

$`G_{p, q}^{m, n}\left(\begin{matrix}a_1,...,a_m & a_{m+1},...,a_p \\ b_1,...,b_n & b_{n+1},...,b_q \end{matrix}\middle|z\right)=\frac{1}{2\pi i}\int_{L}\frac{\prod_{j=1}^{m}\Gamma(b_j-s)\prod_{j=1}^{n}\Gamma(1-a_j+s)}{\prod_{j=m+1}^{q}\Gamma(1-b_j+s)\prod_{j=n+1}^{p}\Gamma(a_j-s)}z^sds`$

Here, $`L`$ is a contour such that it avoids the poles of the gamma factors. If possible, we then rewrite it into a combination of known special or elementary functions.

**Examples**

```
>>> integral(x**3)
x**4/4
>>> integral(x**3 + 3*x*y, x)
x**4/4 + 3*x**2*y/2
>>> integral(x**3, 1, 2)
15/4
>>> integral(cos(a*t), t)
Piecewise((sin(a*t)/a, Ne(a, 0)), (t, True))
>>> integral(cos(t), t, a, b)
-sin(a) + sin(b)
```

## `IntegralBetween(f, g, a, b, variable=None)`

| Parameter  | Value                                   |
| ---------- | --------------------------------------- |
| `f`        | function                                |
| `g`        | function                                |
| `a`        | number                                  |
| `b`        | number                                  |
| `variable` | variable (defaults to $`x`$ if omitted) |

Returns the area between the functions $`f(x)`$ and $`g(x)`$ between $`x = a`$ and $`x = b`$. Let $`f(x) > g(x)`$ in the interval $`[a, b]`$, then the area between the graphs of $`f(x)`$ and $`g(x)`$ is given by $`\int_{a}^{b}(f(x) - g(x))dx`$.

**Examples**

```
>>> IntegralBetween(sin(x), cos(x), 0, pi)
2
>>> IntegralBetween(sin(x), cos(x), pi/4, pi*5/4)
2*sqrt(2)
>>> IntegralBetween(a*sin(t), a*cos(t), pi/4, pi*5/4, t)
2*sqrt(2)*a
```

## `IsVertexForm(f)`

Checks whether $`f`$ is in vertex form.

**Examples**

```
>>> IsVertexForm((x + 2/3)**2 - (2/3)**2)
False
>>> IsVertexForm(2*(3*x - 2)**2 + 1)
False
```

## `iteration(f, x0, n, variable=None)`

| Parameter  | Value                                                     |
| ---------- | --------------------------------------------------------- |
| `f`        | expression                                                |
| `x0`       | number                                                    |
| `n`        | integer                                                   |
| `variable` | variable (defaults to checking free variables if omitted) |

Returns the value of $`f`$ after iterating $`n`$ times with the initial value $`x_0`$.

**Examples**

```
>>> def f(x):
...     return x**2
>>> iteration(f(x), 3, 2)
81
>>> def g(x):
...     return x + 7
>>> iteration(g(x), 3, 4)
31
>>> iteration(a**2 + 1, (1 + I)/sqrt(2), 5, a)
1 + (1 + (1 + (1 + (1 + (1 + I)**2/2)**2)**2)**2)**2
```

## `IterationList(f, x0, n, variable=None)`

| Parameter  | Value                                                     |
| ---------- | --------------------------------------------------------- |
| `f`        | expression                                                |
| `x0`       | number                                                    |
| `n`        | integer                                                   |
| `variable` | variable (defaults to checking free variables if omitted) |

Returns the list of values of $`f`$ after iterating $`n`$ times with the initial value $`x_0`$.

**Examples**

```
>>> def f(x):
...     return x**2
>>> IterationList(f(x), 3, 2)
[3, 9, 81]
```

## `LeftSum(f, a, b, n)`

Returns the left Riemann sum of $`f(x)`$ from $`x=a`$ to $`x=b`$ with $`n`$ rectangles.

Let $`f(x)`$ be continuous in $`[a,b]`$. Then we slice the area under the curve into $`n`$ rectangles with a length of $`\Delta x`$ where $`\Delta x = \frac{b-a}{n}`$ and height of $`f(x_i)`$ where $`x_i`$ are the left endpoint of the subinterval $`[x_i,x_{i+1}]`$. Since there are $`n`$ such rectangles, the area is approximated by

$`\sum_{i=1}^{n}f(x_i)\Delta x`$

As $`n\to\infty`$ the sum converges to the true value of the area which we can write as

$`\int_{a}^{b}f(x)dx = \lim_{n\to\infty}\sum_{i=1}^{n}f(x_i)\Delta x`$

**Examples**

```
>>> LeftSum(x**2 + 1, 0, 2, 4)
3.75000000000000
```

## `limit(f, a, variable=None)`

| Parameter  | Value                                   |
| ---------- | --------------------------------------- |
| `f`        | function                                |
| `a`        | number                                  |
| `variable` | variable (defaults to $`x`$ if omitted) |

Computes the limit of $`f(x)`$ as $`x\to a`$, denoted as $`\lim_{x\to a}f(x)`$.

The concept of a limit is fundamental to calculus as limits allow us to model instantaneous change cleanly which is fundamental in physics. In most cases, we simply compute $`f(a)`$ and declare that number to be the limit. But if $`f(x)`$ is discontinuous at $`x = a`$, direct substitution gives us the wrong answer. The simplest example is a rational function at an asymptote as it leads to a division by 0. For rational functions, limits can be easily computed by dividing both the numerator and denominator with the highest power of $`x`$ appearing in the fraction. 

For functions that are not rational, there are many techniques we can use to evaluate limits such as L'Hôpital's rule, the Squeeze Theorem, Taylor series expansion among others. These are often referred to as the "mathematician's bag of tricks". However, these are heuristic tricks and may never terminate. For example, certain functions can cause L'Hôpital's rule to loop. In `sympy` and many other computer algebra systems, the primary algorithm used is the Gruntz algorithm.

Suppose that $`f(x)`$ and $`g(x)`$ are functions such that $`\lim_{x\to\infty}f(x) = \infty`$ and $`\lim_{x\to \infty}g(x) = \infty`$. We say that $`f(x) \succ g(x)`$ or that $`f(x)`$ dominates $`g(x)`$ if $`\forall (a, b\in\mathbb{R})`$ and $`a>0, b>0`$, $`\lim_{x\to\infty}\frac{f(x)^a}{g(x)^b} = \infty`$. Then we construct the Most Rapidly Varying (MRV) set of subexpressions inside a function that vary the most rapidly at infinity. Then we select a new variable $`\omega`$ such that it tends to 0 and dosen't dominate any element in the MRV set. Then every expression in the MRV set is rewritten in terms of $`\omega`$ and then expanded as a power series in $`\omega`$. Then the leading exponent $`e_0`$ of the power series determines the limit.

- If $`e_0 > 0`$, the limit is 0.

- If $`e_0 = 0`$, the limit is the leading coefficient

- If $`e_0 < 0`$, the limit diverges to $`\infty`$ or $`-\infty`$, depending on the sign of $`e_0`$.

**Examples**

```
>>> limit((x**2 + x)/x**2, oo)
1
>>> limit(a*sin(x)/x, 0)
a
>>> limit(a*sin(v)/v, 0, v)
a
```

## `LimitAbove(f, a, variable=None)`

| Parameter  | Value                                   |
| ---------- | --------------------------------------- |
| `f`        | function                                |
| `a`        | number                                  |
| `variable` | variable (defaults to $`x`$ if omitted) |

Computes the right-sided limit of $`f(x)`$ as $`x\to a`$, denoted as $`\lim_{x\to a^+}f(x)`$.

**Examples**

```
>>> LimitAbove(1/x, 0)
oo
>>> LimitAbove(1/a, 0, a)
oo
```

## `LimitBelow(f, a, variable=None)`

| Parameter  | Value                                   |
| ---------- | --------------------------------------- |
| `f`        | function                                |
| `a`        | number                                  |
| `variable` | variable (defaults to $`x`$ if omitted) |

Computes the left-sided limit of $`f(x)`$ as $`x\to a`$, denoted as $`\lim_{x\to a^-}f(x)`$.

**Examples**

```
>>> LimitBelow(1/x, 0)
-oo
>>> LimitBelow(1/a, 0, a)
-oo
```

## `LowerSum(f, a, b, n)`

Returns the lower Riemann sum of $`f(x)`$ from $`x=a`$ to $`x=b`$ with $`n`$ rectangles. For function evaluation inside an interval, we evaluate at the left endpoint of the interval.

**Examples**

```
>>> LowerSum(x**2, -2, 4, 6)
15.0000000000000
```

## `NIntegral(f, a, b, variable=None)`

| Parameter  | Value                                   |
| ---------- | --------------------------------------- |
| `f`        | function                                |
| `a`        | number                                  |
| `b`        | number                                  |
| `variable` | variable (defaults to $`x`$ if omitted) |

| Errors        | Reason                 |
| ------------- | ---------------------- |
| `ImportError` | `scipy` failed to load |

Computes the definite integral $`\int_{a}^{b}f(x)dx`$ numerically. Note that this requires `scipy`'s `quad` to work and will raise an error if the import fails. It returns a tuple containing the result for the first element and the error as the second element.

**Examples**

```
>>> NIntegral(exp(-x**2), 0, 1)
(0.7468241328124271, 8.291413475940725e-15)
>>> NIntegral(sin(x)/x, pi, 2*pi)
(-0.4337854758498377, 4.815986230364696e-15)
>>> NIntegral(exp(-a**2), 0, 1, a)
(0.7468241328124271, 8.291413475940725e-15)
```

## `normalize(f)`

| Parameter | Value |
| --------- | ----- |
| `f`       | list  |

Normalizes every element of $`f`$ elementwise. If $`a_1,...,a_n`$ is a list of numbers and a_i is the largest element in $`f`$, the normalization mapping is

$`f: f\to\frac{f - \min(f)}{\max(f)-\min(f)}`$

For points, it divides each component with the position vector with the highest magnitude.

**Examples**

```
>>> normalize([1, 2, 3, 4, 5])
[0.0, 0.25, 0.5, 0.75, 1.0]
>>> normalize([(1, 5), (2, 4), (3, 3), (4, 2), (5, 1)])
[[sqrt(26)/26, 5*sqrt(26)/26], [sqrt(5)/5, 2*sqrt(5)/5], [sqrt(2)/2, sqrt(2)/2], [2*sqrt(5)/5, sqrt(5)/5], [5*sqrt(26)/26, sqrt(26)/26]]
```

## `NSolveODE(equations, initial_conditions, t_span, t_eval=None, method="RK45", **solver_kwargs)`

| Parameter            | Value                                        |
| -------------------- | -------------------------------------------- |
| `equations`          | list of even length                          |
| `initial_conditions` | dictionary                                   |
| `t_span`             | 2-member sequence (optional)                 |
| `t_eval`             | `array_like` or `None` (optional)            |
| `method`             | string                                       |
| `**solver_kwargs`    | options passed to a chosen solver (optional) |

Solves a system of ordinary differential equations (ODEs) numerically.

Let our system be

$`\overrightarrow{y}'(t) = f(t, \overrightarrow{y})`$

with the initial condition

$`\overrightarrow{y}(t_0) = y_0`$

where $`\overrightarrow{y}(t)`$ is an $`n`$-dimensional vector-valued function.

By substitution, we can convert this system to a system of 1st-order differential equations and solve this simpler systems. This is done by the Runge-Kutta algorithm which uses a fixed step size $`h`$ with the intermediate calculations using a 4th order interpolating polynomial and keeps the error at the order of $`O(h^5)`$.

**Examples**

```
>>> NSolveODE([y(x).diff(x), 5*y(x)], {y(x): 3}, (0, 1))
(  message: The solver successfully reached the end of the integration interval.
  success: True
   status: 0
        t: [ 0.000e+00  5.253e-02  2.548e-01  5.057e-01  7.752e-01
             1.000e+00]
        y: [[ 3.000e+00  3.901e+00  1.073e+01  3.761e+01  1.447e+02
              4.452e+02]]
      sol: None
 t_events: None
 y_events: None
     nfev: 32
     njev: 0
      nlu: 0, {y: (0, 1)})
>>> NSolveODE([y(x).diff(x, 2), -y(x)], {y(x): 1, y(x).diff(x): 0}, (0, 6.28))
(  message: The solver successfully reached the end of the integration interval.
  success: True
   status: 0
        t: [ 0.000e+00  9.990e-04  1.099e-02  1.109e-01  7.602e-01
             1.693e+00  2.682e+00  3.662e+00  4.578e+00  5.577e+00
             6.280e+00]
        y: [[ 1.000e+00  1.000e+00 ...  7.618e-01  9.999e-01]
            [ 0.000e+00 -9.990e-04 ...  6.477e-01  1.684e-03]]
      sol: None
 t_events: None
 y_events: None
     nfev: 62
     njev: 0
      nlu: 0, {y: (0, 2)})
>>> NSolveODE([x(t).diff(t), y(t), y(t).diff(t), -x(t)], [1, 0], (0, 6.28))
(  message: The solver successfully reached the end of the integration interval.
  success: True
   status: 0
        t: [ 0.000e+00  9.990e-04  1.099e-02  1.109e-01  7.602e-01
             1.693e+00  2.682e+00  3.662e+00  4.578e+00  5.577e+00
             6.280e+00]
        y: [[ 1.000e+00  1.000e+00 ...  7.618e-01  9.999e-01]
            [ 0.000e+00 -9.990e-04 ...  6.477e-01  1.684e-03]]
      sol: None
 t_events: None
 y_events: None
     nfev: 62
     njev: 0
      nlu: 0, {x: (0, 1), y: (1, 1)})
```

## `numerator(f)`

Returns the numerator of $`f`$.

**Examples**

```
>>> numerator((3*x**2 + 1) / (2*x - 1))
3*x**2 + 1
>>> numerator(5 / 3)
5
>>> numerator(10 / 6)
5
>>> numerator(15 / 3)
5
>>> numerator(2/3 + 1/15)
11
>>> numerator(a/b)
a
>>> numerator(simplify(a + b/c))
a + b/c
```

## `OsculatingCircle(P, f)`

| Parameter | Value               |
| --------- | ------------------- |
| `P`       | tuple               |
| `f`       | expression or curve |

Returns the osculating circle at a point $`x_0`$ at $`f`$.

If $`f`$ is a cartesian curve $`f(x)`$, we derive the equation for the osculating circle at $`x = x_0`$ as such:

The curvature $`\kappa = \frac{|f''(x)|}{(1 + f'(x)^2)^{\frac{3}{2}}}`$, then $`R = \frac{1}{\kappa}`$. The equation for the normal unit vector is then

$`\hat{N} = \left[\begin{array}{cc} -f'(x_0) \\ 1 \\ \end{array}\right]`$

Then the curvature vector is $`\hat{C} = \left[\begin{array}{cc} x_0 \\ y_0 \\ \end{array}\right] + R\cdot N`$. Finally, the equation for the osculating circle is

$`(x - C_{x})^2 + (y - C_{y})^2 - R^2`$

If $`f`$ is a parametric curve $`[x(t), y(t)]`$, we derive the equation for the osculating circle at $`t = t_0`$ as such:

The curvature $`\kappa = \frac{\left| x'(a)y''(a) - y'(a)x''(a)\right|}{(x'(a)^2+y'(a)^2)^{\frac{3}{2}}}`$, then $`R = \frac{1}{\kappa}`$. The equation for the normal unit vector is 

$`\hat{N} = \frac{1}{\sqrt{x'(t)^2 + y'(t)^2}} \cdot \left[\begin{array}{cc} -y'(t) \\ x'(t) \end{array}\right]`$.

The scalar curvature is then $`\kappa_s = \frac{x'(t)y''(t) - y'(t)x''(t)}{(x'(t)^2+ y'(t)^2)^{\frac{3}{2}}}`$

Then the curvature vector is

$`C = \left[\begin{array}{cc} x(t_0) \\ y(t_0) \end{array}\right] + \frac{1}{\kappa_s}\cdot \hat{N}`$

Finally, the equation for the circle is

$`(x - C_{x})^2 + (y - C_{y})^2 - R^2`$

**Examples**

```
>>> OsculatingCircle((0, 0), x**2)
x**2 + (y - 1/2)**2 - 1/4
>>> OsculatingCircle((1, 0), Curve((cos(t), sin(t)), (t, 0, 2*pi)))
(2*sin(t) - sin(1))**2 + (2*cos(t) - cos(1))**2 + zoo
```

## `ParametricDerivative(x_t, y_t)`

Returns the parametric derivative of a 2-dimensional parametric curve. It is defined as

$`\left[\begin{array}{cc} x(t) \\ \frac{y'(t)}{x'(t)} \end{array}\right]`$

**Examples**

```
>>> ParametricDerivative(2*t, t**2)
Matrix([[2*t], [t]])
```

## `PartialFractions(f, variable=None)`

| Parameter  | Value                                   |
| ---------- | --------------------------------------- |
| `f`        | expression                              |
| `variable` | variable (defaults to $`x`$ if omitted) |

Performs partial fraction decomposition on $`f`$. Let $`f`$ be a rational function, then we can write a rational function as a sum of simpler fractions. We first compute the factorization of the numerator over the complex numbers and write $`f`$ as

$`\sum_{i=1}^{n}\frac{a_i}{(x - x_i)^k}`$

where $`x_i`$ are the roots of the numerator and $`k`$ is an integer. Then using the method of undertermined coefficients, we solve for the constants $`a_i`$ in the numerator.

**Examples**

```
>>> PartialFractions(x**2 / (x**2 - 2*x + 1))
1 + 2/(x - 1) + (x - 1)**(-2)
>>> PartialFractions(a**2 / (a**2 - 2*a + 1))
1 + 2/(a - 1) + (a - 1)**(-2)
```

## `PathParameter(x_t, y_t, P, t, t_start, t_end)`

| Parameter | Value      |
| --------- | ---------- |
| `x_t`     | expression |
| `y_t`     | expression |
| `P`       | tuple      |
| `t`       | variable   |
| `t_start` | number     |
| `t_end`   | number     |

Checks whether a point is on a parametric curve $`[x(t), y(t)]`$ and how far it is along the curve.

**Examples**

```
>>> def f(x):
...     return x**2 + x - 1
>>> A = (1, 1)
>>> PathParameter(t, f(t), A, t, 0, 3)
0.3333333333333333
```

## `polynomial(f, variable=None)`

| Parameter  | Value                                   |
| ---------- | --------------------------------------- |
| `f`        | expression or list                      |
| `variable` | variable (defaults to $`x`$ if omitted) |

Creates a polynomial with respect to a variable from an expression. If $`f`$ is a list, it returns an interpolating polynomial of degree $`n-1`$ through the points.

Let $`{(x_1, y_1),..., (x_n, y_n)}`$ be points in the plane. Then by using the method of undetermined coefficients, and assuming a polynomial model of the form

$`a_nx^n +...+ a_0`$

we solve the system

$`\begin{array}{cc} a_nx_{1}^{n} +...+ a_0x_1 = y_1 \\ ... \\ a_nx_{n}^{n} +...+ a_0x_n = y_n \end{array}`$

for the coefficients. Note that an interpolating polynomial will diverge rapidly outside the datapoints and interpolation can become imprecise between the datapoints. The latter thing is known as Runge's phenomenon.

**Examples**

```
>>> polynomial((x - 3)**2)
Poly(x**2 - 6*x + 9, x, domain='ZZ')
>>> polynomial(y**2 + (x + y)**2)
Poly(x**2 + 2*y*x + 2*y**2, x, domain='ZZ[y]')
>>> polynomial(2*x**3 - 1*x**2 + 0*x + 4)
Poly(2*x**3 - x**2 + 4, x, domain='ZZ')
>>> polynomial([(1, 1), (2, 3), (3, 6)])
x**2/2 + x/2
>>> polynomial((x - 3)**2 + (a + x)**2)
Poly(2*x**2 + (2*a - 6)*x + a**2 + 9, x, domain='ZZ[a]')
>>> polynomial((x - 3)**2 + (a + x)**2, a)
Poly(a**2 + 2*x*a + 2*x**2 - 6*x + 9, a, domain='ZZ[x]')
```

## `RectangleSum(f, a, b, n, d)`

| Parameter | Value                  |
| --------- | ---------------------- |
| `f`       | function               |
| `a`       | number                 |
| `b`       | number                 |
| `n`       | number                 |
| `d`       | number between 0 and 1 |

Computes the Riemann sum of $`f(x)`$ from $`x = a`$ to $`x = b`$ with $`n`$ rectangles and $`d`$ as the position for the start of the rectangle.

**Examples**

```
>>> RectangleSum(x**2, -2, 4, 6, 0.5)
23.5
```

## `RemovableDiscontinuity(f)`

Computes all removable discontinuities of a function $`f(x)`$.

Let $`f(x)`$ be a function be undefined at $`x = a`$. If

$`\lim_{x\to a}f(x) = L`$

then $`f(a) = L`$.

**Examples**

```
>>> RemovableDiscontinuity((3 - x)/(2*x**2 - 6*x))
[(3, -1/6)]
```

## `root(f, a, b)`

| Parameter | Value                                                                                                  |
| --------- | ------------------------------------------------------------------------------------------------------ |
| `f`       | function                                                                                               |
| `a`       | number (defaults to exact root-finding if omitted)                                                     |
| `b`       | number (defaults to exact root-finding if omitted or defaults to initial guess if only `b` is omitted) |

Computes all roots of $`f(x)`$ in an interval $`[a, b]`$ numerically. If `a` and `b` are given, we use the bisection method to numerically compute the root.

Let $`f(a)`$ and $`f(b)`$ have opposite signs in the interval $`[a, b]`$. By the Intermediate Value Theorem, $`f(x)`$ must take on every real value between $`x = a`$ and $`x = b`$ which means $`f(c) = 0`$ for $`c = \frac{a + b}{2}`$. Then we can halve the interval and get a better approximation for the root. From there we can keep going and keep halving the interval and get better and better approximations for the root.

**Examples**

```
>>> root(0.1*x**2 - 1.5*x + 5)
[5.00000000000000, 10.0000000000000]
>>> root(0.1*x**2 - 1.5*x + 5, 6)
{'x': 5.0}
>>> root(0.1*x**2 - 1.5*x + 5, 8, 13)
10.0
>>> root(x**3 - 3*x**2 - 4*x + 12)
[-2, 2, 3]
```

## `RootList(values)`

| Parameter | Value |
| --------- | ----- |
| `values`  | list  |

Converts a list of values to a list of points.

**Examples**

```
>>> RootList([3, 4, 5, 2, 1, 3])
[(3, 0), (4, 0), (5, 0), (2, 0), (1, 0), (3, 0)]
```

## `roots(f, a, b)`

| Parameter | Value    |
| --------- | -------- |
| `f`       | function |
| `a`       | number   |
| `b`       | number   |

Computes all roots of $`f(x)`$ in an interval $`[a, b]`$ numerically. If `a` and `b` are given, we use the bisection method to numerically compute the root.

Let $`f(a)`$ and $`f(b)`$ have opposite signs in the interval $`[a, b]`$. By the Intermediate Value Theorem, $`f(x)`$ must take on every real value between $`x = a`$ and $`x = b`$ which means $`f(c) = 0`$ for $`c = \frac{a + b}{2}`$. Then we can halve the interval and get a better approximation for the root. From there we can keep going and keep halving the interval and get better and better approximations for the root.

**Examples**

```
>>> roots(3*x**3 + 3*x**2 - x, -2, 1)
Error: Bisection did not converge
```

## `SolveODE(equations, initial_conditions=None)`

| Parameter            | Value                                                                                     |
| -------------------- | ----------------------------------------------------------------------------------------- |
| `equations`          | list of alternating left and right sides                                                  |
| `initial_conditions` | dictionary of initial condititons (defaults to computing the general solution if omitted) |

Solves a system of ordinary differential equations.

**Examples**

```
>>> SolveODE([y(x).diff(x), 2*x / y(x)])
[Eq(y(x), -sqrt(C1 + 2*x**2)), Eq(y(x), sqrt(C1 + 2*x**2))]
>>> SolveODE([y(x).diff(x), y(x)/x], {y(1): 2})
Eq(y(x), 2*x)
>>> SolveODE([y(x).diff(x), -x*y(x)])
Eq(y(x), C1*exp(-x**2/2))
>>> SolveODE([y(x).diff(x), -x/y(x)])
[Eq(y(x), -sqrt(C1 - x**2)), Eq(y(x), sqrt(C1 - x**2))]
>>> SolveODE([y(x).diff(x, 2) + x**2*y(x).diff(x) + 2*x*y(x), 2*x**2 + x])
Error: The given ODE Derivative(y(x), x) - 2 + 2*y(x)/x - 1/x + Derivative(y(x), (x, 2))/x**2 cannot be solved by the factorable group method
>>> SolveODE([y(x).diff(x), y(x)/x])
Eq(y(x), C1*x)
>>> SolveODE([y(x).diff(x, 2) - 3*y(x).diff(x) + 2, x], {y(2): 3, y(x).diff(x).subs(x, 1): 2})
Eq(y(x), -x**2/6 + 5*x/9 + 16*exp(-3)*exp(3*x)/27 - 16*exp(3)/27 + 23/9)
>>> SolveODE([v(w).diff(w), v(w)/w], {v(1): 2})
Eq(v(w), 2*w)
>>> SolveODE([v(w).diff(w), v(w)/w], {v(1): 2, v(w).diff(w).subs(w, 0): 2})
Eq(v(w), 2*w)
```

## `spline(P, n, f)`

| Parameter | Value    |
| --------- | -------- |
| `P`       | list     |
| `n`       | number   |
| `f`       | function |

Computes a spline polynomial interpolation for a list of points in the plane.

**Examples**

```
>>> spline([(1, 1), (2, 3), (3, 6)], 3, x - 4)
[(1, 1), (2, 3), (3, 6)]
```

## `svd(A)`

Computes the Singular Value Decomposition of a matrix $`A`$.

Let $`A`$ be an $`m\times n`$ matrix with complex entries. Then we can factor $`A`$ as

$`A = USV^*`$

Here, U is an $`m\times m`$ complex unitary matrix, $`S`$ is an $`m\times n`$  rectangular diagonal matrix with nonnegative real numbers on the diagonal and $`V^*`$ is the conjugate transpose of $`V`$.

**Examples**

```
>>> svd([[3, 1, 1], [-1, 3, 1]])
{'U': Matrix([
[-sqrt(2)/2, sqrt(2)/2],
[ sqrt(2)/2, sqrt(2)/2]]), 'S': Matrix([
[sqrt(10),         0],
[       0, 2*sqrt(3)]]), 'V': Matrix([
[-2*sqrt(5)/5, sqrt(6)/6],
[   sqrt(5)/5, sqrt(6)/3],
[           0, sqrt(6)/6]])}
```

## `TaylorPolynomial(f, a, n, variable=None)`

| Parameter  | Value                                   |
| ---------- | --------------------------------------- |
| `f`        | function                                |
| `a`        | number                                  |
| `n`        | number                                  |
| `variable` | variable (defaults to $`x`$ if omitted) |

Computes the Taylor series of $`f(x)`$ around $`x = a`$ to order $`n`$. Note that it does not return the error term.

Let $`f(x)`$ be an infinitely differentiable function at $`x = a`$, then the Taylor series of $`f(x)`$ around $`x = a`$ is given by

$`\sum_{n=0}^{\infty}\frac{f^{(n)}(a)}{n!}(x - a)^n`$

Here, $`f^{(n)}(x)`$ denotes the $`n`$-th derivative of $`f(x)`$. If a function admits such a Taylor series representation, it is called an analytic function. However, this fails if $`f(x)`$ is not differentiable at $`x = a`$ which is when the series is undefined, converges to the wrong function or becomes a finite series after $`n`$ terms as all higher derivatives in this case are 0.

**Examples**

```
>>> TaylorPolynomial(x**2, 3, 1)
6*x - 9
>>> TaylorPolynomial(x**2, a, 1)
a**2 + 2*a*(-a + x)
>>> TaylorPolynomial(x**3*sin(y), 3, 2, x)
9*(x - 3)**2*sin(y) + 27*(x - 3)*sin(y) + 27*sin(y)
>>> TaylorPolynomial(x**3*sin(y), 3, 2, y)
-x**3*(y - 3)**2*sin(3)/2 + x**3*(y - 3)*cos(3) + x**3*sin(3)
```

## `TrapezoidSum(f, a, b, n)`

Computes the trapozoid Riemann sum of $`f(x)`$ from $`x = a`$ to $`x = b`$.

**Examples**

```
>>> TrapezoidSum(x**2, -2, 3, 5)
12.5000000000000
```

## `TrigCombine(expression, target=None)`

| Parameter    | Value                                                                                 |
| ------------ | ------------------------------------------------------------------------------------- |
| `expression` | expression                                                                            |
| `target`     | expression (defaults to rewriting using standard trigonometric identities if omitted) |

Combines trigonometric expressions into sums with respect to `target`.

**Examples**

```
>>> TrigCombine(sin(x)*cos(3*x))
sin(x)*cos(3*x)
>>> TrigCombine(sin(x) + cos(x))
sqrt(2)*sin(x + pi/4)
>>> TrigCombine(sin(x) + cos(x), sin)
sqrt(2)*sin(x + pi/4)
>>> TrigCombine(sin(p)*cos(3*p))
sin(p)*cos(3*p)
```

## `TrigExpand(expression, target=None, TargetVariable1=None, TargetVariable2=None)`

| Parameter         | Value                                                                                 |
| ----------------- | ------------------------------------------------------------------------------------- |
| `expression`      | expression                                                                            |
| `target`          | expression (defaults to expanding using standard trigonometric identities if omitted) |
| `TargetVariable1` | expression (defaults to expanding with respect to `target` if omitted)                |
| `TargetVariable2` | expression (defaults to expanding with respect to `TargetVariable1` if omitted)       |

| Errors       | Cause                                                                             |
| ------------ | --------------------------------------------------------------------------------- |
| `ValueError` | If `target` is omitted but `TargetVariable1` or `TargetVariable2` are not omitted |

Expands products of trigonometric functions into sums.

**Examples**

```
>>> TrigExpand(tan(x + y))
(tan(x) + tan(y))/(-tan(x)*tan(y) + 1)
>>> TrigExpand(sin(x)*sin(x/3))
sin(x/3)*sin(x)
>>> TrigExpand(tan(x + y), tan)
(tan(x) + tan(y))/(-tan(x)*tan(y) + 1)
>>> TrigExpand(sin(x), sin, x/2)
sin(x)
>>> TrigExpand(sin(x)/(1 + cos(x)), tan, x/2)
sin(x)/(cos(x) + 1)
>>> TrigExpand(csc(x) - cot(x) + csc(y) - cot(y), tan, x/2, y/2)
-cot(x) - cot(y) + 1/sin(y) + 1/sin(x)
```

## `TrigSimplify(expression)`

Simplifies trigonometric expressions.

**Examples**

```
>>> TrigSimplify(1 - sin(x)**2)
cos(x)**2
>>> TrigSimplify(sin(x)**2 - cos(x)**2 + 1)
2*sin(x)**2
```

## `UpperSum(f, a, b, n)`

Computes the upper Riemann sum of $`f(x)`$ from $`x = a`$ to $`x = b`$.

**Examples**

```
>>> UpperSum(x**2, -2, 4, 6)
35.0000000000000
```
