

This note covers the Boolean type in [[JavaScript]], the mechanics of comparison operators, the rules of lexicographical string comparison, and the unique computational properties of `NaN`.

---

## 1. The Boolean Type
The Boolean type represents truth values and consists of exactly two values:
*   **`true`**
*   **`false`**

These values are written as literal words and are used to distinguish between two mutually exclusive possibilities (such as "yes" or "no", "on" or "off", "active" or "inactive").

---

## 2. Comparison Operators
Comparison operators are binary operators that compare two operands and produce a Boolean value representing whether the comparison holds true in that case.

| Operator | Comparison | Example Code | Evaluated Result |
| :---: | :--- | :--- | :---: |
| `>` | Is Greater Than | `3 > 2` | `true` |
| `<` | Is Less Than | `3 < 2` | `false` |
| `>=` | Is Greater Than or Equal To | `5 >= 5` | `true` |
| `<=` | Is Less Than or Equal To | `10 <= 8` | `false` |
| `==` | Equal To (Loose) | `"5" == 5` | `true` |
| `!=` | Not Equal To (Loose) | `"Garnet" != "Ruby"` | `true` |
| `===` | Strictly Equal To | `"5" === 5` | `false` |
| `!==` | Strictly Not Equal To | `"" !== false` | `true` |

---

## 3. String Comparison Mechanics (Lexicographical Ordering)
In [[JavaScript]], you can compare strings using the traditional greater-than and less-than operators. This comparison is performed character-by-character from left to right.

```mermaid
graph TD
    A["'Z' < 'a'?"]
    B["Unicode: Z = 90"]
    C["Unicode: a = 97"]
    D["90 < 97"]
    E["true"]

    A --> B
    A --> C
    B --> D
    C --> D
    D --> E
```

### Lexicographical Rules
1.  **Unicode Evaluation**: The engine does not use a standard dictionary ordering. Instead, it compares the numerical Unicode values (code points) of the characters one by one.
2.  **Case Sensitivity**: Uppercase letters are always "less than" lowercase letters in Unicode. For example, `"Z" < "a"` evaluates to `true`.
3.  **Non-alphabetic Characters**: Symbols, punctuation marks (such as `!`, `-`, spaces), and numbers are also placed within this ordering sequence based on their Unicode assignments.
4.  **Sequential Resolution**: The engine compares characters until it finds a difference. If one string is a prefix of another, the shorter string is considered "less than" the longer one.

```javascript
console.log("Aardvark" < "Zoroaster"); // → true (A comes before Z)
console.log("Z" < "a");                // → true (Uppercase Z is less than lowercase a)
```

---

## 4. The NaN Self-Inequality Exception
In [[JavaScript]], there is exactly one value that is **not equal to itself**: `NaN` (Not a Number).

```javascript
console.log(NaN == NaN); 
// → false
```

### The Theory Behind It
`NaN` is a special numeric value designed to denote the result of an invalid or nonsensical computation. Because any two distinct nonsensical calculations (e.g., subtracting infinity from infinity vs. dividing zero by zero) do not necessarily share the same root cause or output, [[JavaScript]] treats `NaN` as unique. It is not equal to the result of any other invalid computation.

> [!TIP]
> To check if a value is `NaN`, you cannot use `value == NaN`. You must use the built-in helper function `Number.isNaN(value)` instead.

---

## 5. Loose vs. Strict Equality
Understanding the difference between loose and strict equality is critical to avoiding bugs related to implicit type conversions.

```mermaid
flowchart LR

A["==="]
A --> B["Types same?"]
B -->|Yes| C["Compare values"]
B -->|No| D["false"]

E["=="]
E --> F["Types same?"]
F -->|Yes| G["Compare values"]
F -->|No| H["Convert types"]
H --> G
```

### Loose Equality (`==` and `!=`)
*   If the types of the two values being compared differ, [[JavaScript]] will automatically try to convert (coerce) one or both values to a matching type before performing the comparison.
*   This can lead to highly unintuitive results:
    ```javascript
    console.log(0 == false);  // → true
    console.log("" == false); // → true
    ```

### Strict Equality (`===` and `!==`)
*   The strict equality operators **do not perform type conversion**.
*   They verify that both the **value** and the **type** are precisely identical.
*   If the types are different, the comparison immediately returns `false` (or `true` for `!==`).

```javascript
console.log("" === false); 
// → false (Type string !== Type boolean)
```

> [!IMPORTANT]
> Always use the three-character comparison operators (`===` and `!==`) defensively. This prevents unexpected automatic conversions (type coercion) from introducing silent logic bugs into your programs.
