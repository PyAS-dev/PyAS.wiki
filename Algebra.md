# Algebra

This module contains all current algebra commands.

Currently, no expansion to this module is planned.

## `CommonDenominator(f, g)`

**Parameters**

| Parameter | Value      |
| --------- | ---------- |
| `f`       | expression |
| `g`       | expression |

Computes the common denominator of the expressions `f` and `g`.

The least common multiple of $`f(x)`$ and $`g(x)`$ is defined as

$`\text{lcm}(f(x), g(x))=\frac{|f(x)g(x)|}{\gcd(f(x),g(x)}`$

**Examples**

```
>>> CommonDenominator(3/(2*x + 1), 3/(4*x**2 + 4*x + 1))
4*x**2 + 4*x + 1
```

## `CompleteSquare(P)`

| Parameters | Values               |
| ---------- | -------------------- |
| `P`        | Quadratic polynomial |

Returns the completed square of $`P(x)`$.

Let $`P(x)=ax^2+bx+c`$. We then rewrite this as

$`a(x+h)^2+k`$

To do this we, first divide through $`a`$ and proceed as such:

$`x^2+\frac{b}{a}x+\frac{c}{a}`$

$`=x^{2}+bx+\left(\frac{b}{2}\right)^{2}-\left(\frac{b}{2}\right)^{2}`$

$`=x^{2}+\frac{b}{a}x+\left(\frac{\frac{b}{a}}{2}\right)^{2}-\left(\frac{\frac{b}{a}}{2}\right)^{2}`$

$`=x^{2}+\frac{b}{a}x+\frac{b^{2}}{4a^{2}}-\frac{b^{2}}{4a^{2}}`$

$`=\left(x+\frac{b}{2}\right)^{2}-\left(\frac{b}{2}\right)^{2}`$

In the end, we get

$`a\left(x+\frac{b}{2a}\right)^2+\left(c-\frac{b^2}{4a}\right)`$

**Examples**

```
>>> CompleteSquare(x**2 - 4*x + 7)
(x - 2)**2 + 3
```

## `CrossProduct(u, v)`

| Parameter | Value            |
| --------- | ---------------- |
| `u`       | List of length 3 |
| `v`       | List of length 3 |

| Errors       | Cause                                            |
| ------------ | ------------------------------------------------ |
| `ShapeError` | One or both parameters are not lists of length 3 |

Computes the cross product for vectors $`\overrightarrow{u}`$ and $`\overrightarrow{v}`$, denoted as $`\overrightarrow{u}\times\overrightarrow{v}`$.

Let $`\overrightarrow{u} = \left[\begin{array}{cc} x_1 \\ y_1 \\ z_1 \\  \end{array}\right]`$ and $`\overrightarrow{v} = \left[\begin{array}{cc} x_2 \\ y_2 \\ z_2 \\  \end{array}\right]`$ in coordinate form.

Then the cross product is

$`\overrightarrow{u}\times \overrightarrow{v}= \left[\begin{array}{cc} y_1z_2 - y_2z_1 \\ x_2z_1 - x_1z_2 \\ x_1y_2 - x_2y_1 \\  \end{array}\right]`$

**Examples**

```
>>> CrossProduct([1, 3, 2], [0, 3, -2])
Matrix([[-12], [2], [3]])
>>> CrossProduct([1, 1, 1], [-1, -1, -1])
Matrix([[0], [0], [0]])
```

## `div(P, Q)`

| Parameter | Value                |
| --------- | -------------------- |
| P         | Number or polynomial |
| Q         | Number or polynomial |

Returns the quotient after integer or polynomial division.

**Examples**

```
>>> div(16, 3)
5
>>> div(x**2 + 3*x + 1, x - 1)
x + 4
```

## `division(P, Q)`

| Parameter | Value                |
| --------- | -------------------- |
| P         | Number or polynomial |
| Q         | Number or polynomial |

Returns a list containing the quotient and remainder after integer or polynomial division.

**Examples**

```
>>> division(16, 3)
[5, 1]
>>> division(x**2 + 3*x + 1, x - 1)
[x + 4, 5]
>>> division(x**2 + y**2, x + y)
[x - y, 2*y**2]
>>> division(x**2 + y**2, y + x)
[x - y, 2*y**2]
```

## `divisors(n)`

