# Practical 1: Study of Logic Gates, Their ICs and Universal Gates

> **Circuit diagrams & symbols:** See pages 2–4 of [`module-1/csd-practicals-1-2-3.pdf`](../../module-1/csd-practicals-1-2-3.pdf).

## Aim
To study logic gates, their standard 74xx IC numbers, and universal gates.

## Summary of Logic Gates

| Gate | Category | IC No. | Boolean Expression | Rule |
| :--- | :--- | :---: | :--- | :--- |
| **AND** | Basic | `7408` | `Y = A · B` | Output is `1` only when all inputs are `1` |
| **OR** | Basic | `7432` | `Y = A + B` | Output is `1` when any one or all inputs are `1` |
| **NOT** (Inverter) | Basic | `7404` | `Y = A'` | Output is the opposite of the input |
| **NAND** | Universal | `7400` | `Y = (A · B)'` | Combination of AND + NOT |
| **NOR** | Universal | `7402` | `Y = (A + B)'` | Combination of OR + NOT |
| **EX-OR** | Other | `7486` | `Y = A ⊕ B` | Output is `1` only when inputs are different |
| **EX-NOR** | Other | `74266` | `Y = (A ⊕ B)'` | Output is `1` only when inputs are the same |

## Truth Tables

### NOT Gate (`7404`)
| A | Y |
| :-: | :-: |
| 0 | 1 |
| 1 | 0 |

### 2-Input Gates
| A | B | AND (`7408`) | OR (`7432`) | NAND (`7400`) | NOR (`7402`) | EX-OR (`7486`) | EX-NOR (`74266`) |
| :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
| 0 | 0 | 0 | 0 | 1 | 1 | 0 | 1 |
| 0 | 1 | 0 | 1 | 1 | 0 | 1 | 0 |
| 1 | 0 | 0 | 1 | 1 | 0 | 1 | 0 |
| 1 | 1 | 1 | 1 | 0 | 0 | 0 | 1 |

## Applications of Logic Gates
- **Digital Displays:** Seven-segment displays in clocks, calculators, and meters
- **Digital Signal Processing:** Filtering, modulation, and demodulation
- **Communication Systems:** Encoding and decoding data in communication protocols

## Cedar Logic Simulator Implementation
1. Open **Cedar Logic Simulator** and create a new circuit (`.cdl`).
2. From **Input and Output**, place **On/Off Toggle Switches** for inputs (`A`, `B`) and an **LED** for output (`Y`).
3. From **Basic Gates**, place each gate one by one: `AND`, `OR`, `NOT` (Inverter), `NAND`, `NOR`, `XOR`, and `XNOR`.
4. Wire inputs → gate → LED (click and drag between pins).
5. Toggle `A` and `B` through `00`, `01`, `10`, `11` and verify the LED matches every truth table above.
