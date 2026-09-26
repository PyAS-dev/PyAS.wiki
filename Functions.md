# Functions

This module implements all elementary and some special functions. Future updates will include mostly more special functions.

All trigonometric functions will assume the argument is in radians

For complex inputs it will return the principal branch

Note that `AbsoluteValue`, `sign`, `arctan2`, `DiracDelta` and `heaviside` assume inputs are real numbers.

## `random(x)`

Generates a random number between 0 and 1. Due to implementation reasons, the following examples will always return a different value and the following is an example of what the output might look like

**Examples**

```
>>> random(3)
0.9674099482415469
>>> random(1)
0.005337547347547655
>>> random(-1)
0.8437924475825294
>>> random(I)
0.8557959248217761
>>> random(x)
0.825037853271554
```

## `sqrt(x)`

Returns the principal square root, denoted as $`\sqrt{x}`$. Note that $`\sqrt{x^2}=x`$ is not true for negative $`x`$. Consider $`x=-1`$. Then we have:

$`\sqrt{\left(-1\right)^2}=-1`$

$`\sqrt{1}=-1`$

But $`1\neq-1`$, so the above identity fails.

**Examples**

```
>>> sqrt(x)
sqrt(x)
>>> simplify(sqrt(x)**2)
x
>>> sqrt(x**2)
sqrt(x**2)
```

This is because `sqrt` computes the principal square root, so the result might end up in a different branch. However the above identity holds for positive $`x`$.

## `cbrt(x)`

Returns the principal cube root of x denoted as $`\sqrt[3]{x}`$. Note that the identity $`\sqrt[3]{x^3}=x`$ is not true for general a complex number, but is true if $`x`$ is a real number.

**Examples**

```
>>> cbrt(x)
x**(1/3)
>>> simplify(cbrt(x)**3)
x
>>> cbrt(x**3)
(x**3)**(1/3)
>>> cbrt(y**3)
(y**3)**(1/3)
```

This is because `cbrt` computes the principal cube root, so the result might end up in a different branch. However the above identity holds for positive $`x`$.

## `NRoot(x, n)`

| Errors       | Cause             |
| ------------ | ----------------- |
| `ValueError` | `n` is a variable |

Returns the principal $`n`$-th root of $`x`$. For even $`n`$ and negative $`x`$, it will return a complex number. Generally for even $`n`$, the identity

$`\sqrt[n]{x^n}=x`$ is only true for positive $`x`$ so it will not automatically simplify to $`x`$.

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

| Errors      | Cause                   |
| ----------- | ----------------------- |
| `TypeError` | `x` is a complex number |

Returns the absolute value of a real number. Since the complex numbers lack an ordering, the absolute value of a complex number is meaningless so something like $`3+4i>2-i`$ makes no sense.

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

| Errors      | Cause                   |
| ----------- | ----------------------- |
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

Computes the argument or angle $`\theta`$ of a complex number $`z`$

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

## `conjugate(z)`

Computes the complex conjugate of $`z`$. Let $`z=a+bi`$, then we define the conjugate of $`z`$, denoted as $`\overline{z}`$ as $`a-bi`$.

**Examples**

```
>>> conjugate(2)
2
>>> conjugate(I)
-I
>>> conjugate(3 + 2*I)
3 - 2*I
>>> conjugate(5 - I)
5 + I
```

## `Re(z)`

Computes the real part of an expression and denoted as $`{\mathrm{Re}}\left(z\right)`$. This command only performs elementary analysis so it will fail to decompose more complicated expressions.

**Examples**

```
>>> Re(2*E)
2*E
>>> Re(2*I + 17)
17
>>> Re(x*I)
0
>>> Re(Im(x) + y)
re(y) + re(Im(x))
>>> Re(2 + 3*I)
2
```

## `Im(z)`

Computes the imaginary part of an expression and denoted as $`{\mathrm{Im}}\left(z\right)`$. This command only performs elementary analysis so it will fail to decompose more complicated expressions.

**Examples**

```
>>> Im(2*E)
0
>>> Im(2*I + 17)
2
>>> Im(x*I)
re(x)
>>> Im(Re(x) + y)
im(y) + im(Re(x))
>>> Im(2 + 3*I)
3
```

## `floor(x)`

Computes the largest integer smaller than a real number $`x`$ and denoted $`\left\lfloor x\right\rfloor`$. Although this naive definition fails for complex numbers, we can generalize it by taking the floor of the real and imaginary parts separately, so the formula is $`\left\lfloor z\right\rfloor=\left\lfloor {\mathrm{Re}}\left(z\right)\right\rfloor+i\left\lfloor{\mathrm{Im}}\left(z\right) \right\rfloor`$.

**Examples**

