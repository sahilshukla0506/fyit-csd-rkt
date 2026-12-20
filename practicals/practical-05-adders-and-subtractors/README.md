# Practical 5: Adder and Subtractor Arithmetic Circuits

> **Block & circuit diagrams:** See pages 5–12 of [`module-1/csd-practicals-4-and-5.pdf`](../../module-1/csd-practicals-4-and-5.pdf).

## Aim
To design and implement:
- (a) Half Adder
- (b) Full Adder
- (c) Half Subtractor
- (d) Full Subtractor

---

## (a) Half Adder
Adds two single-bit binary numbers (`A`, `B`).
- **Sum:** `S = AB' + A'B = A ⊕ B`
- **Carry:** `C = A · B`

| A | B | Sum | Carry |
| :-: | :-: | :-: | :-: |
| 0 | 0 | 0 | 0 |
| 0 | 1 | 1 | 0 |
| 1 | 0 | 1 | 0 |
| 1 | 1 | 0 | 1 |

---

## (b) Full Adder
Adds three 1-bit binary numbers (`A`, `B`, `Cin`).
- **Sum:** `S = A'B'C + A'BC' + AB'C' + ABC = A ⊕ B ⊕ C`
- **Carry:** `C = AB + AC + BC`

| A | B | Cin | Sum | Carry |
| :-: | :-: | :-: | :-: | :-: |
| 0 | 0 | 0 | 0 | 0 |
| 0 | 0 | 1 | 1 | 0 |
| 0 | 1 | 0 | 1 | 0 |
| 0 | 1 | 1 | 0 | 1 |
| 1 | 0 | 0 | 1 | 0 |
| 1 | 0 | 1 | 0 | 1 |
| 1 | 1 | 0 | 0 | 1 |
| 1 | 1 | 1 | 1 | 1 |

---

## (c) Half Subtractor
Subtracts two single-bit binary numbers (`A - B`).
- **Difference:** `d = A'B + AB' = A ⊕ B`
- **Borrow:** `b = A'B`

| A | B | Diff | Borrow |
| :-: | :-: | :-: | :-: |
| 0 | 0 | 0 | 0 |
| 0 | 1 | 1 | 1 |
| 1 | 0 | 1 | 0 |
| 1 | 1 | 0 | 0 |

---

## (d) Full Subtractor
Subtracts three 1-bit values (`A` minuend, `B` subtrahend, `Bin` borrow-in).
- **Difference:** `d = A'B'b + AB'b' + A'Bb' + ABb = A ⊕ B ⊕ b`
- **Borrow out:** `Bout = A'b + A'B + Bb`

| A | B | Bin | Diff | Borrow |
| :-: | :-: | :-: | :-: | :-: |
| 0 | 0 | 0 | 0 | 0 |
| 0 | 0 | 1 | 1 | 1 |
| 0 | 1 | 0 | 1 | 1 |
| 0 | 1 | 1 | 0 | 1 |
| 1 | 0 | 0 | 1 | 0 |
| 1 | 0 | 1 | 0 | 0 |
| 1 | 1 | 0 | 0 | 0 |
| 1 | 1 | 1 | 1 | 1 |

## Logisim Simulation File
- **File:** [`practical-05-adders-subtractors.circ`](practical-05-adders-subtractors.circ) (Logisim 2.7.1)
- **Subcircuits:** `half_adder`, `full_adder`, `half_subtractor`, `full_subtractor`.
- *Full Adder & Full Subtractor chain two 2-input `XOR` gates so odd parity works identically across Logisim 2.7.1 and Logisim-evolution.*
