---
title: Mathematics in DBSolve 8
layout: default
lang: en
---

# Mathematics in DBSolve 8.42.6

Use these expressions in model code such as **Initial values** and **RHS**. Use a decimal point and scientific notation such as `1e-6`. End assignments with a semicolon.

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