```
>>> floor(17)
17
>>> floor(23/10)
2
>>> floor(2*E)
5
>>> floor(-0.567)
-1
>>> floor(-I/2)
-I
>>> floor(5/2 + 5*I/2)
2 + 2*I
```

## `ceil(x)`

Computes the largest integer greater than a real number $`x`$ and denoted $`\left\lceil x\right\rceil`$. Although this naive definition fails for complex numbers, we can generalize it by taking the ceiling of the real and imaginary parts separately, so the formula is $`\left\lceil z\right\rceil=\left\lceil {\mathrm{Re}}\left(z\right)\right\rceil+i\left\lceil{\mathrm{Im}}\left(z\right) \right\rceil`$.

**Examples**

```
>>> ceil(17)
17
>>> ceil(23/10)
3
>>> ceil(2*E)
6
>>> ceil(-0.567)
0
>>> ceil(-I/2)
I
>>> ceil(5/2 + 5*I/2)
3 + 3*I
```

## `NearestInteger(x)`

Computes the closest integer to $`x`$, denoted $`\left\lfloor x\right\rceil`$ and implemented as $`\left\lfloor x+\frac{1}{2}\right\rfloor`$

Although this naive definition fails for complex numbers, we can generalize it by computing the nearest integer for the real and imaginary parts separately, so the formula is $`\left\lfloor z\right\rceil=\left\lfloor{\mathrm{Re}}\left(z+\frac{1}{2}\right)\right\rfloor+i\left\lfloor{\mathrm{Im}}\left(z+\frac{1}{2}\right) \right\rfloor`$.

**Examples**

```
>>> NearestInteger(17)
17
>>> NearestInteger(23/10)
2
>>> NearestInteger(2*E)
5
>>> NearestInteger(-0.567)
-1
>>> NearestInteger(-I/2)
-I
>>> NearestInteger(5/2 + 5*I/2)
3 + 2*I
```

## `frac(x)`

Computes the fractional part of $`x`$ denoted as $`{\mathrm{frac}}\left(x\right)`$ and implemented as $`x-\left\lfloor x\right\rfloor`$.

Although this naive definition fails for complex numbers, we can generalize it by computing the fractional part of the real and imaginary parts separately, so the formula is $`{\mathrm{frac}}\left(z\right)=x-\left\lfloor\mathrm{Re}\left(z\right) \right\rfloor-i\left\lfloor \mathrm{Im}\left(z\right)\right\rfloor`$.

**Examples**

```
>>> frac(4/3)
1/3
>>> frac(-4/3)
2/3
>>> frac(1)
0
>>> frac(a + b*I)
a + I*b - floor(a + I*b)
```

## `log(x, b)`

Returns the logarithm of $`x`$ with base $`b`$ and denoted as $`\log_b\left(x\right)`$. Since the exponential function $`b^x`$ has no roots, $`\log_b\left(x\right)`$ is undefined for $`x\leq0`$. Using the identites $`\ln\left(z\right)=\ln\left(\left|z\right|\right)+i{\mathrm{\arg }}\left(z\right)`$ and $`\log_b\left(x\right)=\frac{\ln \left(x\right)}{\ln \left(b\right)}`$, we get:

$`\log_b\left(x\right)=\frac{\ln\left(z\right)}{\ln\left(b\right)}`$

$`\log_b\left(z\right)=\frac{\ln\left(\left|z\right|\right)+i{\mathrm{\arg }}\left(z\right)}{\ln\left(b\right)}`$

This is provided that $`z\neq0`$ and a principal branch is selected as the complex logarithm is multivalued with a branch cut along the negative real axis.

For positive numbers, the following identities are true:

$`\log_{b}(a^{x})=x\cdot\log_{b}(a)`$

$`\log_{b}(xy)=\log_{b}(x)+\log_{b}(y)`$

$`\log_{b}\left(\frac{x}{y}\right)=\log_{b}(x)-\log_{b}(y)`$

**Examples**

```
>>> log(8, 2)
3
>>> log(8/3, 2)
-log(3)/log(2) + 3
>>> simplify(log(a**x, b))
log(a**x)/log(b)
```

But for complex numbers, the above identities fail, so simplification will not proceed. This is because the natural logarithm is multivalued and has infinitely many branches indexed by the integers.

## `exp(x)`

Computes the exponential function $`e^x`$. Note that for complex numbers, $`e^z`$ is multivalued and is periodic with period $`2\pi`$ so it's values repeat that often.

**Examples**

```
>>> exp(x)
exp(x)
>>> DerivativeSingleVariable(exp(x), 1)
exp(x)
>>> exp(I*pi)
-1
```

## `ln(x)`

