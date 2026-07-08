| Command | Description |
|----|----|
| CommonDenominator(f, g) | Computes the common denominator for 2 rational functions |
| CompleteSquare(P) | Completes the square for $`ax^{2} + bx + c`$ |
| CrossProduct(u, v) | Returns the cross product for 2 vectors $`\overrightarrow{u}`$ and $`\overrightarrow{v}`$ in 3D space |
| DivisionInteger(a, b) | Returns quotient after division |
| DivisionPolynomial(P, Q) | Returns the quotient and remainder after polynomial division |
| DivisorsCount(n) | Returns the number of divisors of $`n`$ |
| DivisorsList(n) | Returns a list of all divisors of $`n`$ |
| sigma(n) | Computes the divisor sum function. Which computes the sum of all positive divisors of an integer $`n`$ |
| DotProduct(u, v) | Computes the dot product for 2 vectors $`\overrightarrow{u}`$ and $`\overrightarrow{v}`$ |
| expand(expression) | Expands an expression |
| factorise(expression) | Factors an expression to be irreducible over the rational numbers |
| FromBase(n_string, base) | Converts a number from a specified base |
| gcd(*expressions) | Computes the greatest common divisor of a list of numbers or polynomials |
| IrrationalFactor(expression) |  |
| IsFactored(expression) | Checks if an expression is factored. If it is factored it returns True, otherwise False |
| IsPrime(n) | Checks whether an integer $`n`$ is prime. For $`n < 2^{64}`$ it will always succeed and for small numbers a deterministic Miller-Rabin test is performed. For higher values it uses the Strong Bailie-PSW probabilistic test. |
| lcm(*expressions) | Returns the least common multiple of a list of numbers or polynomials |
| maximum(*numbers) | Returns the maximum value of a list of numbers |
| MaximumFunction(f, variable) | Computes the local minimum of a function with respect to a given variable |
| minimum(*numbers) | Returns the minimum value of a list of numbers |
| MinimumFunction(f, variable) | Computes the local maximum of a function with respect to a given variable |
| ModNumber(a, n) | Returns the remainder after division |
| ModPolynomial(P, Q) | Returns the remainder after polynomial division |
| NextPrime(n) | Returns the smallest prime larger than $`n`$ |
| NSolutions(left, right, start, variable) | Solves an equation numerically with respect to a variable. Note that it fail to converge to the actual solution if given a bad starting point |
| NSolveEquationSystem(*equations, variables) | Solves a system of equations numerically. Pass your equations and variables as a list. Note that the length of the list must be an even number. |
| PreviousPrime(n) | Returns the largest prime smaller than $`n`$ |
| PrimeFactors(n) | Returns a dictionary containing the prime factorization of $`n`$. The keys of the factorization are the prime numbers and the values are their multiplicity |
| simplify(expression) | Simplifies an expression |
| SolveEquation(left, right, variable) | Solves an equation symbolically with respect to a given variable. Note that highly nested expressions will fail. | 
| SolveEquationSystem(*equations, variables) | Solves a system of equations symbolically. Pass your equations and variables as a list. Note that the length of a list must be an even number. |
| SolveInequality(expression) | Solves a univariate inequality |
| ToBase(n, base) | Converts a number to a specified base |
