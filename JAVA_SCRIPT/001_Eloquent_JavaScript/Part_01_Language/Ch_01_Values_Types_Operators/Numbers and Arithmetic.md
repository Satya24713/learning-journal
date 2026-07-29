
This note details the inner workings of the `number` type in [[JavaScript]], including its binary storage limits, arithmetic operators, precedence rules, and special numeric values.

---

## 1. Technical Specification of the Number Type
In [[JavaScript]], numeric values are not split into distinct types like integers and floats (as in other languages). All numbers belong to a single `number` type.

### Memory Footprint & Storage Limits
*   **64-Bit Fixed Storage**: [[JavaScript]] uses a fixed **64 bits** to store a single number value.
*   **The Binary Ceiling**: With 64 binary digits, the total number of unique patterns that can be represented is $2^{64}$, which equates to approximately **18 quintillion** (an 18 followed by 18 zeros).
*   **Historical Context**: Early computer memory was highly restricted, forcing developers to use 8-bit or 16-bit integers, which frequently suffered from *overflow* (exceeding the maximum value a bit pattern could hold). With modern 64-bit architectures, overflow is only a concern when dealing with astronomical figures.

### Bit Allocation Breakdown
The 64 bits of a [[JavaScript]] number are divided to handle signs, decimals, and scale:
1.  **Sign Bit**: Exactly **1 bit** is dedicated to indicating whether the number is positive or negative.
2.  **Decimal Point Position**: A portion of the bits is used to store the location of the decimal point, allowing for non-whole (fractional) numbers.
3.  **Maximum Safe Integer**: Because of this division of labor among the 64 bits, the actual maximum whole number that can be safely stored with absolute precision is in the range of **9 quadrillion** (15 zeros).

---

## 2. Integers vs. Fractional Approximations
The distinction between whole numbers (integers) and fractional numbers is critical for mathematical accuracy in code.

### Integers
*   Any whole number calculation below the **9 quadrillion** threshold is guaranteed to be **perfectly precise**.
*   Example:
    ```javascript
    13 // Interpreted precisely as the value 13 in memory
    ```

### Fractional Numbers
*   Written using a decimal point (dot):
    ```javascript
    9.81
    ```
*   **Scientific Notation**: For exceptionally large or small scale values, use the exponent indicator `e` or `E` (representing $\times 10^N$):
    ```javascript
    2.998e8 // 2.998 x 10^8 = 299,800,000
    ```
*   **The Precision Warning**: Calculations involving fractional numbers are generally **not precise**. Just as the mathematical constant $\pi$ (pi) cannot be represented completely by a finite sequence of decimal numbers, fractional numbers lose minor precision when forced into a finite 64-bit binary layout. 
*   *Implementation Rule*: Always treat fractional digital numbers as **approximations**, never as absolute, exact values.

---

## 3. Arithmetic Operators
[[JavaScript]] supports standard binary operators to combine and transform numbers.

| Operator | Operation | Code Example | Output | Source |
| :---: | :--- | :--- | :--- | :--- |
| `+` | Addition | `100 + 4` | `104` | |
| `-` | Subtraction | `100 - 4` | `96` | |
| `*` | Multiplication | `100 * 4` | `400` | |
| `/` | Division | `100 / 4` | `25` | |
| `%` | Remainder (Modulo) | `314 % 100` | `14` | |

### Modulo / Remainder (`%`) Mechanics
The `%` operator returns the **remainder** of dividing the left-hand operand by the right-hand operand.
*   `314 % 100` evaluates to `14` (since $100 \times 3 = 300$, leaving a remainder of $14$).
*   `144 % 12` evaluates to `0` (since $12$ divides into $144$ perfectly with no remainder).

---

## 4. Operator Precedence and Associativity
When multiple operators appear in a single expression without explicit grouping, the [[JavaScript]] engine resolves them based on predefined **precedence** ranks.

### Precedence Hierarchy (Highest to Lowest)
1.  **Parentheses**: `()` (Forces explicit evaluation)
2.  **Multiplicative Operators**: `*`, `/`, `%`
3.  **Additive Operators**: `+`, `-`

### Precedence Rule Examples
*   **Multiplication before Addition**:
    ```javascript
    100 + 4 * 11 // Evaluates to 144. (4 * 11 = 44, then 100 + 44)
    ```
*   **Forcing Grouping**:
    ```javascript
    (100 + 4) * 11 // Evaluates to 1144. (100 + 4 = 104, then 104 * 11)
    ```

### Associativity (Left-to-Right Execution)
When operators of equal precedence appear consecutively, they evaluate from **left to right**.
```javascript
1 - 2 + 1 // Evaluates to 0. 
          // Computed as: (1 - 2) + 1
          //               -1     + 1 = 0
```

---

## 5. Special Numbers
[[JavaScript]] reserves three special values that belong to the `number` type but do not behave like standard numbers.

### 1. `Infinity`
*   Represents positive infinity ($\infty$).
*   Result of dividing a positive number by zero: `100 / 0` evaluates to `Infinity`.
*   Operations on infinity remain infinite: `Infinity - 1` still evaluates to `Infinity`.

### 2. `-Infinity`
*   Represents negative infinity ($-\infty$).

### 3. `NaN` (Not a Number)
*   Despite its literal meaning, its type is strictly `number`.
*   Represents the result of an invalid or mathematically nonsensical operation.
*   **Trigger Examples**:
    ```javascript
    0 / 0                 // NaN
    Infinity - Infinity   // NaN
    ```
*   *Warning*: Any arithmetic operation performed on `NaN` will continue to propagate `NaN` down the line.