Returns the logarithm of $`x`$ with base $`b`$ and denoted as $`\ln \left(x\right)`$. Since the exponential function $`e^x`$ has no roots, $`\ln\left(x\right)`$ is undefined for $`x\leq 0`$. For complex numbers, the logarithm is defined as $`\ln\left(z\right)=\ln\left(\left|z\right|\right)+ i{\mathrm{\arg}}\left(z\right)`$

This is provided that $`z\neq0`$ and a principal branch is selected as the complex logarithm is multivalued with a branch cut along the negative real axis.

For positive numbers, the following identities are true:

$`\ln(a^{x})=x\cdot\ln(a)`$

$`\ln(xy)=\ln(x)+\ln(y)`$

$`\ln\left(\frac{x}{y}\right)=\ln(x)-\ln(y)`$

**Examples**

```
>>> ln(8)
log(8)
>>> ln(8/3)
log(8/3)
>>> ln(-1 + I*sqrt(3))
log(2) + 2*I*pi/3
>>> expand(ln(a**x))
log(a**x)
```

But for complex numbers, the above identities fail, so simplification will not proceed. This is because the natural logarithm is multivalued and has infinitely many branches indexed by the integers.

## `log10(x)`

Returns the logarithm of $`x`$ with base 10 and denoted as $`\log\left(x\right)`$. Since the exponential function $`10^x`$ has no roots, $`\log\left(x\right)`$ is undefined for $`x\leq0`$. Using the identites $`\ln \left(z\right)=\ln \left(\left|z\right|\right)+i{\mathrm{\arg}}\left(z\right)`$ and $`\log_b\left(x\right) = \frac{\ln \left(x\right)}{\ln \left(b\right)}`$, we get

$`\log(z)=\frac{\ln(z)}{\ln(10)}`$

$`\log(z)=\frac{\ln(\left|z\right|)+i\arg(z)}{\ln(10)}`$

This is provided that $`z \neq 0`$ and a principal branch is selected as the complex logarithm is multivalued with a branch cut along the negative real axis.

For positive numbers, the following identities are true:

$`\log_{10}(a^{x})=x\cdot\log_{10}(a)`$

$`\log_{10}(xy)=\log_{10}(x)+\log_{10}(y)`$

$`\log_{10}\left(\frac{x}{y}\right)=\log_{10}(x)-\log_{10}(y)`$

**Examples**

```
>>> log10(8)
log(8)/log(10)
>>> log10(8/3)
log(8/3)/log(10)
>>> log10(-1 + I*sqrt(3))
(log(2) + 2*I*pi/3)/log(10)
>>> expand(log10(a**x))
log10(a**x)
```

But for complex numbers, the above identities fail, so simplification will not proceed. This is because the natural logarithm is multivalued and has infinitely many branches indexed by the integers.

## `log2(x)`

Returns the logarithm of $`x`$ with base 2 and denoted as $`\log_{2}(x)`$. Since the exponential function $`2^x`$ has no roots, $`\log_{2}(x)`$ is undefined for $`x\leq0`$. Using the identites $`\ln \left(z\right)=\ln \left(\left|z\right|\right)+i{\mathrm{\arg}}\left(z\right)`$ and $`\log_b\left(x\right) = \frac{\ln \left(x\right)}{\ln \left(b\right)}`$, we get

$`\log_{2}(x)=\frac{\ln(z)}{\ln(2)}`$

$`\log_{2}(x)=\frac{\ln(\left|z\right|)+i\arg(z)}{\ln(2)}`$

This is provided that $`z \neq 0`$ and a principal branch is selected as the complex logarithm is multivalued with a branch cut along the negative real axis.

For positive numbers, the following identities are true:

$`\log_{2}(a^{x})=x\cdot\log_{2}(a)`$

$`\log_{2}(xy)=\log_{2}(x)+\log_{2}(y)`$

$`\log_{2}\left(\frac{x}{y}\right)=\log_{2}(x)-\log_{2}(y)`$

**Examples**

```
>>> log2(8)
log(8)/log(2)
>>> log2(8/3)
log(8/3)/log(2)
>>> log2(-1 + I*sqrt(3))
(log(2) + 2*I*pi/3)/log(2)
>>> expand(log2(a**x))
log2(a**x)
```

But for complex numbers, the above identities fail, so simplification will not proceed. This is because the natural logarithm is multivalued and has infinitely many branches indexed by the integers.

## `sin(x)`

Computes the sine of an angle in radians. Note that this function will automatically evaluate if $`\frac{x}{\pi}`$ is rational.

From Euler's formula which is $`e^{ix}=\cos(x)+i\sin(x)`$. We can derive the exponential form of $`\sin(x)`$ as $`\sin(x)=\frac{e^{ix}-e^{-ix}}{2i}`$. Unlike the real-valued version, it can take all complex values due to the exponential terms in the numerator.

