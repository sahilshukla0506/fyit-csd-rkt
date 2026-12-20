# Practical 4: Code Converters (Binary ↔ Gray)

> **Circuit diagrams:** See pages 1–4 of [`module-1/csd-practicals-4-and-5.pdf`](../../module-1/csd-practicals-4-and-5.pdf).

## Aim
1. To design and implement a **4-bit Binary-to-Gray** code converter
2. To design and implement a **4-bit Gray-to-Binary** code converter

**Gray Code:** A binary code where consecutive numbers differ by only **one bit** (widely used in ADCs and rotary encoders to avoid spurious outputs).

---

## (a) 4-bit Binary-to-Gray Code Converter

**Inputs:** `B3 B2 B1 B0` &nbsp;|&nbsp; **Outputs:** `G3 G2 G1 G0`

### Logic Equations
- `G3 = B3`
- `G2 = B3 ⊕ B2`
- `G1 = B2 ⊕ B1`
- `G0 = B1 ⊕ B0`

### Truth Table
| Dec | B3 | B2 | B1 | B0 | G3 | G2 | G1 | G0 | Gray Dec |
| :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
| 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 1 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 1 | 1 |
| 2 | 0 | 0 | 1 | 0 | 0 | 0 | 1 | 1 | 3 |
| 3 | 0 | 0 | 1 | 1 | 0 | 0 | 1 | 0 | 2 |
| 4 | 0 | 1 | 0 | 0 | 0 | 1 | 1 | 0 | 6 |
| 5 | 0 | 1 | 0 | 1 | 0 | 1 | 1 | 1 | 7 |
| 6 | 0 | 1 | 1 | 0 | 0 | 1 | 0 | 1 | 5 |
| 7 | 0 | 1 | 1 | 1 | 0 | 1 | 0 | 0 | 4 |
| 8 | 1 | 0 | 0 | 0 | 1 | 1 | 0 | 0 | 12 |
| 9 | 1 | 0 | 0 | 1 | 1 | 1 | 0 | 1 | 13 |
| 10 | 1 | 0 | 1 | 0 | 1 | 1 | 1 | 1 | 15 |
| 11 | 1 | 0 | 1 | 1 | 1 | 1 | 1 | 0 | 14 |
| 12 | 1 | 1 | 0 | 0 | 1 | 0 | 1 | 0 | 10 |
| 13 | 1 | 1 | 0 | 1 | 1 | 0 | 1 | 1 | 11 |
| 14 | 1 | 1 | 1 | 0 | 1 | 0 | 0 | 1 | 9 |
| 15 | 1 | 1 | 1 | 1 | 1 | 0 | 0 | 0 | 8 |

---

## (b) 4-bit Gray-to-Binary Code Converter

**Inputs:** `G3 G2 G1 G0` &nbsp;|&nbsp; **Outputs:** `B3 B2 B1 B0`

### Logic Equations
- `B3 = G3`
- `B2 = B3 ⊕ G2`
- `B1 = B2 ⊕ G1`
- `B0 = B1 ⊕ G0`

### Truth Table
| Dec | G3 | G2 | G1 | G0 | B3 | B2 | B1 | B0 |
| :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
| 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 1 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 1 |
| 3 | 0 | 0 | 1 | 1 | 0 | 0 | 1 | 0 |
| 2 | 0 | 0 | 1 | 0 | 0 | 0 | 1 | 1 |
| 6 | 0 | 1 | 1 | 0 | 0 | 1 | 0 | 0 |
| 7 | 0 | 1 | 1 | 1 | 0 | 1 | 0 | 1 |
| 5 | 0 | 1 | 0 | 1 | 0 | 1 | 1 | 0 |
| 4 | 0 | 1 | 0 | 0 | 0 | 1 | 1 | 1 |
| 12 | 1 | 1 | 0 | 0 | 1 | 0 | 0 | 0 |
| 13 | 1 | 1 | 0 | 1 | 1 | 0 | 0 | 1 |
| 15 | 1 | 1 | 1 | 1 | 1 | 0 | 1 | 0 |
| 14 | 1 | 1 | 1 | 0 | 1 | 0 | 1 | 1 |
| 10 | 1 | 0 | 1 | 0 | 1 | 1 | 0 | 0 |
| 11 | 1 | 0 | 1 | 1 | 1 | 1 | 0 | 1 |
| 9 | 1 | 0 | 0 | 1 | 1 | 1 | 1 | 0 |
| 8 | 1 | 0 | 0 | 0 | 1 | 1 | 1 | 1 |

## Cedar Logic Simulator Implementation
1. **Binary-to-Gray:** Place 4 `On/Off Toggle Switches` (`B3`–`B0`), 3 `XOR` gates, and 4 `LED`s (`G3`–`G0`). Wire `G3 = B3`, `G2 = B3 ⊕ B2`, `G1 = B2 ⊕ B1`, `G0 = B1 ⊕ B0`.
2. **Gray-to-Binary:** Place 4 `On/Off Toggle Switches` (`G3`–`G0`), 3 `XOR` gates, and 4 `LED`s (`B3`–`B0`). Wire `B3 = G3`, `B2 = B3 ⊕ G2`, `B1 = B2 ⊕ G1`, `B0 = B1 ⊕ G0` (note each `XOR` feeds the next).
3. Step through all 16 combinations (`0000`–`1111`) and verify against the truth tables above.
