# Identifiers and keywords
Identifiers are unlimited in range. Case is significant. Function name must be capitalized, variable name must not.
* **identifier** ::= [a-zA-Z][a-zA-Z0-9]*

## Keywords
The following keywords are used as reserved words and cannot be used as ordinary identifiers.
<table>
<tr>
    <td>if</td>
    <td>else</td>
    <td>while</td>
    <td>func</td>
    <td>var</td>
</tr>
<tr>
    <td>for</td>
    <td>from</td>
    <td>to</td>
    <td>downto</td>
    <td>return</td>
</tr>
</table>

# Expressions
Expression is a combination of literals, operators, identifiers and function calls that after evaluation produces another value. They are written in Polish (prefix) notation.

## Literals
Literals are used to represent constant values of built-in types.

### String literals
String literals are enclosed in pair of quotes. <br>
> `"Hello world"`

### Numeric literals
There is only one type of numeric literal: integer. They don't include a sign, an expression like `-1` is a combination of the operator `-` and the literal `1`.

## Operators
An operator is a symbol that tells the interpreter to perform specific mathematical or logical manipulations. Operators are _n-ary_, they are able to take any number of arguments. These operators are exception `= ! %`.

### Arithmetic operations
| Name           | Syntax      | Example                 |
| -------------- | ----------- | ----------------------- |
| Assignment     | (= a b)     | (= x 42)                |
| Addition       | (+ args...) | (+ 1 2 3) will give 6   |
| Substraction   | (- args...) | (- 9 4 2) will give 3   |
| Unary minus    | (- a)       | (- 1)                   |
| Multiplication | (* args...) | (* 7 2 3) will give 42  |
| Division       | (/ args...) | (/ 60 2 3) will give 10 |
| Modulo         | (% a b)     | (% 3 2) will give 1     | 

### Relational operations
| Name                     | Syntax       | Example                |
| ------------------------ | ------------ | ---------------------- |
| Equal to                 | (== args...) | (== 1 2 3) will give 0 |
| Not equal to             | (!= args...) | (!= 1 2 3) will give 1 |
| Greater than             | (> args...)  | (> 1 2 3) will give 0  |
| Less than                | (< args...)  | (< 1 2 3) will give 1  |
| Greater than or equal to | (>= args...) | (>= 3 3 2) will give 1 |
| Less than or equal to    | (<= args...) | (<= 1 3 2) will give 0 |

### Logical operations
| Name        | Syntax         | Example                   |
| ----------- | -------------- | ------------------------- |
| Logical NOT | (! a)          | (! 0) will give 1         |
| Logical AND | (&& args...)   | (&& 8 0 3) will give 0    |
| Logical OR  | (\|\| args...) | (\|\| 0 0 42) will give 1 |

## Function calls
Defined function can be called by writing it's name and passing required number of arguments by following manner: <br>
> `Identifier( args... )`

# TODO