Returns the number of all positive divisors of $`n`$. Expressed using the divisor sigma function, it can be defined as

$`\sigma_0(n)=\sum_{d|n}1`$

which sums over all divisors $`d`$ such that $`d`$ is divisible by $`n`$.

**Examples**

```
>>> divisors(15)
4
```

## `DivisorsList(n)`

Returns the list of all positive divisors of $`n`$, including $`n`$ itself.

**Examples**

```
>>> DivisorsList(15)
[1, 3, 5, 15]
```

## `sigma(n)`

Returns the sum of all positive divisors of $`n`$, including $`n`$ itself. This is known as the sigma function or $`\sigma(n)`$ and defined as

$`\sigma(n)=\sum_{d|n}d`$

which sums over all divisors $`d`$ such that $`d`$ is divisible by $`n`$. If $`n`$ is a perfect number, meaning that the sum of all positive divisors of $`n`$, excluding $`n`$, itself add up to $`n`$, the sigma function will return $`2n`$.

**Examples**

```
>>> sigma(15)
24
>>> sigma(6)
12
```

## `DotProduct(u, v)`

| Parameter | Value |
| --------- | ----- |
| `u`       | List  |
| `v`       | List  |

Computes the dot or scalar product of the vectors $`\overrightarrow{u}`$ and $`\overrightarrow{v}`$ and denoted as $`\overrightarrow{u}\cdot\overrightarrow{v}`$. If $`\overrightarrow{u} = \left[\begin{array}{cc} x_1 \\ \ldotp \ldotp \ldotp  \\ x_n \\  \end{array}\right]`$ and $`\overrightarrow{v} = \left[\begin{array}{cc} y_1 \\ \ldotp \ldotp \ldotp  \\ y_n \\  \end{array}\right]`$ ,then the dot product in coordinate form is given by

$`\left[\begin{array}{cc} x_1 \\ \ldotp \ldotp \ldotp  \\ x_n \\  \end{array}\right] \cdot \left[\begin{array}{cc} y_1 \\ \ldotp \ldotp \ldotp  \\ y_n \\  \end{array}\right] = \sum_{i = 0}^nx_iy_i`$ 

**Examples**

```
>>> DotProduct([1, 3, 2], [0, 3, -2])
5
>>> DotProduct([1, 2], [2, 3])
8
```

## `expand(expression)`

Expands the expression.

**Examples**

```
>>> expand((2*x - 1)**2 + 2*x + 3)
4*x**2 - 2*x + 4
```

## `factor(f, variable=None)`

| Parameter  | Value                                                   |
| ---------- | ------------------------------------------------------- |
| `f`        | Polynomial or number                                    |
| `variable` | variable to be factored with respect to (defaults to x) |

Computes factorization of $`f`$.

If $`f`$ is a polynomial it factors such that the factors are irreducible over the set of rational numbers. If `variable` is given, it will compute the factorization with respect to the variable and treat all other variables as constants.

If $`f`$ is an integer, it will compute the factorization into primes using a variety of algorithms. If $`f`$ is small, it uses trial division and otherwise uses Pollard's $`\rho`$ and $`p-1`$ algorithm to compute larger factors. Then it returns the factorization as a `dict` with the keys being primes and values being multiplicities.

**Examples**

```
>>> factor(x**2 + x - 6)
(x - 2)*(x + 3)
>>> factor(360)
{2: 3, 3: 2, 5: 1}
>>> factor(x**2 - y**2, x)
(x - y)*(x + y)
>>> factor(x**2 - y**2, y)
-(-x + y)*(x + y)
```

## `FromBase(n, b)`

| Parameter | Value                                      |
| --------- | ------------------------------------------ |
| `n`       | String representing a number in base $`b`$ |
| `b`       | integer                                    |

Returns the representation of $`n`$ in base-$`b`$.

**Examples**

```
>>> FromBase("FF", 16)
255
>>> FromBase("100000000", 2)
256
```

## `gcd(f, g=None)`

| Parameter | Value                                  |
| --------- | -------------------------------------- |
| `f`       | Number, list of numbers or polynomials |
| `g`       | Number or polynomial                   |

Computes the greatest common divisor of $`f`$ and $`g`$.
If `f` and `g` are both given, it computes the integer or polynomial greatest common divisor by using the Euclidian algorithm.

If `f` is a list, it computes the greatest common divisor of every element in the list.

