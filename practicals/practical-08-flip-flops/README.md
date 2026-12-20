# Practical 8: Study of Flip-Flops

> **Symbols:** See pages 16–19 of [`module-2/csd-module-2-practicals-6-to-10.pdf`](../../module-2/csd-module-2-practicals-6-to-10.pdf).

## Overview
A **flip-flop** is a basic 1-bit memory element (sequential circuit) whose output depends on both the present input and the previous state. It produces complementary outputs `Q` and `Q'` and updates on a control/clock signal.

---

## 1. S-R Flip-Flop
| S | R | Q | State |
| :-: | :-: | :-: | :--- |
| 0 | 0 | `Q` | No Change |
| 0 | 1 | 0 | Reset |
| 1 | 0 | 1 | Set |
| 1 | 1 | `X` | Invalid |

**Characteristic Table:**
| S | R | Q(t) | Q(t+1) |
| :-: | :-: | :-: | :-: |
| 0 | 0 | 0 | 0 |
| 0 | 0 | 1 | 1 |
| 0 | 1 | 0 | 0 |
| 0 | 1 | 1 | 0 |
| 1 | 0 | 0 | 1 |
| 1 | 0 | 1 | 1 |
| 1 | 1 | 0 | X |
| 1 | 1 | 1 | X |

---

## 2. J-K Flip-Flop
Eliminates the invalid `S=R=1` state of the S-R flip-flop by **toggling** when `J=K=1`.

| J | K | Q | State |
| :-: | :-: | :-: | :--- |
| 0 | 0 | `Q` | No Change |
| 0 | 1 | 0 | Reset |
| 1 | 0 | 1 | Set |
| 1 | 1 | Toggles | Toggle |

**Characteristic Table:**
| J | K | Q(t) | Q(t+1) |
| :-: | :-: | :-: | :-: |
| 0 | 0 | 0 | 0 |
| 0 | 0 | 1 | 1 |
| 0 | 1 | 0 | 0 |
| 0 | 1 | 1 | 0 |
| 1 | 0 | 0 | 1 |
| 1 | 0 | 1 | 1 |
| 1 | 1 | 0 | 1 |
| 1 | 1 | 1 | 0 |

---

## 3. D Flip-Flop
| D | Q |
| :-: | :-: |
| 0 | 0 |
| 1 | 1 |

**Characteristic Table:**
| Q(t) | D | Q(t+1) |
| :-: | :-: | :-: |
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 0 |
| 1 | 1 | 1 |

---

## 4. T Flip-Flop (Toggle)
Obtained by tying `J` and `K` inputs of a J-K flip-flop together.

| T | Q(t) | Q(t+1) |
| :-: | :-: | :-: |
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 0 |

## Applications
- Counters
- Shift registers
- Storage registers

## Cedar Logic Simulator Implementation
1. Open **Flip Flops** in the component palette and place the flip-flop under test (`D Flip-Flop`, `JK Flip-Flop`, `T Flip-Flop`, or build an `SR` latch/flip-flop using `NOR`/`NAND` gates or preset/clear inputs).
2. Connect `On/Off Toggle Switches` to the data inputs (`S`/`R`, `J`/`K`, `D`, or `T`) and a **Clock** / pulse toggle to `CLK`.
3. Connect `LED`s to `Q` and `Q'`.
4. Toggle the inputs and pulse `CLK` to observe hold, set, reset, and toggle behavior against the characteristic tables above.