**Examples**

```
>>> DerivativeSingleVariable(sin(x**2), 1)
2*x*cos(x**2)
>>> DerivativeSingleVariable(sin(1), 1)
0
>>> sin(pi)
0
>>> sin(pi/2)
1
>>> sin(pi/6)
1/2
>>> sin(pi/12)
-sqrt(2)/4 + sqrt(6)/4
```

## `cos(x)`

Computes the sine of an angle in radians. Note that this function will automatically evaluate if $`\frac{x}{\pi}`$ is rational.

From Euler's formula which is $`e^{ix}=\cos(x)+i\sin(x)`$. We can derive the exponential form of $`\cos(x)`$ as $`\cos(x)=\frac{e^{ix}+e^{-ix}}{2}`$. Unlike the real-valued version, it can take all complex values due to the exponential terms in the numerator.

**Examples**

```
>>> DerivativeSingleVariable(cos(x**2), 1)
-2*x*sin(x**2)
>>> DerivativeSingleVariable(cos(1), 1)
0
>>> cos(pi)
-1
>>> cos(pi/2)
0
>>> cos(2*pi/3)
-1/2
>>> cos(pi/12)
sqrt(2)/4 + sqrt(6)/4
```

## `tan(x)`

Computes the tangent of an angle in radians. Note that this function will automatically evaluate if $`\frac{x}{\pi}`$ is rational.

The tangent function is defined as $`\frac{\sin(x)}{\cos(x)}`$ which means that it has poles where $`\cos(x)=0`$ and it will evaluate to complex infinity. Unlike $`\sin(z)`$ and $`\cos(z)`$, it has a period of $`\pi`$. At it's poles it will also take every complex value infinitely often except for $`i`$ and $`-i`$.

**Examples**

```
>>> DerivativeSingleVariable(tan(x**2), 1)
2*x*(tan(x**2)**2 + 1)
>>> DerivativeSingleVariable(tan(1), 1)
0
>>> expand(tan(pi/8))
-1 + sqrt(2)
```

## `sec(x)`

Computes the secant of an angle in radians. Note that this function will automatically evaluate if $`\frac{x}{\pi}`$ is rational.

The function is defined as $`\frac{1}{\cos(x)}`$ which means it has poles at the roots of $`\cos(x)`$. It also has a period of $`2\pi`$. Due to the exponential term in the numerator, $`\sec(z)`$ is never 0 which means it can take any complex value except for 0.

**Examples**

```
>>> DerivativeSingleVariable(sec(x**2), 1)
2*x*tan(x**2)*sec(x**2)
>>> DerivativeSingleVariable(sec(1), 1)
0
```

## `csc(x)`

Computes the cosecant of an angle in radians. Note that this function will automatically evaluate if $`\frac{x}{\pi}`$ is rational. As $`\csc(z)=\frac{1}{\sin(z)}`$ this means that it has poles when $`\sin(z)=0`$. Due to the exponential term in the numerator, $`\csc(z)`$ is never 0 which means it can take any complex value except for 0.

**Examples**

```
>>> DerivativeSingleVariable(csc(x**2), 1)
-2*x*cot(x**2)*csc(x**2)
>>> DerivativeSingleVariable(csc(1), 1)
0
```

## `cot(x)`

Computes the cosecant of an angle in radians. Note that this function will automatically evaluate if $`\frac{x}{\pi}`$ is rational. As $`\cot(z)=\frac{\cos(z)}{\sin(z)}`$, it has poles when $`\sin(z)=0`$. Just like $`\tan(z)`$, it has a period of $`\pi`$.

**Examples**

```
>>> DerivativeSingleVariable(cot(x**2), 1)
2*x*(-cot(x**2)**2 - 1)
>>> DerivativeSingleVariable(cot(1), 1)
0
```

## `arcsin(x)`

Computes the arcsine of an angle in radians. This will automatically evaluate if $`x\in\left\{\infty,-\infty,0,1,-1\right\}`$ and in other cases when the input is a rational multiple of $`\pi`$. 

Since $`\sin(z)`$ is periodic, it means that we do not get a single-valued inverse function so by using the exponential form of $`\sin(z)`$, we get that $`\arcsin(z)=-i\ln(iz+\sqrt{1-z^{2}})`$. But since the logarithm has a branch cut, we pick a principal branch such that $`-\frac{\pi}{2}\le\text{Re}(\arcsin(z))\le\frac{\pi}{2}`$. The resulting branch cut is then along $`(-\infty,-1]\cup[1,\infty)`$. Due to the branch structure, for any $`z`$ there are infinitely many values for it spaced with $`2\pi`$.

**Examples**

