---
title: Mathematics in DBSolve 8
layout: default
lang: en
---

# Mathematics in DBSolve 8.42.6

Use these expressions in model code such as **Initial values** and **RHS**. Use a decimal point and scientific notation such as `1e-6`. End assignments with a semicolon.

## Model variables and solver symbols

| Name | Meaning |
| --- | --- |
| `X[0]`, `t` | Current simulation time in an ODE calculation. Use the Latin letter X in `X[0]`. |
| `X[1]`, `X[2]`, ... | ODE state variables in solver order. Models generated from a reaction network can also refer to states by their compound names. |
| `F[1]`, `F[2]`, ... | ODE right-hand sides. In RHS, assign `F[i]` the derivative of `X[i]` with respect to time. |
| `F[0]` | User-defined residual or objective value. The genetic algorithm fitter reads this value. |
| `V[1]`, `V[2]`, ... | Reaction rates in models that use numbered rates. Define each rate before using it in an equation. |
| `Pool[1]`, `Pool[2]`, ... | Conserved pool totals in models that use conservation relations. Set their initial values in **Initial values**. |
| `realTime` | Elapsed computation time measured by DBSolve. |
| `nleq[1]` through `nleq[10]` and `nlineq[1]` through `nlineq[10]` | Equality and inequality constraints for genetic algorithm fitting. The fitter checks equality against a tolerance and expects inequality values to be nonnegative. |

For a one-state model, set the initial value with `X[1] = 1;` in **Initial values** and use `F[1] = -k * X[1];` in **RHS**, with `k` defined in **Initial values**.

During fitting, DBSolve can populate `fitterIteration` with the number of objective-function calls. This symbol is created during fitting output and may be unavailable before the first update. In scan and fitting reports, `scanIteration` is the scan index, and the reported `fitterIteration` counts fitting iterations.

## Reserved names

- Use names such as `k1` or `initial_rate` for your own variables. Start with a letter, then use letters, digits or underscores.
- Reserve `t`, `realTime`, and the solver's indexed names shown above for their intended roles. `Boris[1]` is also registered internally.
- You cannot use the exact name of a built-in function as a variable name. For example, `sin = 2;` and `max2 = 2;` are invalid assignments. Names such as `sin_value` and `maxn_result` are valid. Control-flow keywords recognized by the lexer include `if`, `else`, `do`, `for`, `goto`, `return`, `switch` and `while`.
- `F` and `V` **can be used as scalar variable names**. `F` is a separate identifier from `F[0]` or `V[1]`.

## Operators

| Syntax | Meaning |
| --- | --- |
| `a + b`, `a - b`, `-a` | Addition, subtraction and negation |
| `a * b`, `a / b` | Multiplication and division. Write `2 * x` explicitly. |
| `a % b` | Integer remainder. Both operands are truncated toward zero. The truncated divisor must be nonzero. |
| `a ^ b` | Exponentiation. `2 ^ 3` is `8`. |
| `(a + b)` | Group an expression. Use parentheses around negative bases and nested powers. |
| `x = expression;` | Assign a value. `=` is the assignment operator. |

## Comparisons and conditions

- `==`, `!=` test equality and inequality. `<`, `<=`, `>`, `>=` compare order. Equality uses exact numeric comparison.
- In model code, use comparisons in conditions such as `if (x > 0) { y = x; } else { y = 0; }`. Use nested `if` blocks to combine conditions. The grammar does not support `&&`, `||`, `!` or chained comparisons.
- `ifgt(a,b,u,v)`, `ifge(a,b,u,v)`, `iflt(a,b,u,v)`, `ifle(a,b,u,v)` and `ifeq(a,b,u,v)` return `u` when the corresponding comparison holds and `v` otherwise. Both result expressions are evaluated. Use an `if` block to guard operations such as division by zero.

## Built-in functions

| Function | Meaning |
| --- | --- |
| `abs(x)`, `fabs(x)` | Absolute value |
| `sign(x)` | `-1` for negative values and `1` for positive values. Undefined at zero. |
| `floor(x)`, `ceil(x)` | Round down or up to the nearest integer |
| `sqrt(x)`, `pow(x,y)` | Square root and `x` raised to power `y` |
| `exp(x)`, `ln(x)`, `log(x)`, `log10(x)` | Exponential, natural logarithm (`ln` and `log`), and base-10 logarithm |
| `sin(x)`, `cos(x)`, `tan(x)` | Trigonometric functions. Angles are in radians. |
| `asin(x)`, `acos(x)`, `atan(x)` | Inverse trigonometric functions. Results are in radians. |
| `min2(a,b)`, `max2(a,b)`, `min3(a,b,c)`, `max3(a,b,c)` | Minimum and maximum of two or three values |
| `minn(a,b,...)`, `maxn(a,b,...)` | Minimum and maximum of a list of values |
| `factorial(n)` | Factorial of a nonnegative integer. `factorial(0)` is `1`. |

Keep function arguments in their real-valued domains. For example, use `x >= 0` for `sqrt(x)`, `x > 0` for logarithms, and values from `-1` to `1` for `asin(x)` and `acos(x)`.
