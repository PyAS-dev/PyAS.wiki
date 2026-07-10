# Functions

This module implements all elementary and some special functions. Future updates will include more special functions.

All trigonometric functions will assume the argument is in radians

For complex inputs it will return the principal branch

Note that `AbsoluteValue`, `sign`, `arctan2`, `DiracDelta` and `heaviside` assume inputs are real numbers.

## `sqrt(x)`

| Input Parameters | Value |
|---|---|
| `x` | Real or complex number |

| Output Parameters | Value |
|---|---|
| `sqrt(x)` | Real or complex number |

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