**Examples**

```
>>> gcd(12, 15)
3
>>> gcd([12, 30, 18])
6
>>> gcd(x**2 + 4*x + 4, x**2 - x - 6)
x + 2
>>> gcd([x**2 + 4*x + 4, x**2 - x - 6, x**3 - 4*x**2 - 3*x + 18])
x + 2
```

## `IFactor(P, variable=None)`

| Parameter  | Value                                                                  |
| ---------- | ---------------------------------------------------------------------- |
| `P`        | Polynomial                                                             |
| `variable` | variable to be factored with respect to (defaults to $`x`$ if omitted) |

Factors $`P(x)`$ over the set of irrational numbers. Note that if all roots of $`P(x)`$ are rational numbers, it behaves like `factor`. If `variable` is provided, it will factor with respect to the given variable and treat all other variables as constants

**Examples**

```
>>> IFactor(x**2 + x - 1)
(x + 1/2 + sqrt(5)/2)*(x - sqrt(5)/2 + 1/2)
>>> IFactor(a**2 + a - 1, a)
(a + 1/2 + sqrt(5)/2)*(a - sqrt(5)/2 + 1/2)
```

## `IsFactored(P)`

Checks whether P is factored. Returns `True` if it is and `False` otherwise.

**Examples**

```
>>> IsFactored(x)
True
>>> IsFactored(x**2 - 1)
False
>>> IsFactored(x**2 - 2)
True
>>> IsFactored(x*(x + 1))
True
>>> IsFactored(x*(2*x + 2))
False
>>> IsFactored(x**3 - 1)
False
>>> IsFactored(x*(x/2 + 1/2))
False
>>> IsFactored((x + 1)*(x**2 - 1))
False
>>> IsFactored(-2*x - 2)
False
>>> IsFactored(2*x + 2)
False
```

## `IsPrime(n)`

Checks whether $`n`$ is a prime number. For $`n<2^{64}`$, it will always succeed, however larger values have a small probability of being psuedoprimes. For $`n<2^{64}`$, it uses a deterministic Miller-Rabin test with bases that have no known counterexamples in their range. However, for larger values a strong Bailie-PSW probabilistic test is performed for which there are no known counterexamples.

**Examples**

```
>>> IsPrime(10)
False
>>> IsPrime(11)
True
```

## `lcm(f, g=None)`

| Parameter | Value                                  |
| --------- | -------------------------------------- |
| `f`       | Number, list of numbers or polynomials |
| `g`       | Number or polynomial                   |

Computes the least common multiple of $`f`$ and $`g`$.
If `f` and `g` are both given, it computes the integer or polynomial least common multiple by first computing the absolute value of the two arguments and divides by the greatest common divisor.

If `f` is a list, it computes the least common multiple of every element in the list.

## `LeftSide(equations, index=None)`

| Parameter   | Value                                                                      |
| ----------- | -------------------------------------------------------------------------- |
| `equations` | list of even-numbered length                                               |
| `index`     | number (defaults to extracting the left sides of all equations if omitted) |

Extracts the left side of a single or list of equations. If `index` is provided, it extracts the left side of the `index`-th equation, and starting from 0, per Python's convention.

**Examples**

```
>>> LeftSide([4*x, 1 - 3*y])
4*x
>>> LeftSide([x + 2, 3*x + 1])
x + 2
>>> LeftSide([a**2 + b**2, c**2, x + 2, 3*x + 1])
[a**2 + b**2, x + 2]
>>> LeftSide([a**2 + b**2, c**2, x + 2, 3*x + 1], 1)
x + 2
```

## `Max(x1, x2=None, x3=None)`

| Parameter | Value                                                                                                                                                                       |
| --------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `x1`      | list, `Interval` or expression                                                                                                                                              |
| `x2`      | list or number (defaults to $`\text{max}(x_1,x_2)`$ if omitted)                                                                                                             |
| `x3`      | list or number (defaults to value with highest frequency, right end of interval $`[x_1,x_2]`$, maximum of all values of $`x_1`$, maximum of $`x_1`$ and $`x_2`$ if omitted) |

If `x1` and `x2` are lists and `x3` is omitted, it returns the value with the highest frequency.

If `x1` is an `Interval`, `x2` and `x3` are omitted, it computes the right end of the interval.

If only `x1` is provided, it will compute the maximum of the list.

