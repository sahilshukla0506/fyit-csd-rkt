# Practical 3: K-Maps & Combinational Circuits

> **K-map diagrams & truth tables:** See pages 11–21 of [`module-1/csd-practicals-1-2-3.pdf`](../../module-1/csd-practicals-1-2-3.pdf).

## Aim
To design and implement combinational circuits based on the given problem and minimize them using **Karnaugh maps (K-maps)**.

## Overview
Developed by **Maurice Karnaugh (1953)**, a K-map is a pictorial method for minimizing Boolean expressions without algebraic manipulation. An **n-variable K-map** has `2ⁿ` cells:
- **2-variable K-map:** 4 squares
- **3-variable K-map:** 8 squares
- **4-variable K-map:** 16 squares

### Grouping Rules
- **Pair:** Group of **2** adjacent `1`s or `0`s (eliminates **1** variable)
- **Quad:** Group of **4** adjacent `1`s or `0`s (eliminates **2** variables)
- **Octet:** Group of **8** adjacent `1`s or `0`s (eliminates **3** variables)

## SOP Plotting Exercises
- **Q1 (3-variable):** `Y = A'B'C' + A'B'C + AB'C' + ABC' + ABC` (minterms `0, 1, 4, 6, 7`)
- **Q2 (4-variable):** `Y = A'B'C'D' + A'B'CD + A'BCD' + ABC'D'` (minterms `0, 3, 6, 12`)

## Simplification Summary

| Group Type | Problem | Minterms / Expression | Simplified Result | Eliminated |
| :--- | :--- | :--- | :--- | :--- |
| **Pair** | Q1 (a) | `A'BC + A'BC'` | `Y = A'B` | `C` |
| **Pair** | Q1 (b) | `A'B'C + AB'C` | `Y = B'C` | `A` |
| **Pair** | Q1 (c) | `AB'C' + ABC'` (wrap-around) | `Y = AC'` | `B` |
| **Quad** | Q2 (a) | `AB'C'D' + AB'C'D + AB'CD + AB'CD'` | `Y = AB'` | `C, D` |
| **Quad** | Q2 (b) | `A'B'C'D + A'BC'D + ABC'D + AB'C'D` | `Y = C'D` | `A, B` |
| **Quad** | Q2 (c) | `A'BC'D' + ABC'D' + A'BC'D + ABC'D` | `Y = BC'` | `A, D` |
| **Quad** | Q2 (d) | `A'B'C'D + A'B'CD + AB'C'D + AB'CD` (wrap-around) | `Y = B'D` | `A, C` |
| **Octet** | Q3 | All 8 cells where `A = 0` (`A'B'` and `A'B` rows) | `Y = A'` | `B, C, D` |

## Cedar Logic Simulator Implementation
1. Place `On/Off Toggle Switches` for the input variables (`A`, `B`, `C`, and `D` for 4-variable problems).
2. For each K-map simplification problem, build **both**:
   - The original SOP expression (using `NOT`, `AND`, `OR` gates) → LED 1.
   - The minimized expression from the table above → LED 2.
3. Test all input combinations (`8` rows for 3-variable, `16` rows for 4-variable) and confirm LED 1 and LED 2 always match.
