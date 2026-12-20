# Combinational and Sequential Design (CSD) — FYIT Sem I (RKT College)

Practical-only **Vocational Skill Course (VSC)** under **NEP** for **F.Y. B.Sc. IT — Semester I** at **RKT College**.

> **Simulator Required:** All practicals (1–10) must be performed in **Cedar Logic Simulator** (`.cdl`).
>
> *(Some reference screenshots in the source PDFs and the supplementary `7_Seg_Driver.circ` file in Practical 10 were created in Logisim — recreate the equivalent circuits in Cedar Logic Simulator using the component guides inside each practical's `README.md`.)*

---

## Module PDFs (Diagrams & Printable Reference)

| Module | Practicals | File |
| :--- | :--- | :--- |
| Module 1 | Practicals 1, 2 & 3 | [csd-practicals-1-2-3.pdf](module-1/csd-practicals-1-2-3.pdf) (1.28 MB) |
| Module 1 | Practicals 4 & 5 | [csd-practicals-4-and-5.pdf](module-1/csd-practicals-4-and-5.pdf) (0.39 MB) |
| Module 2 | Practicals 6 – 10 | [csd-module-2-practicals-6-to-10.pdf](module-2/csd-module-2-practicals-6-to-10.pdf) (1.01 MB) |

---

## Practicals (Individual READMEs + Truth Tables + Circuit Files)

### Module 1

| # | Practical | Key Topics | Folder |
| :---: | :--- | :--- | :--- |
| 1 | Study of Logic Gates, ICs & Universal Gates | AND, OR, NOT, NAND, NOR, EX-OR, EX-NOR, IC 74xx | [practical-01-logic-gates-and-ics](practicals/practical-01-logic-gates-and-ics/) |
| 2 | Boolean Expressions & De Morgan's Laws | De Morgan's theorems, Boolean algebra laws, 7 simplifications | [practical-02-boolean-expressions-demorgans](practicals/practical-02-boolean-expressions-demorgans/) |
| 3 | K-Maps & Combinational Circuits | 2-, 3-, 4-variable K-maps, SOP plotting, pairs, quads, octets | [practical-03-kmaps-combinational-circuits](practicals/practical-03-kmaps-combinational-circuits/) |
| 4 | Code Converters | 4-bit Binary-to-Gray and Gray-to-Binary converters | [practical-04-code-converters](practicals/practical-04-code-converters/) |
| 5 | Adder & Subtractor Arithmetic Circuits | Half Adder, Full Adder, Half Subtractor, Full Subtractor | [practical-05-adders-and-subtractors](practicals/practical-05-adders-and-subtractors/) |

### Module 2

| # | Practical | Key Topics | Folder |
| :---: | :--- | :--- | :--- |
| 6 | Arithmetic Circuits (2-bit × 2-bit Multiplier) | Boolean equations (`C0`–`C3`), test cases | [practical-06-binary-multiplier](practicals/practical-06-binary-multiplier/) |
| 7 | Encoders, Decoders, MUX & DEMUX | 4:2 Encoder, 2:4 Decoder, 4:1 & 8:1 MUX, 1:4 & 1:8 DEMUX | [practical-07-encoder-decoder-mux-demux](practicals/practical-07-encoder-decoder-mux-demux/) |
| 8 | Study of Flip-Flops | S-R, J-K, D, T flip-flops (truth & characteristic tables) | [practical-08-flip-flops](practicals/practical-08-flip-flops/) |
| 9 | Counter ICs & Mod-N Counters | Mod-10 (decade) counter using 4 T flip-flops & timing diagram | [practical-09-mod-n-counters](practicals/practical-09-mod-n-counters/) |
| 10 | Shift Registers & 7-Segment Display | SISO, SIPO, PISO, PIPO + `7_Seg_Driver.circ` & `truth-table.xlsx` | [practical-10-shift-registers-7-segment](practicals/practical-10-shift-registers-7-segment/) |

---

## Notes
- Circuit diagrams are available inside the corresponding Module 1 and Module 2 PDFs linked from each practical's `README.md`.
- **All practicals (1–10)** should be built and verified in **Cedar Logic Simulator** (save each circuit as a `.cdl` file).
- **Practical 10(b)** also includes [`truth-table.xlsx`](practicals/practical-10-shift-registers-7-segment/truth-table.xlsx) and a supplementary Logisim reference file [`7_Seg_Driver.circ`](practicals/practical-10-shift-registers-7-segment/7_Seg_Driver.circ) (`.circ` is for Logisim, not Cedar Logic).
