# 2-Stage Arithmetic Pipeline Using TL-Verilog

### ASSESSMENT - 2
### RISC-V MYTH Workshop
### Student Roll Number: 24EG111A08

---

## 1. Project Overview

This project implements a **2-Stage Arithmetic Pipeline** using TL-Verilog in the Makerchip IDE.

The design performs the arithmetic operation:

\[
Y = (A+B+C)\times D
\]

The input operands are derived from the last five digits of the student roll number, as specified in the assignment.

The design uses a two-stage pipeline to divide the arithmetic computation into separate clock stages, improving the organization of the datapath while accepting new input data every clock cycle.

## 2. Student ID-Based Operand Calculation

**Roll Number:** `24EG111A08`

**Last five digits:** `11108`

The operand values are calculated as follows:

| Operand | Calculation | Decimal | Hexadecimal |
|:---:|:---|---:|:---:|
| A | First two digits | 11 | 0x0B |
| B | Third digit | 1 | 0x01 |
| C | Fourth digit | 8 | 0x08 |
| D | Sum of all five digits | 11 | 0x0B |

### Expected Arithmetic Result

\[
Z=A+B+C
\]

\[
Z=11+1+8=20
\]

\[
Y=Z\times D
\]

\[
Y=20\times11=\boxed{220}
\]

**Expected output:** 220 (0xDC)

---

## 3. Pipeline Architecture

The design consists of two pipeline stages.

| Pipeline Stage | Operations | Description |
|:---:|:---|:---|
| `@0` | Input and Addition | Loads operands A, B, C and D, calculates the intermediate sum Z, and asserts `valid_in`. |
| `@1` | Multiplication | Multiplies the registered intermediate sum Z by D to produce the final output Y. Propagates the validity signal. |

### Stage 0: Input and Addition

The first stage performs the following operations:

- Loads the input operands.
- Accepts input data every clock cycle.
- Calculates the intermediate sum.

\[
Z=A+B+C=11+1+8=20
\]

### Stage 1: Multiplication

The second stage performs the multiplication using the registered intermediate result.

\[
Y=Z\times D
\]

\[
Y=20\times11=220
\]

The validity signal is propagated from Stage 0 to Stage 1.

\[
valid\_out=valid\_in
\]

---

## 4. RTL Implementation

The design is implemented using **TL-Verilog (Transaction-Level Verilog)** in the Makerchip IDE.

The implementation includes:

- Two pipeline stages (`@0` and `@1`).
- Operand assignment based on the student roll number.
- Intermediate addition and final multiplication.
- Validity propagation between pipeline stages.
- Simulation completion and pass/fail conditions.

---

## 5. Simulation Results

The design was simulated using the Makerchip IDE with the Verilator simulation environment.

The simulation completed successfully.

### Expected Signal Values

| Signal | Pipeline Stage | Decimal | Hexadecimal |
|:---|:---:|---:|:---:|
| `$A` | `@0` | 11 | 0x0B |
| `$B` | `@0` | 1 | 0x01 |
| `$C` | `@0` | 8 | 0x08 |
| `$D` | `@0` | 11 | 0x0B |
| `$Z` | `@0` | 20 | 0x14 |
| `$Y` | `@1` | **220** | **0xDC** |
| `$valid_in` | `@0` | 1 | 0x1 |
| `$valid_out` | `@1` | 1 | 0x1 |

### Simulation Status

**Simulation: PASSED**

The waveform confirms that the intermediate addition and final multiplication produce the expected values, with validity propagated through the pipeline.

---

## 6. Waveform Analysis

The Makerchip waveform viewer is used to verify the operation of the two-stage arithmetic pipeline.

The important signals observed include:

- Input operands: `$A`, `$B`, `$C`, `$D`
- Intermediate result: `$Z`
- Final output: `$Y`
- Input validity: `$valid_in`
- Output validity: `$valid_out`

The waveform demonstrates the propagation of data through the pipeline and the corresponding validity signal.

![Simulation Waveform](./waveform.png)

---

## 7. Pipeline Diagram

The Makerchip diagram viewer illustrates the pipeline structure and the movement of signals between the two stages.

The diagram shows:

- Input operand connections.
- Addition logic in Stage `@0`.
- Pipeline registers between stages.
- Multiplication logic in Stage `@1`.
- Validity signal propagation.

![Pipeline Diagram](./diagram.png)

---

## 8. Makerchip Simulation

The complete design was compiled and simulated using the Makerchip IDE.

The simulation was successfully completed using Verilator.

![Makerchip Simulation](./code.png)

---

## 9. Tools and Technologies Used

| Tool | Purpose |
|:---|:---|
| TL-Verilog | Hardware design implementation |
| Makerchip IDE | Design, visualization and simulation |
| SandPiper | TL-Verilog preprocessing |
| Verilator | Compilation and simulation |
| GitHub | Source code and project documentation |

---

## 10. Conclusion

The 2-stage arithmetic pipeline was successfully implemented using TL-Verilog.

The design performs the specified arithmetic operation:

\[
Y=(11+1+8)\times11=220
\]

The simulation verifies the expected output of **220 (0xDC)** and demonstrates the propagation of valid data through both pipeline stages.

This assignment provides practical experience in pipelined hardware design, datapath implementation, signal propagation, and functional verification using the Makerchip environment.

---

**Repository:** [RISC-V Workshop](https://github.com/maddulalokeshwar/riscv_workshop)

**Assignment:** Week 2 - Assignment 2

**Student Roll Number:** 24EG111A08