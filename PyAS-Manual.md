# Section 1 – Introduction

**What is PyAS?**

PyAS is a computer algebra system written in Python. In order to install
it go to <https://github.com/PyAS-dev/PyAS>. More information can be
found on the official repo in the installation link.

**Prequisites and Dependencies**

- Python 3

- SymPy

- mpmath

Since sympy is not a part of Python’s built-in libraries, you must
install it via the terminal. To install type

pip install sympy

into the terminal.

The reason sympy is required is because it is a powerful library for
symbolic computation which allow computers to essentially perform
operations on variables and not just numbers. mpmath may not be need to
installed as downloading sympy will allow mpmath to be downloaded
automatically

# Section 2 – Basics of PyAS

While using PyAS you may find some differences than in normal math,
which this section will address.

Firstly some mathematical constants will change.

Euler’s number $`e`$ is represented by E and the imaginary unit
$`i = \sqrt{- 1}`$ is represented by I. The reason is because e and i
are usually variable names and could be overwritten and because
mathematicians are used to i. Although it isn’t a mathematical constant
infinity is represented as oo as it is easy to type.

Next some operators will change.

Due to python’s limitations you will need to explicitly reference
multiplication in your expressions so you need to write 2\*x instead of
2x. For arguments where you need to enter vectors you can pass them as a
list. For example the vector $`\left\lbrack \begin{array}{r}
1 \\
2 \\
3
\end{array} \right\rbrack`$ is written as \[1, 2, 3\]. In most commands
in the linear algebra module you need to pass matrices which is
represented as Matrix() where the entries are a list of lists. So the
matrix $`\begin{bmatrix}
1 & 2 \\
3 & 4
\end{bmatrix}`$ is written as Matrix(\[\[1, 2\], \[3, 4\]\]). To call a
function you write your function’s name and then the function’s
arguments inside the parenthesis. So it’s f(argument1, argument2,…).
Where f is the function name and each of the arguments could be numbers,
functions, vectors, lists, matrices and other functions.

# Section 3

**Notes**

All trigonometric functions will assume the argument is in radians

For complex inputs it will return the principal branch

Note that absolute_value, sign, dirac and heaviside assume inputs are
real numbers

