

This note covers [[JavaScript]]'s logical operators—**And (`&&`)**, **Or (`||`)**, **Not (`!`)**, and **Nullish Coalescing (`??`)**—their algebraic behaviors, precedence levels, and the computational mechanics of **short-circuit evaluation**.

---

## 1. The Core Logical Operators
[[JavaScript]] supports three traditional logical operators used to combine or invert [[Booleans and Comparisons]] values.

### I. Logical AND (`&&`)
*   **Arity**: Binary operator.
*   **Behavior**: Evaluates to `true` if and only if **both** operands are true. If either operand is false, it yields `false`.
```javascript
console.log(true && false); // → false
console.log(true && true);  // → true
```

### II. Logical OR (`||`)
*   **Arity**: Binary operator.
*   **Behavior**: Evaluates to `true` if **at least one** of the operands is true. It only yields `false` if both operands are false.
```javascript
console.log(false || true);  // → true
console.log(false || false); // → false
```

### III. Logical NOT (`!`)
*   **Arity**: Unary operator.
*   **Behavior**: Flips the Boolean value of its operand.
```javascript
console.log(!true);  // → false
console.log(!false); // → true
```

---

## 2. Precedence Hierarchy
When mixing logical operators with arithmetic and comparison operators, [[JavaScript]] evaluates them in a highly specific order.

### Precedence Order (Lowest to Highest)
1.  **Logical OR (`||`)**
2.  **Logical AND (`&&`)**
3.  **Comparison Operators** (`>`, `==`, etc.)
4.  **Arithmetic Operators** (`+`, `*`, etc.) and others

### Visual Precedence Evaluation
Let's analyze how the following expression resolves without parentheses:
```javascript
1 + 1 == 2 && 10 * 10 > 50
```

```mermaid
graph TD
    A["1 + 1 == 2 && 10 * 10 > 50"] --> B["Step 1: Arithmetic (+, *)"]
    B --> B1["(1 + 1) = 2"]
    B --> B2["(10 * 10) = 100"]
    B1 & B2 --> C["Step 2: Comparison (==, >)"]
    C --> C1["2 == 2 = true"]
    C --> C2["100 > 50 = true"]
    C1 & C2 --> D["Step 3: Logical AND (&&)"]
    D --> D1["true && true"]
    D1 --> E["Result: true"]
```

---

## 3. Truthy vs. Falsy Values
Logical operators can act on values that are not strictly of the Boolean type. In these scenarios, [[JavaScript]] coerces the values to Booleans to make logical decisions.

### The Falsy Values
Exactly **six values** in [[JavaScript]] are treated as **falsy** (they convert to `false` when evaluated in logical expressions):
1.  `false` (The Boolean literal)
2.  `0` (The numeric zero)
3.  `""` (An empty string)
4.  `NaN` (Not a Number)
5.  `null` (The empty value state)
6.  `undefined` (The unassigned value state)

*Every other value in [[JavaScript]] is **truthy** (converts to `true`)*.

---

## 4. Short-Circuit Evaluation
The binary logical operators `&&` and `||` do not actually return a Boolean `true` or `false` when evaluating non-Boolean values. Instead, they evaluate the left-hand operand, and depending on the outcome, return the **original, unconverted value** of either the left or right side.

### Or (`||`) Short-Circuit Flow
Returns the left-hand value if it can be converted to `true`; otherwise, it returns the right-hand value.

```mermaid
graph TD
    Start["Evaluate Left Operand"] --> Test{"Is Left Truthy?"}
    Test -- Yes --> Left["Return Left Value<br>(Right side ignored)"]
    Test -- No --> Right["Return Right Value<br>(Right side evaluated)"]
```

*   **Default Value Pattern**: This allows `||` to act as a fallback selector.
```javascript
console.log(null || "user");    // → "user" (null is falsy)
console.log("Agnes" || "user"); // → "Agnes" ("Agnes" is truthy)
console.log(0 || -1);           // → -1 (0 is falsy)
console.log("" || "!?");        // → "!?" ("" is falsy)
```

### And (`&&`) Short-Circuit Flow
Returns the left-hand value if it converts to `false`; otherwise, it returns the right-hand value.

```mermaid
graph TD
    StartAND["Evaluate Left Operand"] --> TestAND{"Is Left Falsy?"}
    TestAND -- Yes --> LeftAND["Return Left Value<br>(Right side ignored)"]
    TestAND -- No --> RightAND["Return Right Value<br>(Right side evaluated)"]
```

```javascript
console.log(false && "anything"); // → false (left side is falsy, returns false)
console.log("apple" && "banana"); // → "banana" (left side is truthy, returns right side)
```

> [!TIP]
> Because of short-circuiting, the right-hand expression is **never evaluated** if the left-hand side has already determined the outcome.
> ```javascript
> // This does NOT crash or evaluate to Infinity because the left side is false.
> console.log(false && (10 / 0)); 
> // → false
> ```

---

## 5. The Nullish Coalescing Operator (`??`)
The nullish coalescing operator (`??`) was introduced to fix a critical design limitation of using `||` for fallback values.

### The `||` Flaw with `0` and `""`
Often, we want to allow the numeric value `0` or an empty string `""` as a valid input. However, because both are falsy, the `||` operator will erroneously bypass them and return the fallback value.

### The `??` Solution
The `??` operator only falls back to the right-hand value if the left-hand value is strictly **`null`** or **`undefined`**. It preserves other falsy values like `0` or `""`.

```javascript
console.log(0 || 100);   // → 100 (0 is falsy, so it falls back)
console.log(0 ?? 100);   // → 0 (0 is falsy but not nullish, so it is kept)

console.log(null ?? 100); // → 100 (null is nullish, so it falls back)
```
