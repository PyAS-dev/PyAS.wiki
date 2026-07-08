| Description | Command |
|----|----|
| AsymptoteConic(a, b) | Computes the asymptotes of a conic |
| AsymptoteFunction(P, Q) | Computes the asymptotes of a rational function |
| ImplicitAsymptote(f) | Computes the asymptotes for an implicit curve |
| BezierCurve(P0, P1, P2, P3) | Gives the parametric function for a cubic Bezier curve through 4 points. Note that you need to represent the points as vectors |
| Coefficientspolynomial(P, variable) | Returns all coefficients of a polynomial with respect to a variable. |
| Coefficientsconic(f) | Returns all coefficients of a conic |
| CurvatureFunction(f, a) | Computes the curvature of a function at $`x = a`$ |
| CurvatureParametric(x_t, y_t, a) | Computes the curvature of a parametric curve at $`t = a`$ |
| CurvatureVectorFunction(f, a) | Computes the curvature vector of a function at $`x = a`$ |
| CurvatureVectorParametric(x_t, y_t, a) | Computes the curvature vector of a parametric curve at $`t = a`$ |
| curve(x_t, y_t, a, b) | Returns a curve $`(x(t),\ y(t))`$ from $`t = a`$ to $`t = b`$ |
| degree(P, variable) | Returns the degree of a polynomial with respect to a variable. Note that the degree of the zero polynomial is $`- \infty`$ |
| denominator(f) | Computes the denominator of a fraction |
| DerivativeSingleVariable(f, n) | Computes the $`n`$-th derivative of a function $`f(x)`$ |
| PartialDerivative(f, variable, n) | Computes the $`n`$-th partial derivative of $`f(x_{1},\ x_{2},\ldots,\ x_{k})`$ with respect to a variable $`x_{i}`$ |
| FactorsPolynomial(P) | Factors a polynomial |
| FactorsInteger(n) | Computes the prime factorization of an integer |
| ImplicitDerivative(f) | Computes the implicit derivative of a function $`f(x,\ y)`$ |
| InflectionPoint(P) | Computes the inflection points of a function which is where the second derivative changes sign |
| integral(f, variable) | Computes antiderivative with respect to a variable. This uses the Risch-Norman algorithm which tells us if the function has an elementary antiderivative and otherwise it uses the heuristic Risch-Norman algorithm for non-elementary functions |
| DefiniteIntegral(f, a, b, variable) | Computes the definite integral with respect to a variable. Then it computes the final value using the fundamental theorem of calculus, see integral for information on finding the antiderivative |
| IntegralBetween(f, g, a, b, variable) | Computes the area between 2 functions with respect to a variable. Note that in the interval $`\lbrack a,\ b\rbrack`$, $`f(x)`$ must be greater than $`g(x)`$ |
| IsVertexForm(f) | Checks if a quadratic is in vertex form or that it can be written of the form $`a\left( x \middle| \frac{b}{2a} \right)^{2} + k`$ |
| iteration(f, x0, n) | Returns the $`n`$-th term of a sequence $`\{ x_{n}\}`$, given the first term $`x_{0}`$ |
| IterationList(f, x0, n, variable) | Returns a list of a sequence $`\{ x_{n}\}`$ with respect to a variable, given the first term $`x_{0}`$ |
| LeftSum(f, a, b, n) | Returns the left Riemann Sum for a definite integral given $`n`$ rectangles |
| limit(f, a, variable) | Computes the limit with respect to a variable $`x_{i}`$ as $`x_{i}`$ goes towards $`a`$ via the Gruntz Algorithm |
| LimitAbove(f, a, variable) | Computes the limit with respect to a variable as it approaches $`x_{i} = a`$ from the right |
| LimitBelow(f, a, variable) | Computes the limit with respect to a variable, as it approaches $`x_{i} = a`$ from the left |
| LowerSum(f, a, b, n) | Computes the lower Riemann Sum given $`n`$ rectangles |
| NIntegral(f, a, b, variable) | Computes the definite integral numerically with respect to a variable. |
| NormalizeNumber(A) | Normalises a list of numbers $`A`$ to the interval $`\lbrack 0,\ 1\rbrack`$ |
| NormalizeVector(v) | Normalises a vector to the unit vector |
| NSolveODE(left, right, function, initial_conditions=None) | Solves an ordinary differential equation numerically. Pass your initial conditions as a dictionary where the entries are of this form `{y(a): b}` |
| NSolveODESystem(*equations, functions, initial_conditions=None) | Solves a system of ordinary differential equations numerically. Pass your equations as list, though note that the list must be of even length and the $`n`$-th derivative of a function $`y\left(x\right)`$ is written as `y(x).diff(x, n)`. Pass the functions you want to solve for as a list and the initial conditions as a dictionary where the entries are of this form `{y(a): b}` |
| numerator(f) | Extracts the numerator of a fraction |
| OsculatingCircle(f, P) | Returns the equation for an osculating circle at a point which is the circle that best “kisses” the curve |
| ParametricDerivative(x_t, y_t) | Computes the parametric derivative for a parametric curve |
| PartialFractions(f, variable) | Computes the partial fraction decomposition of a rational function with respect to a variable. Note that it will perform it over the rational numbers |
| PathParameter(x_t, y_t, P, t_start, t_end) | Computes whether a point is on a parametric curve or not, and if it is returns how far it’s come. Pass P as a list of the form `[x, y]` |
| polynomial(f, variable) | Creates a polynomial expression with respect to a variable. |
| PolynomialInterpolation(p_x, p_y) | Creates a polynomial interpolation given $`n`$ points. Pass the $`n`$ $`x`$-coordinates and $`y`$-coordinates as separate lists. |
| RectangleSum(f, a, b, n, d) | Computes the weighted rectangular sum of a function |
| RemovableDiscontinuity(P, Q) | Detects removable discontinuities for a rational function |
| RightSum(f, a, b, n) | Computes the Right Riemann Sum |
| Zeros(P) | Computes the roots of a polynomial |
| ZerosInitialValue(P, x0) | Computes the roots of a polynomial given an initial value $`x_{0}`$. Note that it may fail to converge if given a bad starting point. |
| ZerosInterval(P, a, b, tolerance, max_iterations) | Computes the roots of a polynomial inside the interval $`\lbrack a,\ b\rbrack`$. You can also select the precision and the maximum number of iterations it will try |
| ZerosList(values) | Lists the roots for a list of values |
| SolveODE(left, right, function, initial_conditions=None) | Solves an ordinary differential equation symbolically. Note that the $`n`$th derivative of the unknown function $`y(x)`$ is written as y(x).diff(x, n). Pass your initial conditions in a dictionary of the form `{y(a): b}` |
| SolveODESystem(*equations, functions, initial_conditions=None) | Solves a system of ordinary differential equations symbolically. Pass your equations as a list, but the length must be an even number. Then pass your initial conditions as a dictionary where the entries are of the form `{y(a): b}` |
| spline(n, x_values, y_values) | Computes the equation for a spline interpolation between $`n`$ points. Pass your $`x`$-coordinates and $`y`$-coordinates as seperate lists |
| svd(A) | Computes the Condensed Singular Value decomposition of a matrix $`A`$. This will return the matrices $`U`$, $`S`$ and $`V`$. Here $`U`$ and $`V`$ are column orthogonal matrices and $`S`$ is a diagonal matrix that contains the singular values of $`A`$. |
| TaylorPolynomial(f, a, n) | Computes the Taylor series expansion for a function around $`x = a`$ to degree $`n`$ |
| PartialTaylorPolynomial(f, variable, a, n) | Computes the partial Taylor polynomial of order $`n`$  with respect to a variable $`x_{i}`$ at $`x_{i} = a`$ |
| TrapezoidSum(f, a, b, n) | Computes the Trapezoid approximation for the definite integral with $`n`$ trapezoids |
| TrigExpand(expression, target) | Expands a trigonometric expression with respect to a target function |
| TrigEombine(expression, target) | Simplifies and expands a trigonometric expression using trigonometric identities  with respect to a target function |
| TrigSimplify(expression, target) | Simplifies a trigonometric expression with respect to a target function |
| TurningPoint(f) | Computes the turning points of a function which is where the first derivative changes sign |
| TurningPointInterval(f, a, b) | Computes the turning point of a function in the interval $`\left[a,b\right]`$ |
| UpperSum(f, a, b, n) | Computes the upper Riemann sum |
