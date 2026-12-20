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

## Logisim Simulation File
- **File:** [`practical-04-code-converters.circ`](practical-04-code-converters.circ) (Logisim 2.7.1)
- **Subcircuits:** `binary_to_gray` (4-bit) and `gray_to_binary` (4-bit).
