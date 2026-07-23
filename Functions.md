# Functions

This module implements all elementary and some special functions. Future updates will include more special functions.

All trigonometric functions will assume the argument is in radians

For complex inputs it will return the principal branch

Note that `AbsoluteValue`, `sign`, `arctan2`, `DiracDelta` and `heaviside` assume inputs are real numbers.

## `sqrt(x)`

| Input | Value |
|---|---|
| `x` | Real or complex expression |

| Output | Value |
|---|---|
| `sqrt(x)` | Real or complex expression |

Returns the principal square root, denoted as $`\sqrt{x}`$. Note that $`\sqrt{x^2} = x`$ is not true for negative $`x`$. Consider $`x = -1`$. Then we have:

$`\sqrt{\left(-1\right)^2} = -1`$

$`\sqrt{1} = -1`$

But $`1 \neq -1`$, so the above identity fails.

**Examples**

```
>>> sqrt(x)
sqrt(x)
>>> sqrt(x)**2
x
>>> sqrt(x**2)
sqrt(x**2)
```

This is because `sqrt` computes the principal square root, so the result might end up in a different branch. However the above identity holds for positive $`x`$.

## `cbrt(x)`

| Input | Value |
|---|---|
| `x` | Real or complex expression |

| Output | Value |
|---|---|
| `cbrt(x)` | Real or complex expression |

Returns the principal cube root of x denoted as $`\sqrt[3]{x}`$. Note that the identity $`\sqrt[3]{x^3} = x`$ is not true for general a complex number, but is true if $`x`$ is a real number.

**Examples**

```
>>> cbrt(x)
x**(1/3)
>>> cbrt(x**3)
(x**3)**(1/3)
>>> cbrt(y**3)
(y**3)**(1/3)
```

## `NRoot(x, n)`

| Input | Value |
|---|---|
| `x` | Real or complex expression |
| `n` | Integer |

| Output | Value |
|---|---|
| `NRoot(x, n)` | Real or complex expression |

| Errors | Cause |
|---|---|
| `ValueError` | `n` is a variable |

Returns the principal $`n`$-th root of $`x`$. For even $`n`$ and negative $`x`$, it will return a complex number. Generally for even $`n`$, the identity

$`\sqrt[n]{x^n} = x`$ is only true for positive $`x`$ so it will not automatically simplify to $`x`$.

**Examples**

```
>>> NRoot(x, 2)
sqrt(x)
>>> NRoot(x, 3)
x**(1/3)
>>> NRoot(x, n)
Error: invalid input: n
>>> NRoot(x, -2/3)
x**(-3/2)
>>> NRoot(-8, 3)
2*(-1)**(1/3)
```

## `AbsoluteValue(x)`

| Input | Value |
|---|---|
| `x` | Real number |

| Output | Value |
|---|---|
| `AbsoluteValue(x)` | Real-valued expression |

| Errors | Cause |
|---|---|
| `TypeError` | `x` is a complex number |

Returns the absolute value of a real number. Since the complex numbers lack an ordering, the absolute value of a complex number is meaningless so something like $`3 + 4i > 2 - i`$ makes no sense.

**Examples**

```
>>> AbsoluteValue(-1)
1
>>> AbsoluteValue(-x)
Piecewise((-x, x <= 0), (x, True))
>>> AbsoluteValue(x**2)
Piecewise((x**2, x**2 >= 0), (-x**2, True))
>>> AbsoluteValue(3*x + 2*I)
Piecewise((3*x + 2*I, 3*x + 2*I >= 0), (-3*x - 2*I, True))
>>> AbsoluteValue(8*I)
Error: Invalid comparison of non-real 8*I
```

## `sign(x)`

| Input | Value |
|---|---|
| `x` | Real number |

| Output | Value |
|---|---|
| `sign(x)` | -1, 0 or 1 |

| Errors | Cause |
|---|---|
| `TypeError` | `x` is a complex number |

Returns the sign of a number. If the expression is real, the sign will be:

* 1 if it is positive

* 0 if it is 0

* -1 if it is negative

Since the complex numbers lack an ordering, the sign of a complex number makes no sense and this command will raise an error.

**Examples**

```
>>> sign(-1)
-1
>>> sign(0)
0
>>> sign(-3*I)
Error: Invalid comparison of non-real -3*I
>>> sign(1 + I)
Error: Invalid comparison of non-real 1 + I
```

## `arg(z)`

| Input | Value |
|---|---|
| `z` | Complex expression |

| Output | Value |
|---|---|
| `arg(z)` | Real number in the interval $`\left( - \pi ,\pi \right]`$ |

Computes the argument or angle $`\theta `$ of a complex number $`z`$

**Examples**

```
>>> arg(2.0)
0
>>> arg(I)
pi/2
>>> arg(sqrt(2) + I*sqrt(2))
pi/4
>>> arg(sqrt(3)/2 + I/2)
pi/6
>>> arg(4 + 3*I)
atan(3/4)
>>> arg(0.8 + 0.6*I)
0.643501108793284
>>> arg(arg(arg(arg(x))))
nan
>>> arg(arg(arg(x)))
arg(arg(arg(x)))
```