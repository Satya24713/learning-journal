

This note explores operators that do not conform to the standard binary pattern (which acts on two values). It details **unary operators** (acting on one value) and [[JavaScript]]'s single **ternary operator** (acting on three values), including their execution and evaluation mechanics.

---

## 1. Arity in Operators
Operators are categorized by their **arity**—the number of operands (values) they require to perform an operation.


| **Arity** | **Operands Required** | **Common Examples** |
|:---------:|:--------------------:|---------------------|
| Unary | 1 | `typeof`, `!`, Unary `-`, `++`, `--` |
| Binary | 2 | `+`, `-`, `*`, `/`, `%`, `>`, `<`, `===`, `!==`, `&&`, `||` |
| Ternary | 3 | `condition ? expr1 : expr2` |


---

## 2. Unary Operators
Unary operators take exactly one value to produce a result.

### I. The `typeof` Operator
Unlike arithmetic symbols, `typeof` is written as a keyword word. It evaluates the value to its right and produces a **string** representing that value's data type.

```javascript
console.log(typeof 4.5);
// → "number"

console.log(typeof "x");
// → "string"
```

### II. The Unary Minus (`-`)
The minus sign is a versatile operator that can act as both a binary operator (for subtraction) and a unary operator (for negation).
*   When placed before a single numeric expression, it negates the resulting number.

```javascript
// Binary Subtraction vs. Unary Negation
console.log(- (10 - 2));
// → -8
```

### III. The Logical Not (`!`)
Written as an exclamation mark (`!`), this unary operator is used to logically invert a Boolean value.
*   Placing `!` before `true` yields `false`.
*   Placing `!` before `false` yields `true`.
*(Note: Its interactions with non-Boolean values are detailed in [[Logical Operators]]).*

---

## 3. The Ternary (Conditional) Operator
The **conditional operator** is the only operator in [[JavaScript]] that operates on **three distinct values**. It is written using a question mark (`?`) and a colon (`:`).

### Syntax
```javascript
condition ? expressionIfTrue : expressionIfFalse
```

### Execution Flow
1.  The operator evaluates the expression to the left of the question mark (`condition`).
2.  If the condition converts to `true`, the operator selects and returns the middle value (`expressionIfTrue`).
3.  If the condition converts to `false`, the operator selects and returns the right-most value (`expressionIfFalse`).

```javascript
console.log(true ? 1 : 2);
// → 1

console.log(false ? 1 : 2);
// → 2
```

---

## 4. Lazy Evaluation (Conditional Short-Circuiting)
A critical feature of the conditional operator is that **only the selected expression is evaluated**. 

```mermaid
graph TD
    A["Evaluate Condition"] -->|true| B["Evaluate Middle Expression"]
    A -->|false| C["Evaluate Right Expression"]

    B --> D["Return Middle Value"]
    C --> E["Return Right Value"]

    X["Note"] -.-> B
    X -.-> C

    X["Only ONE branch is evaluated.<br/>If true → Right is ignored.<br/>If false → Middle is ignored."]
```

If the condition is `true`, the middle expression is run, and the right-hand expression is completely ignored. Conversely, if the condition is `false`, the right-hand expression runs, and the middle expression is ignored. This prevents unnecessary computation and avoids executing code that could trigger errors in the inactive branch.

```javascript
// The division by zero is never executed because the condition is true
console.log(true ? "Safe" : (10 / 0)); 
// → "Safe"
```