```
>>> arcsin(1)
pi/2
>>> arcsin(-1)
-pi/2
>>> arcsin(-oo)
oo*I
>>> arcsin(oo)
-oo*I
```

## `arccos(x)`

Computes the arccosine of an angle in radians. This will automatically evaluate if $`x\in\left\{\infty,-\infty,0,1,-1\right\}`$ and in other cases when the input is a rational multiple of $`\pi`$. 

Since $`\cos(z)`$ is periodic, it means that we do not get a single-valued inverse function so by using the exponential form of $`\cos(z)`$, we get that $`\arccos(z)=-i\ln(iz+\sqrt{1-z^{2}})`$. But since the logarithm has a branch cut, we pick a principal branch such that $`0\le\text{Re}(\arccos(z))\le\pi`$. The resulting branch cut is then along $`(-\infty,-1]\cup[1,\infty)`$. Due to the branch structure, for any $`z`$ there are infinitely many values for it spaced with $`2\pi`$.

**Examples**

```
>>> arccos(1)
0
>>> arccos(0)
pi/2
>>> arccos(oo)
oo*I
```

## `arctan(x)`

Computes the arctangent of an angle in radians. This will automatically evaluate if $`x\in\left\{\infty,-\infty,0,1,-1\right\}`$ and in other cases when the input is a rational multiple of $`\pi`$.

Using the exponential form of tangent, we get that $`\arctan(z)=\frac{i}{2}\ln\left(\frac{1-iz}{1+iz}\right)`$ which becomes multivalued due to the logarithm. So we introduce a branch cut such that $`-\frac{\pi}{2}\le\text{Re}(\arcsin(z))\le\frac{\pi}{2}`$ which gives a cut along $`(-i\infty,-i]\cup[i,i\infty)`$.

**Examples**

```
>>> arctan(0)
0
>>> arctan(1)
pi/4
>>> arctan(oo)
pi/2
```

## `arctan2(y, x)`

| Input           | Value                    |
| --------------- | ------------------------ |
| `arctan2(y, x)` | Number in $`(-\pi,\pi]`$ |

| Errors              | Cause                 |
| ------------------- | --------------------- |
| `ZeroDivisionError` | $`y=0`$               |
| `TypeError`         | `y` or `x` is complex |

Computes the 2-argument arctangent function of a point in the complex plane. Recall that $`\arg(z)`$ is defined as the angle of a complex number. When $`z=a+bi`$ we compute this via the standard arctangent, but we use $`\text{arctan2}(y, x)`$ so that the angle is in the correct quadratant and the function has the range $`(-\pi,\pi]`$. The complete definition is the following:

$`\arctan 2\left(y,x\right) = \left\{\begin{array}{left} \arctan \left(\frac{y}{x}\right) & x > 0 \\ \arctan \left(\frac{y}{x}\right) + \pi  & y \geq 0,x < 0 \\ \arctan \left(\frac{y}{x}\right) - \pi  & y < 0,x < 0 \\ \frac{\pi }{2} & y > 0,x = 0 \\  - \frac{\pi }{2} & y < 0,x = 0 \\ {\mathrm{undefined}} & y = 0,x = 0 \\  \end{array}\right.`$

**Examples**

```
>>> arctan2(0, 1)
0
>>> arctan2(1, 1)
0.785398163397448
>>> arctan2(1, 0)
Error: division by zero
>>> arctan2(1, -1)
-0.785398163397448 + pi
>>> arctan2(0, -1)
pi
>>> arctan2(-1, -1)
0.785398163397448 - pi
>>> arctan2(-1, 0)
Error: division by zero
>>> arctan2(-1, 1)
-0.785398163397448
```

Compare this to the normal `arctan(x)` function:

```
>>> arctan(1/-1)
-pi/4
>>> arctan2(1, -1)
-0.785398163397448 + pi
```

As the function is a piecewise function, it will return an unevaluated derivative.

```
>>> PartialDerivative(arctan2(y, x), x, 1)
Derivative(arctan2(y, x), x)
>>> PartialDerivative(arctan2(y, x), y, 1)
Derivative(arctan2(y, x), y)
```

## `sinh(x)`

Computes the hyperbolic sine function which is given by $`\frac{e^{x}-e^{-x}}{2}`$.

**Examples**

```
>>> sinh(x)
sinh(x)
```

## `cosh(x)`

Computes the hyperbolic cosine function which is given by $`\frac{e^{x}+e^{-x}}{2}`$.

**Examples**

```
>>> cosh(x)
cosh(x)
```

## `tanh(x)`

Computes the hyperbolic tangent function which is given by $`\frac{\sinh(x)}{\cosh(x)}`$. Over the complex numbers, this means that $`\tanh(z)`$ has poles where $`\cosh(z)=0`$ which are at $`z=\pm\frac{i\pi}{2}`$.

