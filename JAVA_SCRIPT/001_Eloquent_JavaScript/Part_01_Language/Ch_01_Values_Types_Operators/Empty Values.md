

This note details [[JavaScript]]'s two special values used to represent the absence of meaningful data: **`null`** and **`undefined`**.

---

## 1. What are Empty Values?
In [[JavaScript]], `null` and `undefined` are unique values that are themselves their own types, but they carry absolutely no information. 

They are used to denote that a variable, property, or expression lacks a **meaningful value**.

```mermaid
graph TD
    A["Absence of Meaning"] --> B["undefined<br>(System has no value/unassigned)"]
    A --> C["null<br>(Explicitly set to empty)"]
```

### The Pragmatic View
The difference in meaning between `undefined` and `null` is largely an accident of [[JavaScript]]'s historical design. In everyday programming, their semantic differences are minor. 
*   **Recommendation**: Treat them as **mostly interchangeable** in your daily development.

---

## 2. Where does `undefined` come from?
While you can write the word `undefined` explicitly, you will most frequently encounter it implicitly. 
*   Many operations in the language that do not produce a meaningful value will yield `undefined` simply because [[JavaScript]] is syntactically required to return *some* value.
*   *Example*: Declaring a variable without assigning it a value (which we will explore in [[Program Structure]]) will yield `undefined`.

---

## 3. Comparison Mechanics
Comparing empty values is where many developers introduce bugs. Because of [[Type Coercion]] (automatic type conversion), empty values have highly specific comparison behaviors under loose (`==`) and strict (`===`) operators.

### I. Loose Equality (`==`)
When comparing different types with the loose equality operator, [[JavaScript]] uses a specific, protective rule for empty values: **`null` and `undefined` are loosely equal only to each other, and to nothing else**.

| Comparison | Result | Why? |
| :--- | :---: | :--- |
| `null == undefined` | `true` | They are treated as equivalent empty states under loose rules. |
| `null == 0` | `false` | `null` is not converted to `0` during a loose comparison. |
| `undefined == false` | `false` | `undefined` is not converted to a Boolean during a loose comparison. |
| `null == ""` | `false` | `null` does not loosely equal an empty string. |

### II. Strict Equality (`===`)
Because `null` and `undefined` belong to two entirely different types, checking them with strict equality avoids type conversion and immediately yields `false`.

```javascript
console.log(null === undefined); 
// → false (Value types are different)
```

---

## 4. The `== null` Design Pattern
Because of the loose comparison rules detailed above, developers use a highly elegant shortcut to verify if a variable actually contains a "real" (non-empty) value.

Instead of writing two separate checks:
```javascript
// Verbose check
if (value !== null && value !== undefined) {
  // Execute code...
}
```

You can write a single loose comparison to cover both empty states:
```javascript
// Elegant shortcut
if (value != null) {
  // This code runs ONLY if "value" is a real value 
  // (i.e., it is neither null nor undefined).
}
```

> [!TIP]
> This pattern is highly valued in the developer community. Comparing a value to `null` with `==` or `!=` is a clean, standard way to filter out both empty states simultaneously.

---

## 5. Interaction with Nullish Coalescing (`??`)
Because `null` and `undefined` are the only two "nullish" values in the language, they are the exclusive triggers for the **Nullish Coalescing Operator (`??`)** covered in [[Logical Operators]]. 

```javascript
console.log(null ?? "default");      // → "default" (null is nullish)
console.log(undefined ?? "default"); // → "default" (undefined is nullish)
console.log(0 ?? "default");         // → 0 (0 is falsy, but NOT nullish, so it is preserved)
```
