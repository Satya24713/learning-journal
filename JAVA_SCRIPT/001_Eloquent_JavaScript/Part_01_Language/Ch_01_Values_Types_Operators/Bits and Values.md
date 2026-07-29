

In the computer's world, there is only data. To understand how [[JavaScript]] manipulates data, we must look below the surface at how information is represented and managed in physical hardware.

---

## 1. The Sea of Bits
At the lowest hardware level, all discrete information is reduced to a sequence of zeros and ones, known as **bits** (binary digits). 

A "bit" is simply any physical medium or signal that can exist in one of two distinct states. Inside a modern machine, bits take various physical forms:
*   **Volatile Working Memory (RAM)**: High or low electrical charges.
*   **Network Transmission**: Strong or weak signals.
*   **Optical Storage (CDs/DVDs)**: Shiny or dull spots on the surface.

### Volatile vs. Nonvolatile Storage
*   **Volatile Data Storage (Working Memory/RAM)**: Holds the active bits that the program currently manipulates. A typical modern computer has more than **100 billion bits** of volatile memory.
*   **Nonvolatile Storage (Hard Drives/SSDs)**: Stores data permanently even when the machine is powered off. It holds several orders of magnitude more bits than volatile memory.

---

## 2. Binary Representation (Base-2)
To store information like numbers, text, or instructions, bits are structured using the binary system. This works similarly to our decimal system (Base-10), but instead of ten digits (0–9), it uses only two (0 and 1). 

The position (weight) of each binary digit increases by a **factor of 2** from right to left.

### Example: Representing the Number 13
To represent the decimal number `13` in an 8-bit byte, we use the binary pattern `00001101`. Here is the mathematical breakdown of its weights:

| Bit Position | 8 (MSB) | 7 | 6 | 5 | 4 | 3 | 2 | 1 (LSB) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Weight** | $128$ | $64$ | $32$ | $16$ | $8$ | $4$ | $2$ | $1$ |
| **Bit Value** | `0` | `0` | `0` | `0` | `1` | `1` | `0` | `1` |
| **Calculation** | $0$ | $0$ | $0$ | $0$ | $8$ | $4$ | $0$ | $1$ |

$$\text{Total: } 8 + 4 + 1 = 13$$

---

## 3. What is a Value?
Working directly with billions of individual bits is impossible for humans. To make development manageable, we partition this sea of bits into structured chunks that represent distinct pieces of information.

In [[JavaScript]], these chunks of bits are called **values**.

### The Role of Types
Although all values are made of bits, they play completely different roles. Every value is assigned a **type** that dictates what kind of data it is and what operations can be performed on it.
*   Some values represent numbers (for math).
*   Some values represent pieces of text (strings).
*   Some values represent behaviors (functions).

---

## 4. Value Lifecycle & Memory Management
In [[JavaScript]], you do not need to manually allocate memory, gather materials, or pay for values. 

```mermaid
flowchart TD

subgraph Creation
A["Variable Accessed"]
B["Memory Allocated"]
end

subgraph Lifetime
C["Value Exists During Execution"]
end

subgraph Cleanup
D["Reference Lost"]
E["Garbage Collector Reclaims Memory"]
F["Bits Reused"]
end

A --> B --> C --> D --> E --> F
```

1.  **Creation**: You simply invoke a value by typing its name or literal representation (e.g., `13`, `"hello"`). The environment automatically provisions the necessary bits in memory.
2.  **Storage**: Every active value occupies a physical footprint in memory. If you attempt to hold a massive quantity of values in memory simultaneously, you risk running out of system memory.
3.  **Destruction (Garbage Collection)**: As soon as your program stops using a value (no references point to it), the value dissipates. [[JavaScript]] automatically reclaims those bits and recycles them as building materials for the next generation of values.
