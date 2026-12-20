# Practical 9: Study of Counter ICs & Designing Mod-N Counters

> **Circuit & timing diagrams:** See pages 20–22 of [`module-2/csd-module-2-practicals-6-to-10.pdf`](../../module-2/csd-module-2-practicals-6-to-10.pdf).

## Aim
To design and implement a **Mod-N Counter** (example: **Mod-10 / Decade Counter**).

## Step 1: Number of Flip-Flops
Use the inequality `N ≤ 2ⁿ`:
- For **Mod-10** (`N = 10`):
  - `n = 3`: `10 ≤ 8` ❌ (false)
  - `n = 4`: `10 ≤ 16` ✅ (true)
- Therefore, **4 T Flip-Flops** are required.

## T Flip-Flop Excitation
| CLK | T | Q(n+1) |
| :-: | :-: | :-: |
| ↑ | 0 | `Qn` |
| ↑ | 1 | `Qn'` |

## Mod-10 Counter Equations (Negative-Edge Triggered)
- Initial state: `Q3 Q2 Q1 Q0 = 0 0 0 0`
- `T0 = 1` (`Q0` toggles on every falling clock edge)
- `T1 = Q3' · Q0`
- `T2 = Q1 · Q0`
- `T3 = Q3 · Q0 + Q2 · Q1 · Q0`
- Output is read as `Q3 (MSB) Q2 Q1 Q0 (LSB)`
- After the **10th falling edge**, all flip-flops reset back to **`0 0 0 0`**.

## Count Sequence
| Clock Pulse | Q3 | Q2 | Q1 | Q0 | Decimal |
| :-: | :-: | :-: | :-: | :-: | :-: |
| Initial | 0 | 0 | 0 | 0 | 0 |
| 1 | 0 | 0 | 0 | 1 | 1 |
| 2 | 0 | 0 | 1 | 0 | 2 |
| 3 | 0 | 0 | 1 | 1 | 3 |
| 4 | 0 | 1 | 0 | 0 | 4 |
| 5 | 0 | 1 | 0 | 1 | 5 |
| 6 | 0 | 1 | 1 | 0 | 6 |
| 7 | 0 | 1 | 1 | 1 | 7 |
| 8 | 1 | 0 | 0 | 0 | 8 |
| 9 | 1 | 0 | 0 | 1 | 9 |
| 10 | 0 | 0 | 0 | 0 | 0 (reset) |

## Cedar Logic Simulator Implementation
1. From **Flip Flops**, place 4 `T Flip-Flops` (or `JK Flip-Flops` with `J = K` tied together) labeled `Q0` (LSB) to `Q3` (MSB).
2. Connect a common **Clock** source from **Input and Output** (or a manual toggle switch to step one pulse at a time).
3. Wire the excitation logic from **Basic Gates**:
   - `T0 = 1` (tie to constant logic `1` / high switch)
   - `T1 = Q3' · Q0` (`AND` gate)
   - `T2 = Q1 · Q0` (`AND` gate)
   - `T3 = Q3 · Q0 + Q2 · Q1 · Q0` (`AND` + `OR` gates)
4. Connect `LED`s (or a **4-bit LED / Hex display**) to `Q3 Q2 Q1 Q0`.
5. Pulse the clock 10 times and verify the sequence cycles cleanly `0000` → `1001` → `0000`.