**Examples**

```
>>> tanh(x)
tanh(x)
```

## `sech(x)`

Computes the hyperbolic secant function which is given by $`\frac{2}{e^{x}+e^{-x}}`$. Over the complex numbers, this means that $`\text{sech}(z)`$ has poles where $`e^{z}+e^{-z}=0`$ which are at $`z=\pm\frac{i\pi}{2}`$.

**Examples**

```
>>> sech(x)
sech(x)
```

## `csch(x)`

Computes the hyperbolic cosecant function which is given by $`\frac{2}{e^{x}-e^{-x}}`$. Over the complex numbers, this means that $`\text{csch}(z)`$ has poles where $`e^{z}-e^{-z}=0`$ which are at $`z=0`$ and $`z=i\pi`$.

**Examples**

```
>>> csch(x)
csch(x)
```

## `coth(x)`

Computes the hyperbolic cotangent function which is given by $`\frac{\cosh(x)}{\sinh(x)}`$. Over the complex numbers, this means that $`\coth(z)`$ has poles where $`\sinh(z)=0`$ which are at $`z=0`$ and $`z=i\pi`$.

**Examples**

```
>>> coth(x)
coth(x)
```

## `arcsinh(x)`

Computes the inverse hyperbolic sine function which is given by $`\ln(x+\sqrt{x^{2}+1})`$. But due to the square root and the logarithm, this has a branch cut selected so that $`-\frac{\pi}{2}\le\text{Im}(\text{arcsinh}(z))\le\frac{\pi}{2}`$ which gives a cut through $`(-i\infty,-i]\cup[i,i\infty)`$

**Examples**

```
>>> arcsinh(1)
log(1 + sqrt(2))
```

## `arccosh(x)`

Computes the inverse hyperbolic cosine function which is given by $`\ln(x+\sqrt{x^{2}-1})`$. But due to the square root and the logarithm, this has a branch cut selected so that $`0\le\text{Im}(\text{arccosh}(z))\le\pi`$ which gives a cut through $`(-\infty,1]`$

**Examples**

```
>>> arccosh(1)
0
```

## `arctanh(x)`

Computes the inverse hyperbolic tangent function which is given by $`\frac{1}{2}\ln\left(\frac{1+x}{1-x}\right)`$. But due to the square root and the logarithm, this has a branch cut selected so that $`-\frac{\pi}{2}<\text{Im}(\text{arctanh}(z))<\frac{\pi}{2}`$ which gives a cut through $`(-\infty,-1]\cup[1,\infty)`$

**Examples**

```
>>> arctanh(-1)
zoo
```

## `gamma(x)`

The gamma function is defined as the extension of the factorial function $`n!`$ to the complex numbers. The gamma function is defined as

$`\Gamma(z)=\int_{0}^{\infty}t^{z-1}e^{-t}dt`$

However this integral does not converge for $`\text{Re}(z)<0`$, so we can meromorphically continue it to the rest of the complex plane. Alternatively it can be defined as the function satisfying the functional equation or recurrence relation:

$`a_n=na_{n-1}`$

$`f(x)=xf(x-1)`$

However, the gamma function only passes through the values of $`(n-1)!`$ for a positive integer. This notation is due to Legendre who popularized the gamma function.

The meromorphic continuation has poles for every integer $`n<1`$.

**Examples**

```
>>> gamma(1)
1
>>> gamma(4)
6
>>> gamma(3/2)
sqrt(pi)/2
>>> conjugate(gamma(x))
gamma(conjugate(x))
>>> DerivativeSingleVariable(gamma(x), 1)
gamma(x)*polygamma(0, x)
>>> TaylorPolynomial(gamma(x), 0, 3)
x**3*(EulerGamma**4/24 + EulerGamma**2*pi**2/24 + EulerGamma*zeta(3)/3 + pi**4/160) + x**2*(-EulerGamma*pi**2/12 - zeta(3)/3 - EulerGamma**3/6) + x*(EulerGamma**2/2 + pi**2/12) - EulerGamma + 1/x
```

## `LowerIncompleteGamma(a, x)`

The lower incomplete gamma function, is defined as the meromorphic continuation of

$`\gamma(a,z)=\int_{0}^{z}t^{z-1}e^{-t}dt`$

to the entire complex plane.

**Examples**

```
>>> LowerIncompleteGamma(s, x)
s*gamma(s)*lowergamma(s, x)/gamma(s + 1)
>>> LowerIncompleteGamma(3, x)
(-x**2 - 2*x - 2)*exp(-x) + 2
>>> LowerIncompleteGamma(-1/2, x)
-2*sqrt(pi)*erf(sqrt(x)) + oo - 2*exp(-x)/sqrt(x)
```