For bezier_curve, turn the points into vectors like this: vector(x, y)
| Command | Description |
|----|----|
| random(x) | Generates a random float in the interval $`\lbrack 0,\ 1)`$ |
| sqrt(x) | $`\sqrt{x}`$. Returns the principal square root |
| cbrt(x) | $`\sqrt[3]{x}`$. Returns the principal cube root |
| nroot(x, n) | $`\sqrt[n]{x}`$. Returns the principal $`n`$-th root |
| absolute_value(x) | $`\left|x\right|`$. Returns absolute values of a number |
| sign(x) | Returns the sign of a number, 1 for positive, 0 for 0 and -1 for negative numbers |
| arg(z) | Returns the argument or angle $`\theta`$ of a complex number in radians |
| conjugate(z) | Returns the complex conjugate for a complex number |
| real(z) | Returns the real part of a complex number. Note that it only performs elementary analysis and will fail for complicated expressions |
| imaginary(z) | Returns the imaginary part of a complex number. Note that it only performs elementary analysis and will fail for complicated expressions |
| floor(x) | Returns the largest integer smaller than $`x`$. For complex numbers it will take the floor of the real and imaginary parts separately |
| ceil(x) | Returns the smallest integer greater than $`x`$. For complex numbers it will take the ceiling of the real and imaginary parts separately. |
| nearest_integer(x) | Returns the closest integer to $`x`$ |
| fractional_part(x) | Returns the decimal part of a float |
| log(x, b) | $`\log_{b}(x)`$. Returns the logarithm with base $`b`$ |
| exp(x) | $`\exp(x)`$. The exponential function. |
| ln(x) | $`\ln(x)`$. Here $`\ln(x)`$ denotes the natural logarithm. Note that it has a branch cut along the negative real axis. |
| log10(x) | $`\log(x)`$. Here $`\log(x)`$ denotes the logarithm with base 10. |
| log2(x) | $`\log_{2}(x)`$. Returns the logarithm with base 2 |
| sin(x) | $`\sin(x)`$. Returns the sine |
| cos(x) | $`\cos(x)`$. Returns the cosine |
| tan(x) | $`\tan(x)`$. Returns the tangent which has the formula $`\frac{\sin(x)}{\cos(x)}`$ |
| sec(x) | $`\sec(x)`$. Returns the secant which has the formula $`\frac{1}{\cos(x)}`$ |
| csc(x) | $`\csc(x)`$. Returns the cosecant which has the formula $`\frac{1}{\sin(x)}`$ |
| cot(x) | $`\cot(x)`$. Returns the cotangent which has the formula $`\frac{\cos(x)}{\sin(x)}`$ |
| arcsin(x) | $`\arcsin(x)`$. Returns the inverse sine |
| arccos(x) | $`\arccos(x)`$. Returns the inverse cosine |
| arctan(x) | $`\arctan(x)`$. Returns the inverse tangent |
| arctan2(y, x) | Returns the quadrant-aware arctangent for a point $`(x,\ y)`$. Note that arctan2(0, 0) will return undefined. If either $`x`$ or $`y`$ is complex it will return $`- i\ln\left( \frac{x + iy}{\sqrt{x^{2} + y^{2}}} \right)`$ |
| sinh(x) | Returns the hyperbolic sine which has the formula $`\frac{e^{x} - e^{- x}}{2}`$ |
| cosh(x) | Returns the hyperbolic cosine which has the formula $`\frac{e^{x} + e^{- x}}{2}`$ |
| tanh(x) | Returns the hyperbolic tangent which as the formula $`\frac{\sinh(x)}{\cosh(x)}`$ |
| sech(x) | Returns the hyperbolic secant which has the formula $`\frac{2}{e^{x} + e^{- x}}`$ |
| csch(x) | Returns the hyperbolic cosecant which has the formula $`\frac{2}{e^{x} - e^{- x}}`$ |
| coth(x) | Returns the hyperbolic cotangent which has the formula $`\frac{\cosh(x)}{\sinh(x)}`$ |
| arcsinh(x) | Returns the inverse hyperbolic sine |
| arccosh(x) | Returns the inverse hyperbolic cosine |
| arctanh(x) | Returns the inverse hyperbolic tangent |
| gamma(x) | Returns the gamma function which analytically continues the factorial to complex numbers. This has poles at all negative integers. |
| lower_incomplete_gamma(a, x) | Returns the lower incomplete gamma function which can be defined as the meromorphic continuation of $`\gamma(s,\ x) = \int_{0}^{x}{t^{s - 1}e^{- t}dt}`$ |
| gamma_regularized(a, x) | Returns the regularized gamma function which is the cumulative distribution function for gamma variables with shape parameter $`s`$ and scale parameter 1 |
| psi(x) | Computes the digamma function which is the first logarithmic derivative ($`(\ln(\Gamma(z)))'`$)of the gamma function |
| beta(a, b) | Computes the beta function also known as the Euler integral of the 1<sup>st</sup> kind. In terms of the gamma function it is $`\frac{\Gamma(a)\Gamma(b)}{\Gamma(a + b)}`$, often used in probability and statistics. |
| incomplete_beta(a, b, x) | Computes the incomplete beta function which is defined as $`I_x\left(a,b\right) = \int_0^xt^{a - 1}\left(1 - t\right)^{b - 1}dt`$. For $`x = 1`$ it coincides with the beta function |
| beta_regularized(a, b, x) | Computes the regularized beta function which is the cumulative distribution function of the beta distribution |
| erf(x) | Computes the Gauss error function which has the formula $`\frac{2}{\sqrt{\pi}}\int_{0}^{x}{e^{{- t}^{2}}dt}`$ |
| nPr(n, r) | Returns the number of ways to choose $`r`$ elements from a set of $`n`$ elements without replacement and taking into account order. It has the formula $`\frac{n!}{(n - r)!}`$ |
| nCr(n, r) | Return the binomial coefficient $`\binom{n}{r}`$ which counts the number of ways to select $`r`$ objects from a set of $`n`$ objects without replacement or order. It has the formula $`\frac{n!}{r!(n - r)!}`$ |
| sin_integral(x) | Computes the sine integral which is $`\int_{0}^{x}{\frac{\sin(t)}{t}dt}`$ |
| cos_integral(x) | Computes the cosine integral. It’s formula is $`- \int_{x}^{\infty}{\frac{\cos(t)}{t}dt}`$. Note that it is defined only for positive $`x`$. For complex inputs it’s defined for all $`\mathfrak{R}(z) > 0`$ |
| exp_integral(x) | Computes the exponential integral which is defined as $`\int_{- \infty}^{x}{\frac{e^{t}}{t}dt}`$ |
| zeta(s) | Computes the Riemann Zeta function. Note that it does not implement the analytical continuation to $`\mathfrak{R}(s) < 1`$ |
| dirac(x) | Return the Dirac-delta function which is 0 everywhere except for $`x = 0`$ where it is $`\infty`$. |
| heaviside(x) | Returns the Heaviside step function where the convention is 1 for $`x = 0`$ |
| common_denominator(P1, Q1, P2, Q2) | Computes the common denominator for 2 rational functions |
| complete_square(b, c) | Completes the square for $`x^{2} + bx + c`$ |
| vector_cross_product(u, v) | Returns the cross product for 2 vectors $`\overrightarrow{u}`$ and $`\overrightarrow{v}`$ in 3D space |
| complex_solutions(left, right) | Solves an equation over the complex numbers |
| complex_solutions_system(left1, right1, left2, right2) | Solves a system of equations over the complex numbers |
| division_integer(a, b) | Returns quotient after division |
| division_polynomial(P, Q) | Returns the quotient and remainder after polynomial division |
| divisiors_count(n) | Returns the number of divisors of $`n`$ |
| divisors_list(n) | Returns a list of all divisors of $`n`$ |
| sigma(n) | Computes the divisor sum function. Which computes the sum of all positive divisors of an integer $`n`$ |
| vector_dot_product(u, v) | Computes the dot product for 2 vectors $`\overrightarrow{u}`$ and $`\overrightarrow{v}`$ |
| expand(expression) | Expands an expression |
| factorise(expression) | Factors an expression to be irreducible over the rational numbers |
| from_base(n_string, base) | Converts a number from a specified base |
| gcd(*numbers) | Computes the greatest common divisors of a list of numbers |
| irrational_factor(expression) |  |
| is_factored(expression) | Checks if an expression is factored. If it is factored it returns True, otherwise False |
| is_prime(n) | Checks whether an integer $`n`$ is prime. For $`n < 2^{64}`$ it will always succeed and for small numbers a deterministic Miller-Rabin test is performed. For higher values it uses the Strong Bailie-PSW probabilistic test. |
| lcm(*numbers) | Returns the least common multiple of a list of numbers |
| maximum(*numbers) | Returns the maximum value of a list of numbers |
| minimum(*numbers) | Returns the minimum value of a list of numbers |
| mod_number(a, n) | Returns the quotient after division |
| mod_polynomial(P, Q) | Returns the remainder after polynomial division |
| next_prime(n) | Returns the smallest prime larger than $`n`$ |
| n_solutions(left, right, start) | Solves an equation numerically. Note that it fail to converge to the actual solution if given a bad starting point |
| previous_prime(n) | Returns the largest prime smaller than $`n`$ |
| prime_factors(n) | Returns a dictionary containing the prime factorization of $`n`$. The keys of the factorization are the prime numbers and the values are their multiplicity |
| simplify(expression) | Simplifies an expression |
| solve_equation(left, right) | Solves an equation symbolically. Note that highly nested expressions will fail |
| solve_inequality(expression) | Solves a univariate inequality |
| to_base(n, base) | Converts a number to a specified base |
| asymptote_conic(a, b) | Computes the asymptote of a conic given the coefficients $`a`$ and $`b`$ |
| asymptote_function(P, Q) | Computes the asymptote of a rational function |
| bezier_curve(P0, P1, P2, P3) | Gives the parametric function for a cubic Bezier curve through 4 points. Note that you need to represent the points as vectors |
| coefficients_polynomial(P) | Returns all coefficients of a polynomial |
| coefficients_conic(f) | Returns all coefficients of a conic |
| complex_roots(P) | Computes the complex roots of a polynomial |
| curvature_function(f) | Computes the curvature of a function |
| curvature_parametric(x_t, y_t) | Computes the curvature of a parametric curve |
| curvature_vector_function(f) | Computes the curvature vector of a function |
| curvature_vector_parametric(x_t, y_t) | Computes the curvature vector of a parametric curve |
| curve(x_t, y_t, a, b) | Returns a curve $`(x(t),\ y(t))`$ from $`t = a`$ to $`t = b`$ |
| degree(P) | Returns the degree of a polynomial. Note that the degree of the zero polynomial is $`- \infty`$ |
| denominator(f) | Computes the denominator of a fraction |
| derivative_single_variable(f, n) | Computes the $`n`$-th derivative of a function $`f(x)`$ |
| partial_derivative(f, var, n) | Computes the $`n`$-th partial derivative of $`f(x_{1},\ x_{2},\ldots,\ x_{k})`$ with respect to a variable $`x_{i}`$ |
| factors_polynomial(P) | Factors a polynomial |
| factors_integer(n) | Computes the prime factorization of an integer |
| implicit_derivative(f) | Computes the implicit derivative of a function $`f(x,\ y)`$ |
| inflection_point(P) | Computes the inflection points of a function which is where the second derivative changes sign |
| integral(f, var) | Computes antiderivative with respect to a variable. This uses the Risch-Norman algorithm which tells us if the function has an elementary antiderivative and otherwise it uses the heuristic Risch-Norman algorithm for non-elementary functions |
| definite_integral(f, a, b, var) | Computes the definite integral with respect to a variable. Then it computes the final value using the fundamental theorem of calculus, see integral for information on finding the antiderivative |
| integral_between(f, g, a, b) | Computes the area between 2 functions. Note that in the interval $`\lbrack a,\ b\rbrack`$, $`f(x)`$ must be greater than $`g(x)`$ |
| is_vertex_form(f) | Checks if a quadratic is in vertex form or that it can be written of the form $`a\left( x \middle| \frac{b}{2a} \right)^{2} + k`$ |
| iteration(f, x0, n) | Returns the $`n`$-th term of a sequence $`\{ x_{n}\}`$, given the first term $`x_{0}`$ |
| iteration_list(f, x0, n) | Returns a list of a sequence $`\{ x_{n}\}`$ given the first term $`x_{0}`$ |
| left_sum(f, a, b, n) | Returns the left Riemann Sum for a definite integral given $`n`$ rectangles |
| limit(f, a) | Computes the limit as $`x`$ goes towards $`a`$ via the Gruntz Algorithm |
| limit_above(f, a) | Computes the limit as it approaches $`x = a`$ from the right |
| limit_below(f, a) | Computes the limit as it approaches $`x = a`$ from the left |
| lower_sum(f, a, b, n) | Computes the lower Riemann Sum given $`n`$ rectangles |
| n_integral(f, a, b) | Computes the definite integral numerically |
| normalize_number(A) | Normalises a list of numbers $`A`$ to the interval $`\lbrack 0,\ 1\rbrack`$ |
| normalize_vector(v) | Normalises a vector to the unit vector |
| n_solve_ode(left, right) | Solves an ordinary differential equation numerically |
| numerator(f) | Extracts the numerator of a fraction |
| osculating_circle(f, P) | Returns the equation for an osculating circle at a point which is the circle that best “kisses” the curve |
| parametric_derivative(x_t, y_t) | Computes the parametric derivative for a parametric curve |
| partial_fractions(f) | Computes the partial fraction decomposition of a rational function. Note that it will perform it over the rational numbers |
| path_parameter(x_t, y_t, P, t_start, t_end) | Computes whether a point is on a parametric curve or not, and if it is returns how far it’s come |
| polynomial(f) | Creates a polynomial expression |
| polynomial_interpolation(f, n, p_x, p_y) | Creates a polynomial interpolation given $`n`$ points |
| rectangle_sum(f, a, b, n, d) | Computes the rectangular sum of a function |
| removable_discontinuity(P, Q) | Detects removable discontinuities for a rational function |
| right_sum(f, a, b, n) | Computes the Right Riemann Sum |
| root_polynomial(P) | Computes the roots of a polynomial |
| root_initial_value(P, x0) | Computes the roots of a polynomial given an initial value $`x_{0}`$ |
| root_interval(P, a, b, tolerance, max_iterations) | Computes the roots of a polynomial inside the interval $`\lbrack a,\ b\rbrack`$. You can also select the precision and the maximum number of iterations it will try |
| root_list(values) | Lists the roots for a list of values |
| solve_ode(left, right) | Solves an ordinary differential equation symbolically. Note that the $`n`$th derivative of the unknown function $`y(x)`$ is written as y(x).diff(x, n) |
| spline(n, x, y, order) | Computes the equation for a spline interpolation between $`n`$ points of order $`m`$ |
| svd(A) | Computes the Condensed Singular Value decomposition of a matrix $`A`$. This will return the matrices $`U`$, $`S`$ and $`V`$. Here $`U`$ and $`V`$ are column orthogonal matrices and $`S`$ is a diagonal matrix that contains the singular values of $`A`$. |
| taylor_polynomial(f, a, n) | Computes the Taylor series expansion for a function around $`x = a`$ to degree $`n`$ |
| trapezoid_sum(f, a, b, n) | Computes the Trapezoid approximation for the definite integral with $`n`$ trapezoids |
| trig_expand(expression) | Expands a trigonometric expression |
| trig_combine(expression) | Simplifies and expands a trigonometric expression using trigonometric identities |
| trig_simplify(expression) | Simplifies a trigonometric expression |
| turning_point(f) | Computes the turning points of a function which is where the first derivative changes sign |
| upper_sum(f, a, b, n) | Computes the upper Riemann sum |
| apply_matrix(M, P) | Transforms a matrix using a point |
| det(M) | Computes the determinant of a matrix. Note that for $`2 \times 2`$ and $`3 \times 3`$ matrices it uses hardcoded formulas. For larger matrices it uses the Bareiss algorithm |
| dimension(M) | Gives the size of a matrix as a tuple of the form $`(n,\ m)`$ where $`n`$ is the number of columns and $`m`$ is the number of rows |
| identity_matrix(n) | Creates the $`n \times n`$ identity matrix |
| invert(M) | Computes the inverse of a matrix, denoted $`M^{- 1}`$. If the determinant is 0 (singular matrix), it will raise an error as singular matrices have no inverses |
| rank(M) | Returns the rank of a matrix |
| perpendicular_vector(v) | Computes the perpendicular vector to for a known vector |
| rref(M) | Computes the reduced row-echelon form of a matrix |
| transpose(M) | Computes the transpose of a matrix, denoted $`M^{T}`$which is flipping the rows into columns and vice verse |
| unit_perpendicular_vector(a, b) | Computes the unit vector that’s also perpendicular to a vector $`\lbrack a,\ b\rbrack`$ |
| unit_vector(x, y) | Computes the unit vector for a vector $`\lbrack x,\ y\rbrack`$. Note that if the vector is the zero vector $`\overrightarrow{0}`$, it will indicate that the zero vector has no direction |
| vector(x, y) | Creates a vector $`\lbrack x,\ y\rbrack`$ |
