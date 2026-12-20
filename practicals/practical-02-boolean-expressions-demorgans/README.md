# Practical 2: Boolean Expressions & De Morgan's Laws

> **Circuit diagrams:** See pages 5–10 of [`module-1/csd-practicals-1-2-3.pdf`](../../module-1/csd-practicals-1-2-3.pdf).

## Aim
1. To verify **De Morgan's Laws**
2. To implement the given Boolean expressions using the **minimum number of gates**

---

## (a) Verification of De Morgan's Laws

- **First Theorem:** `(A + B)' = A' · B'`
- **Second Theorem:** `(A · B)' = A' + B'`

### Truth Table — First Theorem: `(A + B)' = A' · B'`
| A | B | A' | B' | A + B | (A + B)' | A' · B' |
| :-: | :-: | :-: | :-: | :-: | :-: | :-: |
| 0 | 0 | 1 | 1 | 0 | **1** | **1** |
| 0 | 1 | 1 | 0 | 1 | **0** | **0** |
| 1 | 0 | 0 | 1 | 1 | **0** | **0** |
| 1 | 1 | 0 | 0 | 1 | **0** | **0** |

### Truth Table — Second Theorem: `(A · B)' = A' + B'`
| A | B | A' | B' | (A · B)' | A' + B' |
| :-: | :-: | :-: | :-: | :-: | :-: |
| 0 | 0 | 1 | 1 | **1** | **1** |
| 0 | 1 | 1 | 0 | **1** | **1** |
| 1 | 0 | 0 | 1 | **1** | **1** |
| 1 | 1 | 0 | 0 | **0** | **0** |

**Result:** De Morgan's first and second theorems are verified.

---

## (b) Laws of Boolean Algebra

| Law | AND Form | OR Form |
| :--- | :--- | :--- |
| Identity | `1 · A = A` | `0 + A = A` |
| Null | `0 · A = 0` | `1 + A = 1` |
| Idempotent | `A · A = A` | `A + A = A` |
| Inverse | `A · A' = 0` | `A + A' = 1` |
| Commutative | `A · B = B · A` | `A + B = B + A` |
| Associative | `(AB)C = A(BC)` | `(A + B) + C = A + (B + C)` |
| Distributive | `A + BC = (A + B)(A + C)` | `A(B + C) = AB + AC` |
| Absorption | `A(A + B) = A` | `A + AB = A` |
| De Morgan's | `(AB)' = A' + B'` | `(A + B)' = A'B'` |

## Simplified Expressions (i – vii)

1. **`(A + B)(A + C)`**
   `= AA + AC + AB + BC = A + AC + AB + BC = A(1 + C) + AB + BC = A + AB + BC = A(1 + B) + BC`
   **`= A + BC`**

2. **`(A + C)(AD + AD') + AC + C`**
   `= A(AD + AD') + C(AD + AD') + AC + C = AD + AD' + AC(D + D') + C(A + 1) = A(D + D') + AC + C = A + AC + C = A(C + 1) + C`
   **`= A + C`**

3. **`A'B + BC' + BC + AB'C'`**
   `= A'B + B(C' + C) + AB'C' = A'B + B + AB'C' = B(A' + 1) + AB'C'`
   **`= B + AB'C'`**

4. **`(A + B'C)(A' + A'B + BC + B'C')`**
   `= AA' + AA'B + ABC + AB'C' + B'CA' + B'CA'B + B'CBC + B'CB'C' = 0 + 0 + ABC + AB'C' + A'B'C + 0 + 0 + 0`
   **`= ABC + AB'C' + A'B'C`**

5. **`A'BC + AB'C' + A'B'C' + AB'C + ABC`**
   `= A'BC + B'C'(A + A') + AC(B' + B) = A'BC + B'C' + AC = C(A'B + A) + B'C' = C(A + B) + B'C'`
   **`= AC + BC + B'C'`**

6. **`(A + B)(AAB + ABC)`**
   `= A(AAB + ABC) + B(AAB + ABC) = AAAB + AABC + BAAB + BABC = AB + ABC + AB + BAC = AB(C + 1) + AB(C + 1) = AB + AB`
   **`= AB`**

7. **`(A + B)(A · (B + A))`**
   `= (A + B)(AB + AA) = (A + B)(AB) = AAB + BAB = AB + AB`
   **`= A · B`**

*(Blank circuit diagram boxes are provided on pages 7–10 of the PDF for drawing the minimized gate diagrams.)*

## Cedar Logic Simulator Implementation
1. Build **De Morgan's First Theorem** side-by-side:
   - LHS: `OR` + `NOT` (or `NOR`) connected to an LED.
   - RHS: invert `A` and `B` with `NOT` gates, feed into `AND`, connect to a second LED.
   - Toggle `A`, `B` across `00`–`11` and confirm both LEDs match identically.
2. Repeat for **De Morgan's Second Theorem** (`NAND` vs `A' + B'`).
3. For expressions **(i)–(vii)**, build the minimized gate circuit using `On/Off Toggle Switches`, basic gates, and an `LED`, then verify its output matches the original expression.
