# Practical 7: Encoder, Decoder, Multiplexer & Demultiplexer

> **Block & logic diagrams:** See pages 4–15 of [`module-2/csd-module-2-practicals-6-to-10.pdf`](../../module-2/csd-module-2-practicals-6-to-10.pdf).

## Aim
- (a) Design and implement **Encoders** (`4:2`) and **Decoders** (`2:4`)
- (b) Design and implement **Multiplexers** (`4:1`, `8:1`) and **Demultiplexers** (`1:4`, `1:8`)

---

## 7(a) Encoder & Decoder

### 4:2 Encoder
- **Equations:** `A1 = Y3 + Y2`, `A0 = Y3 + Y1`

| Y3 | Y2 | Y1 | Y0 | A1 | A0 |
| :-: | :-: | :-: | :-: | :-: | :-: |
| 0 | 0 | 0 | 1 | 0 | 0 |
| 0 | 0 | 1 | 0 | 0 | 1 |
| 0 | 1 | 0 | 0 | 1 | 0 |
| 1 | 0 | 0 | 0 | 1 | 1 |

### 2:4 Binary Decoder
- **Equations:** `Q0 = A'B'`, `Q1 = A'B`, `Q2 = AB'`, `Q3 = AB`

| A | B | Q0 | Q1 | Q2 | Q3 |
| :-: | :-: | :-: | :-: | :-: | :-: |
| 0 | 0 | 1 | 0 | 0 | 0 |
| 0 | 1 | 0 | 1 | 0 | 0 |
| 1 | 0 | 0 | 0 | 1 | 0 |
| 1 | 1 | 0 | 0 | 0 | 1 |

### Encoder vs Decoder
| Encoder | Decoder |
| :--- | :--- |
| Converts multiple inputs into binary code | Converts binary code into multiple outputs |
| More input lines than output lines | Fewer input lines than output lines |
| Example: 4 inputs → 2 outputs | Example: 2 inputs → 4 outputs |
| Used for coding information | Used for decoding information |
| Application example: Keyboard | Application example: Memory selection |

---

## 7(b) Multiplexer (Data Selector)

### 4:1 MUX
| S1 | S0 | Y |
| :-: | :-: | :-: |
| 0 | 0 | D0 |
| 0 | 1 | D1 |
| 1 | 0 | D2 |
| 1 | 1 | D3 |

### 8:1 MUX
| S2 | S1 | S0 | Y |
| :-: | :-: | :-: | :-: |
| 0 | 0 | 0 | D0 |
| 0 | 0 | 1 | D1 |
| 0 | 1 | 0 | D2 |
| 0 | 1 | 1 | D3 |
| 1 | 0 | 0 | D4 |
| 1 | 0 | 1 | D5 |
| 1 | 1 | 0 | D6 |
| 1 | 1 | 1 | D7 |

---

## Demultiplexer (Data Distributor)

### 1:4 DEMUX
| Din | S1 | S0 | Y3 | Y2 | Y1 | Y0 |
| :-: | :-: | :-: | :-: | :-: | :-: | :-: |
| 1 | 0 | 0 | 0 | 0 | 0 | **1** |
| 1 | 0 | 1 | 0 | 0 | **1** | 0 |
| 1 | 1 | 0 | 0 | **1** | 0 | 0 |
| 1 | 1 | 1 | **1** | 0 | 0 | 0 |

### 1:8 DEMUX
| Din | S2 | S1 | S0 | Y7 | Y6 | Y5 | Y4 | Y3 | Y2 | Y1 | Y0 |
| :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
| 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | **1** |
| 1 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | **1** | 0 |
| 1 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | **1** | 0 | 0 |
| 1 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | **1** | 0 | 0 | 0 |
| 1 | 1 | 0 | 0 | 0 | 0 | 0 | **1** | 0 | 0 | 0 | 0 |
| 1 | 1 | 0 | 1 | 0 | 0 | **1** | 0 | 0 | 0 | 0 | 0 |
| 1 | 1 | 1 | 0 | 0 | **1** | 0 | 0 | 0 | 0 | 0 | 0 |
| 1 | 1 | 1 | 1 | **1** | 0 | 0 | 0 | 0 | 0 | 0 | 0 |

## Logisim Simulation File
- **File:** [`practical-07-mux-demux-enc-dec.circ`](practical-07-mux-demux-enc-dec.circ) (Logisim 2.7.1)
- **Subcircuits:** `encoder_4to2`, `decoder_2to4`, `mux_4to1`, `mux_8to1`, `demux_1to4`, `demux_1to8`.