If only `x3` is omitted, it computes $`\text{max}(x_1,x_2)`$.

If `x1` is an expression, `x2` and `x3` are numbers, it returns the coordinates of the local maximum of $`x_1`$ in the interval $`[x_2,x_3]`$.

**Examples**

```
>>> Max([-2, 12, -23, 17, 15])
17
>>> Max(Interval(2, 3))
3
>>> Max(12, 15)
15
>>> Max(exp(x)*x**2, -3, -1)
[[-2], 4*exp(-2)]
>>> Max([1, 2, 3, 4, 5], [5, 3, 4, 2, 0])
4
>>> Max(x**2, -1, 2)
[[2], 4]
>>> Max(-x**2, -1, 2)
[[0], 0]
```

## `Min(x1, x2=None, x3=None)`

| Parameter | Value                                                                                                                                                                     |
| --------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `x1`      | list, `Interval` or expression                                                                                                                                            |
| `x2`      | list or number (defaults to $`\text{min}(x_1,x_2)`$ if omitted)                                                                                                           |
| `x3`      | list or number (defaults to value with lowest frequency, left end of interval $`[x_1,x_2]`$, minimum of all values of $`x_1`$, minimum of $`x_1`$ and $`x_2`$ if omitted) |

If `x1` and `x2` are lists and `x3` is omitted, it returns the value with the lowest frequency.

If `x1` is an `Interval`, `x2` and `x3` are omitted, it computes the left end of the interval.

If only `x1` is provided, it will compute the minimum of the list.

If only `x3` is omitted, it computes $`\text{min}(x_1,x_2)`$.

If `x1` is an expression, `x2` and `x3` are numbers, it returns the coordinates of the local minimum of $`x_1`$ in the interval $`[x_2,x_3]`$.

**Examples**

```
>>> Min([-2, 12, -23, 17, 15])
-23
>>> Min(Interval(2, 3))
2
>>> Min(12, 15)
12
>>> Min(exp(x)*x**3, -4, -2)
[[-3], -27*exp(-3)]
>>> Min([1, 2, 3, 4, 5], [0, 3, 4, 2, 3])
2
>>> Min(x**2, -1, 2)
[[0], 0]
>>> Min(-x**2, -1, 2)
[[2], -4]
```

## `mod(P, Q)`

| Parameter | Value                |
| --------- | -------------------- |
| `P`       | Number or polynomial |
| `Q`       | Number of polynomial |

Computes the remainder after either integer or polynomial division.

**Examples**

```
>>> mod(9, 4)
1
>>> mod(x**3 + x**2 + x + 6, x**2 - 3)
4*x + 9
```

## `NextPrime(n)`

Computes the smallest prime bigger than $`n`$. During searching, potential primes are located at numbers of the form $`6j\pm1`$.

**Examples**

```
>>> NextPrime(10000)
10007
```

## `NSolve(equations, variables=None, InitialGuesses=None)`

| Parameter        | Value                                                                      |
| ---------------- | -------------------------------------------------------------------------- |
| `equations`      | list                                                                       |
| `variables`      | list (defaults to solving for $`x`$ if omitted)                            |
| `InitialGuesses` | dictionary of initial guesses with entries of the form `{variable: guess}` |

Solves a single or system of equations numerically. For a univariate equation of the form $`f(x)=0`$, it becomes equivalent to finding the zeros of $`f(x)`$. Let $`x_0`$ be a guess for our root. By using Newton's method, we can iterate

$`x_{n+1}=x_n-\frac{f(x_n)}{f'(x_n)}`$

Newton's method converges quadratically, meaning that the number of digits doubles for each iteration on average, meaning we can approximate a root to the precision of $`10^{-15}`$ in about 4 iterations. However, if $`x_0`$ is far from the starting point, it may converge slowly or oscillate if there is a stationary point between the root and $`x_0`$.

For systems, we construct it's Jacobian matrix and iterate as follows:

Let the system of equations to be solved be $`f(x_1,...,x_n)=0`$, where $`x_1,...,x_n`$ are the unknown variables. This can be rewritten as $`f(\overrightarrow{x}_n)=0`$ and we iterate using

$`\overrightarrow{x}_{n+1}=\overrightarrow{x}_n-J_F(\overrightarrow{x}_n)^{-1}f(\overrightarrow{x}_n)`$

