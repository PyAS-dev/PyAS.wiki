# Functions

| Command | Description |
|----|----|
| random(x) | Generates a random float in the interval $`\lbrack 0,\ 1)`$ |
| sqrt(x) | $`\sqrt{x}`$. Returns the principal square root |
| cbrt(x) | $`\sqrt[3]{x}`$. Returns the principal cube root |
| NRoot(x, n) | $`\sqrt[n]{x}`$. Returns the principal $`n`$-th root |
| AbsoluteValue(x) | $`\left|x\right|`$. Returns the absolute value of a number |
| sign(x) | Returns the sign of a number, 1 for positive, 0 for 0 and -1 for negative numbers |
| arg(z) | Returns the argument or angle $`\theta`$ of a complex number in radians |
| conjugate(z) | Returns the complex conjugate for a complex number |
| Re(z) | Returns the real part of a complex number. Note that it only performs elementary analysis and will fail for complicated expressions |
| Im(z) | Returns the imaginary part of a complex number. Note that it only performs elementary analysis and will fail for complicated expressions |
| floor(x) | Returns the largest integer smaller than $`x`$. For complex numbers it will take the floor of the real and imaginary parts separately |
| ceil(x) | Returns the smallest integer greater than $`x`$. For complex numbers it will take the ceiling of the real and imaginary parts separately. |
| NearestInteger(x) | Returns the closest integer to $`x`$ |
| frac(x) | Returns the decimal part of a float |
| log(x, b) | $`\log_{b}(x)`$. Returns the logarithm with base $`b`$ |
| exp(x) | $`\exp(x)`$. The exponential function $`e^x`$. |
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
| arctan2(y, x) | Returns the quadrant-aware arctangent for a point $`(x,\ y)`$. Note that arctan2(0, 0) will return undefined. |
| sinh(x) | Returns the hyperbolic sine which has the formula $`\frac{e^{x} - e^{- x}}{2}`$ |
| cosh(x) | Returns the hyperbolic cosine which has the formula $`\frac{e^{x} + e^{- x}}{2}`$ |
| tanh(x) | Returns the hyperbolic tangent which as the formula $`\frac{\sinh(x)}{\cosh(x)}`$ |
| sech(x) | Returns the hyperbolic secant which has the formula $`\frac{2}{e^{x} + e^{- x}}`$ |
| csch(x) | Returns the hyperbolic cosecant which has the formula $`\frac{2}{e^{x} - e^{- x}}`$ |
| coth(x) | Returns the hyperbolic cotangent which has the formula $`\frac{\cosh(x)}{\sinh(x)}`$ |
| arcsinh(x) | Returns the inverse hyperbolic sine which has the formula $`\ln \left(x + \sqrt{x^2 + 1}\right)`$ |
| arccosh(x) | Returns the inverse hyperbolic cosine which has the formula $`\ln \left(x + \sqrt{x^2 - 1}\right)`$ |
| arctanh(x) | Returns the inverse hyperbolic tangent which has the formula $`\frac{\ln \left(\frac{1 + x}{1 - x}\right)}{2}`$ |
| gamma(x) | Returns the gamma function which analytically continues the factorial to complex numbers. This has poles at all negative integers. |
| LowerIncompleteGamma(a, x) | Returns the lower incomplete gamma function which can be defined as the meromorphic continuation of $`\gamma(s,\ x) = \int_{0}^{x}{t^{s - 1}e^{- t}dt}`$ |
| RegularizedGamma(a, x) | Returns the regularized gamma function which is the cumulative distribution function for gamma variables with shape parameter $`s`$ and scale parameter 1 |
| psi(x) | Computes the digamma function which is the 1st logarithmic derivative $`(\ln(\Gamma(z)))'`$ of the gamma function |
| beta(a, b) | Computes the beta function also known as the Euler integral of the 1st kind. In terms of the gamma function it is $`\frac{\Gamma(a)\Gamma(b)}{\Gamma(a + b)}`$, often used in probability and statistics. |
| IncompleteBeta(a, b, x) | Computes the incomplete beta function which is defined as $`I_x\left(a,b\right) = \int_0^xt^{a - 1}\left(1 - t\right)^{b - 1}dt`$. For $`x = 1`$ it coincides with the beta function |
| RegularizedBeta(a, b, x) | Computes the regularized beta function which is the cumulative distribution function of the beta distribution |
| erf(x) | Computes the Gauss error function which has the formula $`\frac{2}{\sqrt{\pi}}\int_{0}^{x}{e^{{- t}^{2}}dt}`$ |
| nPr(n, r) | Returns the number of ways to choose $`r`$ elements from a set of $`n`$ elements without replacement and taking into account order. It has the formula $`\frac{n!}{(n - r)!}`$ |
| nCr(n, r) | Return the binomial coefficient $`\binom{n}{r}`$ which counts the number of ways to select $`r`$ objects from a set of $`n`$ objects without replacement or order. It has the formula $`\frac{n!}{r!(n - r)!}`$ |
| Si(x) | Computes the sine integral which is $`\int_{0}^{x}{\frac{\sin(t)}{t}dt}`$ |
| Ci(x) | Computes the cosine integral. It’s formula is $`- \int_{x}^{\infty}{\frac{\cos(t)}{t}dt}`$. Note that it is defined only for positive $`x`$. For complex inputs it’s defined for all $`\mathfrak{R}(z) > 0`$ |
| Ei(x) | Computes the exponential integral which is defined as $`\int_{- \infty}^{x}{\frac{e^{t}}{t}dt}`$ |
| RiemannZeta(s) | Computes the Riemann Zeta function. Note that it does not implement the analytical continuation to $`\mathfrak{R}(s) < 1`$ |
| DiracDelta(x) | Return the Dirac-delta function which is 0 everywhere except for $`x = 0`$ where it is $`\infty`$. |
| heaviside(x) | Returns the Heaviside step function where the convention is 1 for $`x = 0`$ |