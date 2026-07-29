

This note covers the `string` type in [[JavaScript]], which is used to represent textual data. It details how strings are declared, how special characters are escaped, how strings are represented at the binary level, and the superpowers of template literals.

---

## 1. Declaring Strings
Strings represent text and are declared by wrapping content in quotes. [[JavaScript]] offers three distinct ways to write them, which must match at the beginning and the end of the string:

1.  **Single Quotes**: `'Float on the ocean'`
2.  **Double Quotes**: `"Lie on the ocean"`
3.  **Backticks**: `` `Down on the sea` ``

You can put almost any character between these quotes, and [[JavaScript]] will successfully create a string value out of it.

---

## 2. Escaping Special Characters
Certain characters cannot easily be typed directly into a string. For example, placing a quote inside a string enclosed by the same quote type will prematurely close the string and cause syntax errors. 

To solve this, [[JavaScript]] uses the **backslash (`\`)** as an **escape character**. A backslash indicates that the character immediately following it has a special meaning.

### Escape Sequence Reference

| Sequence | Real Character | Example Code | Evaluated Result | Source |
| :---: | :--- | :--- | :--- | :--- |
| `\"` | Double Quote | `"She said, \"Hello!\""` | `She said, "Hello!"` | |
| `\'` | Single Quote | `'It\'s a beautiful day'` | `It's a beautiful day` | |
| `\n` | Newline | `"First line\nSecond line"` | Spans across two lines | |
| `\t` | Tab | `"Col1\tCol2"` | Inserts a horizontal tab | |
| `\\` | Literal Backslash | `"Written like \"\\\\n\"."` | Collapses into a single `\` | |

```javascript
// Example of combining multiple escape characters in a single string:
console.log("A newline character is written like \"\\n\".");
// Output: A newline character is written like "\n".
```

---

## 3. The Binary Representation of Strings (Unicode)
Like [[Numbers and Arithmetic]], strings must be modeled as a series of bits to exist inside the computer's memory.

```mermaid
graph LR
    A["'A'"] --> B["Unicode (U+0041)<br/>Decimal: 65"]
    B --> C["0000000001000001<br/>(16-bit Binary)"]
```

*   **Unicode Mapping**: [[JavaScript]] models strings using the **Unicode** standard. Unicode assigns a unique number to virtually every character you would ever need across global languages (including Arabic, Greek, Japanese, Armenian, etc.).
*   **16-Bit String Elements**: [[JavaScript]] allocates **16 bits per string element**, allowing it to natively describe up to $2^{16}$ (65,536) unique characters.
*   **The Emoji Complication**: The Unicode standard has grown to define more than twice the amount of characters that 16 bits can represent. Consequently, some complex characters (such as many emojis) require **two character positions** (32 bits total) in [[JavaScript]] strings.

---

## 4. String Operations

### Forbidden Math
Unlike [[Numbers and Arithmetic]], strings **cannot** be divided, multiplied, or subtracted. Trying to run these operations will result in errors or evaluate to `NaN`.

### Concatenation
The `+` operator has a special behavior when applied to strings. Instead of mathematical addition, it performs **concatenation**, gluing strings together sequentially.

```javascript
"con" + "cat" + "e" + "nate" // Evaluates to "concatenate"
```

### String Methods
Strings have associated helper functions, known as **methods**, which allow you to perform advanced transformations. *(Note: These are explored in detail in future lessons).*

---

## 5. Template Literals (Backtick Strings)
Strings written with backticks (`` ` ``) are called **template literals** and have two distinct capabilities that standard quotes lack.

### I. Native Multi-line Strings
With single or double quotes, you must explicitly use `\n` to start a new line. Template literals can span across multiple lines of code naturally, preserving the newlines exactly as they are written.

```javascript
let multiLine = `This is line one
This is line two`;
```

### II. String Interpolation
Template literals can embed active [[JavaScript]] expressions directly inside the text using the `${}` syntax. 
*   When [[JavaScript]] encounters `${expression}`, it computes the expression.
*   It converts the result into a string.
*   It slots that string value directly into that exact position.

```javascript
console.log(`half of 100 is ${100 / 2}`);
// Output: "half of 100 is 50"
```
