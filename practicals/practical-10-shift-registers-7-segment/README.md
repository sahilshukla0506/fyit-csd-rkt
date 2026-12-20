# Practical 10: Shift Registers & 7-Segment Display

> **Circuit diagrams & handwritten tables:** See pages 23–27 of [`module-2/csd-module-2-practicals-6-to-10.pdf`](../../module-2/csd-module-2-practicals-6-to-10.pdf).

## Files in This Practical

| File | Description |
| :--- | :--- |
| [`7_Seg_Driver.circ`](7_Seg_Driver.circ) | Logisim circuit file for the 7-Segment Display Driver (open with Logisim / Logisim-evolution) |
| [`truth-table.xlsx`](truth-table.xlsx) | 7-Segment Display truth table spreadsheet (from `Truth Table.xlsx`) |

---

## 10(a) Design of Shift Registers (using D Flip-Flops)

A **shift register** is a group of flip-flops connected together to store and move binary data on each clock pulse.

### Uses
- Temporary data storage
- Data transfer between circuits
- Serial-to-parallel and parallel-to-serial conversion
- Data delay in digital circuits

### Types & Clock Pulse Formula (for `n` bits)

| Type | Full Name | Writing Pulses | Reading Pulses | Total Clocks |
| :--- | :--- | :---: | :---: | :---: |
| **SISO** | Serial In Serial Out | `n` | `n - 1` | `2n - 1` |
| **SIPO** | Serial In Parallel Out | `n` | `0` | `n` |
| **PISO** | Parallel In Serial Out | `1` | `n - 1` | `n` |
| **PIPO** | Parallel In Parallel Out | `1` | `0` | `1` |

### 3-bit Example (Input: `101`, `n = 3`)

- **SISO** (`Total clocks = 3 + 3 - 1 = 5`):
  | Clock | Q2 | Q1 | Q0 |
  | :-: | :-: | :-: | :-: |
  | 1 | 1 | 0 | 0 |
  | 2 | 0 | 1 | 0 |
  | 3 | 1 | 0 | 1 |
  | 4 | 0 | 1 | 0 |
  | 5 | 0 | 0 | 1 |

- **SIPO** (`Total clocks = n = 3`):
  | Clock | Q2 | Q1 | Q0 |
  | :-: | :-: | :-: | :-: |
  | 1 | 1 | 0 | 0 |
  | 2 | 0 | 1 | 0 |
  | 3 | 1 | 0 | 1 |

- **PIPO** (`Total clocks = 1`): Loads and outputs all 3 bits simultaneously in 1 clock pulse.

---

## 10(b) 7-Segment Display Driver (Common Cathode, Hex `0`–`F`)

Open [`7_Seg_Driver.circ`](7_Seg_Driver.circ) in **Logisim** to simulate all 16 hexadecimal digits.

| Digit | A | B | C | D | a | b | c | d | e | f | g |
| :---: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
| **0** | 0 | 0 | 0 | 0 | 1 | 1 | 1 | 1 | 1 | 1 | 0 |
| **1** | 0 | 0 | 0 | 1 | 0 | 1 | 1 | 0 | 0 | 0 | 0 |
| **2** | 0 | 0 | 1 | 0 | 1 | 1 | 0 | 1 | 1 | 0 | 1 |
| **3** | 0 | 0 | 1 | 1 | 1 | 1 | 1 | 1 | 0 | 0 | 1 |
| **4** | 0 | 1 | 0 | 0 | 0 | 1 | 1 | 0 | 0 | 1 | 1 |
| **5** | 0 | 1 | 0 | 1 | 1 | 0 | 1 | 1 | 0 | 1 | 1 |
| **6** | 0 | 1 | 1 | 0 | 1 | 0 | 1 | 1 | 1 | 1 | 1 |
| **7** | 0 | 1 | 1 | 1 | 1 | 1 | 1 | 0 | 0 | 0 | 0 |
| **8** | 1 | 0 | 0 | 0 | 1 | 1 | 1 | 1 | 1 | 1 | 1 |
| **9** | 1 | 0 | 0 | 1 | 1 | 1 | 1 | 1 | 0 | 1 | 1 |
| **A** | 1 | 0 | 1 | 0 | 1 | 1 | 1 | 0 | 1 | 1 | 1 |
| **b** | 1 | 0 | 1 | 1 | 0 | 0 | 1 | 1 | 1 | 1 | 1 |
| **C** | 1 | 1 | 0 | 0 | 1 | 0 | 0 | 1 | 1 | 1 | 0 |
| **d** | 1 | 1 | 0 | 1 | 0 | 1 | 1 | 1 | 1 | 0 | 1 |
| **E** | 1 | 1 | 1 | 0 | 1 | 0 | 0 | 1 | 1 | 1 | 1 |
| **F** | 1 | 1 | 1 | 1 | 1 | 0 | 0 | 0 | 1 | 1 | 1 |