Here, $`J_F(\overrightarrow{x}_n)`$ is the Jacobian matrix of $`x_n`$ and $`J_F(\overrightarrow{x}_n)^{-1}`$ is it's inverse.

**Examples**

```
>>> NSolve([x**6 - 2*x + 1, 0])
{'x': 0.5086603916420042}
>>> NSolve([a**4 + 34*a**3, 34], [a])
Error: division by zero
>>> NSolve([cos(x), x], [x], {x: 0})
{'x': 0.7390851332151607}
>>> NSolve([a**4 + 34*a**3, 34], [a], {a: 3})
{'a': 0.9904738885574178}
```

## `PreviousPrime(n)`

Computes the largest prime smaller than $`n`$. During searching, potential primes are located at numbers of the form $`6j\pm1`$

**Examples**

```
>>> PreviousPrime(10000)
9973
```

## `PrimeFactors(n)`

Returns the prime factorization of $`n`$. It will compute the factorization into primes using a variety of algorithms. If $`n`$ is small, it uses trial division and otherwise uses Pollard's $`\rho`$ and $`p-1`$ algorithm to compute larger factors. Then it returns the factorization as a `dict` with the keys being primes and values being multiplicities.

**Examples**

```
>>> PrimeFactors(1024)
{2: 10}
>>> PrimeFactors(42)
{2: 1, 3: 1, 7: 1}
```

## `RightSide(equations, index=None)`

| Parameter   | Value                                                                       |
| ----------- | --------------------------------------------------------------------------- |
| `equations` | list of even-numbered length                                                |
| `index`     | number (defaults to extracting the right sides of all equations if omitted) |

Extracts the right side of a single or list of equations. If `index` is provided, it extracts the right side of the `index`-th equation, and starting from 0, per Python's convention.

**Examples**

```
>>> RightSide([x + 2, 3*x + 1])
3*x + 1
>>> RightSide([x + 3, 3*x + 1])
3*x + 1
>>> RightSide([a**2 + b**2, c**2, x + 2, 3*x + 1])
[c**2, 3*x + 1]
>>> RightSide([a**2 + b**2, c**2, x + 2, 3*x + 1], 1)
3*x + 1
```

## `simplify(expression)`

Simplifies the given expression. Note that "simplification" is not a well-defined term as it varies from place to place. This tries many different algortithms and uses a heuristic to return the simplified expression. However, due to the nature of exponents, logarithms and $`n`$-th roots in the complex plane, simplification will often not proceed due to branch cuts.

**Examples**

```
>>> simplify(x + x + x)
3*x
>>> simplify(3*x + 4*x + a*x)
x*(a + 7)
>>> simplify(sqrt(x - 2*sqrt(x - 1)))
sqrt(x - 2*sqrt(x - 1))
```

## `solve(equations, variables=None, assumptions=None)`

|Parameter|Value|
|---|---|
|`equations`|list|
|`variables`|list (defaults to $`x`$ if omitted)|
|`assumptions`|list (defaults to assuming all variables are complex if omitted)|

Solves a single or a system of equations exactly.

**Examples**
```
>>> solve([x**2, 4*x])
[0, 4]
>>> solve([x*a**2, 4*a], [a])
[0, 4/x]
>>> solve([x**2, 1], [x], [x > 0])
Eq(x, 1)
>>> solve([x, 4*x + y, y + x, 2], [x, y])
{x: -1, y: 3}
>>> solve([2*a**2 + 5*a + 3, b, a + b, 3], [a, b])
[(-3, 6), (0, 3)]
>>> solve([u*x < a], [x], [u > 0])
(0 < u) & (u < oo)
>>> solve([u*x < a], [x], [u < 0, a < 0])
(-oo < u) & (-oo < a) & (a < 0) & (u < 0)
>>> solve([x, 3 + t*5, y, 2 + t*1, x, 4 + s*1, y, 1 + s*-1], [x, y, t, s])
{s: -1, t: 0, x: 3, y: 2}
```

## `ToBase(n, b)`

Converts a given number into a different base and returns a list of corresponding decimal digits. This is because there is no universally agreed convention for which digits bases above 62 have.

**Examples**
```
>>> ToBase(255, 16)
[15, 15]
>>> ToBase(256, 2)
[1, 0, 0, 0, 0, 0, 0, 0, 0]
```

