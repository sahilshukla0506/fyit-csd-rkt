# Practical 6: Arithmetic Circuits — 2-bit × 2-bit Binary Multiplier

> **Circuit diagram & handwritten notes:** See pages 1–3 of [`module-2/csd-module-2-practicals-6-to-10.pdf`](../../module-2/csd-module-2-practicals-6-to-10.pdf).

## Aim
To design and implement a **2-bit by 2-bit binary multiplier** using AND, OR, and NOT gates.

- **Inputs:** `A1 A0` (1st 2-bit number) and `B1 B0` (2nd 2-bit number)
- **Outputs:** `C3 C2 C1 C0` (4-bit product)

## Boolean Equations
- `C0 = B0 · A0`
- `C1 = B1 · A1' · A0 + B1 · B0' · A0 + B1' · B0 · A1 + B0 · A1 · A0'`
- `C2 = B1 · B0' · A1 + B1 · A1 · A0'`
- `C3 = B1 · B0 · A1 · A0`

## Test Cases & Output

| Multiplication | A1 | A0 | B1 | B0 | C3 | C2 | C1 | C0 | Result |
| :---: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :---: |
| `0 × 0` | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | `0` |
| `1 × 0` | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | `0` |
| `1 × 1` | 0 | 1 | 0 | 1 | 0 | 0 | 0 | 1 | `1` |
| `2 × 1` | 1 | 0 | 0 | 1 | 0 | 0 | 1 | 0 | `2` |
| `2 × 2` | 1 | 0 | 1 | 0 | 0 | 1 | 0 | 0 | `4` |
| `3 × 1` | 1 | 1 | 0 | 1 | 0 | 0 | 1 | 1 | `3` |
| `3 × 2` | 1 | 1 | 1 | 0 | 0 | 1 | 1 | 0 | `6` |
| `3 × 3` | 1 | 1 | 1 | 1 | 1 | 0 | 0 | 1 | `9` |

## Cedar Logic Simulator Implementation
1. Place 4 `On/Off Toggle Switches` labeled `A1`, `A0`, `B1`, `B0` and 4 `LED`s labeled `C3`, `C2`, `C1`, `C0`.
2. Build the product terms from the Boolean equations above using `AND`, `OR`, and `NOT` gates (from **Basic Gates**).
3. Test all cases in the table (`0×0` through `3×3`, e.g., `A=11`, `B=11` → `C3C2C1C0 = 1001`) and verify the LED output.