## `RegularizedGamma(a, x)`

The regularized gamma function is defined as

$`P(s,z)=\frac{\gamma(s,z)}{\Gamma(s)}`$

where $`\gamma(s,z)`$ is the lower incomplete gamma function. This is also the cumulative distribution function for the gamma probability distribution with shape parameter $`s`$ and scale parameter 1.

**Examples**

```
>>> RegularizedGamma(1/2, 2/5)
erf(sqrt(10)/5)
>>> simplify(1 - erf(sqrt(10)/5))
1 - erf(sqrt(10)/5)
```

## `psi(x)`

Computes the digamma function and denoted as $`\psi(z)`$ and is defined as the derivative of $`\ln(\Gamma(z))`$

$`\psi(z)=\frac{d}{dz}(\ln(\Gamma(z)))=\frac{\Gamma'(z)}{\Gamma(z)}`$

This can also be defined as the polygamma function of order 0 or $`\psi_{0}(z)`$.

**Examples**

```
>>> psi(0)
zoo
>>> psi(x)
Piecewise((gamma(x)*polygamma(0, x), re(x) > 0), (Piecewise((gamma(-x)**2*hyper((x, x), (x + 1, x + 1), -1)/gamma(1 - x)**2 - gamma(x)**2*hyper((x, x), (x + 1, x + 1), -1)/gamma(x + 1)**2 + gamma(x)*polygamma(0, x), re(x) > 0), (Integral(t**(x - 1)*exp(-t)*log(t), (t, 0, oo)), True)), True))*Piecewise((1/gamma(x), re(x) > 0), (1/Integral(t**(x - 1)*exp(-t), (t, 0, oo)), True))
```

## `beta(a, b)`

The beta function or the Euler integral of the 1st kind is defined as

$`\text{B}(a, b)=\frac{\Gamma(a)\Gamma(b)}{\Gamma(a+b)}`$

such that $`\text{Re}(a)>0`$ and $`\text{Re}(b)>0`$

The beta function can be thought of as the complex-valued extension of the biomial coefficients and Pascal's triangle

**Examples**

```
>>> conjugate(beta(x, y))
beta(conjugate(x), conjugate(y))
>>> DerivativeSingleVariable(beta(x, y), x)
((polygamma(0, x) - polygamma(0, x + y))**2 + polygamma(1, x) - polygamma(1, x + y))*beta(x, y)
>>> DerivativeSingleVariable(beta(x, y), y)
((polygamma(0, x) - polygamma(0, x + y))*(polygamma(0, y) - polygamma(0, x + y)) - polygamma(1, x + y))*beta(x, y)
```

## `IncompleteBeta(a, b, x)`

The incomplete beta function is defined as

$`\text{B}(z,a,b)=\int_{0}^{z}t^{a-1}(1-t)^{b-1}dt`$

For $`z=1`$, the incomplete beta function coincides with the beta function. If $`a`$ and $`b`$ are natural numbers, it will be a degree-$`a+b-1`$ with rational coefficients.

**Examples**

```
>>> IncompleteBeta(a, b, x)
-0**a*gamma(a)*hyper((a, 1 - b), (a + 1,), 0)/gamma(a + 1) + x**a*gamma(a)*hyper((a, 1 - b), (a + 1,), x*exp_polar(2*I*pi))/gamma(a + 1)
>>> conjugate(IncompleteBeta(a, b, x))
conjugate(IncompleteBeta(a, b, x))
```

## `RegularizedBeta(a, b, x)`

The regularized beta function or regularized incomplete beta function is defined as

$`I(x,a,b)=\frac{\text{B}(z,a,b)}{\text{B}(a,b)}`$

It is the cumulative distribution function of the beta distribution and related to the cumulative distribution function of the binomial distribution with probability of success $`p`$ and $`n`$ Bernoulli trials.

**Examples**

```
>>> RegularizedBeta(a, b, x)
(-0**a*gamma(a)*hyper((a, 1 - b), (a + 1,), 0)/gamma(a + 1) + x**a*gamma(a)*hyper((a, 1 - b), (a + 1,), x*exp_polar(2*I*pi))/gamma(a + 1))*Piecewise((1/gamma(a), re(a) > 0), (1/Integral(t**(a - 1)*exp(-t), (t, 0, oo)), True))*Piecewise((1/gamma(b), re(b) > 0), (1/Integral(t**(b - 1)*exp(-t), (t, 0, oo)), True))*Piecewise((gamma(a + b), re(a) + re(b) > 0), (Integral(t**(a + b - 1)*exp(-t), (t, 0, oo)), True))
>>> conjugate(RegularizedBeta(a, b, x))
conjugate(RegularizedBeta(a, b, x))
```

## `erf(x)`

Computes the Gauss error function which is defined as

$`\text{erf}(z)=\frac{2}{\sqrt{\pi}}\int_{0}^{z}e^{-t^2}dt`$

This function appears in many integrals of the form $`e^{P(z)}`$ where $`P(z)`$ is a polynomial. In statistics, it appears as the cumulative distribution function of the normal distribution.

**Examples**

```
>>> erf(0)
0
>>> erf(oo)
1
>>> erf(-oo)
-1
>>> erf(-x)
-erf(x)
>>> conjugate(erf(z))
erf(conjugate(z))
>>> DerivativeSingleVariable(erf(x), 1)
2*exp(-x**2)/sqrt(pi)
```

## `nPr(n, r)`

Computes $`_{n}P_r`$ which is the number of ways to select $`r`$ elements from a set of $`n`$ elements without replacement without order mattering. It is defined as

$`_nP_r=\frac{n!}{r!(n-r)!}`$

**Examples**

```
>>> nPr(3, 2)
6
```

## `nCr(n, r)`

Computes the binomial coefficient $`_nC_r`$ or $`\binom{n}{r}`$. It is defined as

$`\binom{n}{r}=\frac{n!}{r!(n-r)!}`$

It counts the number of ways to select $`r`$ elements from a set of $`n`$ elements, without order or replacement. Entries in Pascal's triangle can be generated by the binomial coefficients, with the $`r`$-th entry in the $`n`$-th row, being $`\binom{n}{r}`$ if counting from 0.

**Examples**

```
>>> nCr(15, 8)
6435
>>> nCr(n, -1)
0
```

## `Si(x)`

Computes the sine integral and defined as

$`\text{Si}(z)=\int_{0}^{z}\frac{\sin(t)}{t}dt`$

which is an entire function, meaning that it is complex-differentiable on the entire complex plane.

**Examples**

```
>>> DerivativeSingleVariable(Si(x), 1)
sin(x)/x
>>> Si(I*x)
I*Shi(x)
>>> Si(-x)
-Si(x)
```

## `Ci(x)`

Computes the cosine integral for positive $`x`$ which is defined as

$`\text{Ci}(z)=-\int_{z}^{\infty}\frac{\cos(t)}{t}dt`$

where $`\gamma`$ is the Euler-Mascheroni constant. However, this integral only converges for $`\text{Re}(z)>0`$

**Examples**
```
>>> DerivativeSingleVariable(Ci(x), 1)
cos(x)/x
```

## `Ei(x)`

Computes the exponential integral which is defined as 

$`\int_{-\infty}^{z}\frac{e^t}{t}dt`$

This integral converges for all complex $`z\in\mathbb{C}`$, but not at $`z=0`$ due to a branch point there.

**Examples**

```
>>> Ei(-1)
-log(-exp_polar(I*pi)) - I*pi + Ei(exp_polar(I*pi))
>>> DerivativeSingleVariable(Ei(x), 1)
exp(x)/x
```

## `RiemannZeta(s)`

Computes the famous Riemann Zeta function and is defined as

$`\zeta(s)=\sum_{n=1}^{\infty }\frac{1}{n^{s}}`$

This sum converges for $`\text{Re}(s)>1`$ and does not implement the analytical continuation to the other half of the complex plane.

**Examples**

```
>>> zeta(s)
Piecewise((zeta(s), re(s) > 1), (Sum(n**(-s), (n, 1, oo)), True))
>>> zeta(2)
pi**2/6
>>> zeta(4)
pi**4/90
>>> zeta(0)
oo
>>> zeta(-1)
oo
>>> zeta(-4)
oo
>>> DerivativeSingleVariable(zeta(x), 1)
Derivative(zeta(x), x)
```

## `DiracDelta(x)`

The Dirac Delta function is not a function, like it's name suggests. Rather it behaves like a function that is 0 everywhere on the real line and infinity at $`x=0`$. It can be rigorously defined as a distribution, using the tools of measure theory. It can then be defined as the function $`\delta(x)`$ such that

$`\int_{-\infty }^{\infty }\delta(x)dx=1`$

Computationally, it can be represented as

$`\delta(x) = \begin{cases} 0 & x \neq 0 \\ \infty & \ x = 0 \end{cases}`$

**Examples**

```
>>> DiracDelta(1)
0
>>> DiracDelta(0)
oo
```

## `heaviside(x)`

The Heaviside step function, denoted as $`\theta(x)`$ is defined as the derivative of the Dirac Delta function which can be rigorously defined using distributional derivatives. Computationally it can be represented as

$`\theta(x) = \begin{cases} 0 & x < 0 \\ 1 & x \geq 0 \end{cases}`$

**Examples**

```
>>> heaviside(0)
1
>>> heaviside(-1)
0
```
