# ASSESSMENT @2
### DATE: 01/JAN/2027

## 1. tlv-2stage-arithmetic-pipeline for the mentioned conditions using my ROLL NUMBER

# 2-Stage Arithmetic Pipeline (TL-Verilog / Makerchip)

## Overview

This project implements a 2-stage pipelined hardware design (`|calc`) in **TL-Verilog (TLV)** using the **Makerchip IDE**.

The pipeline accepts input operands and performs the arithmetic expression:

\[
Y = (A+B+C)\times D
\]

The design uses two pipeline stages, `@0` and `@1`, with validity propagation between stages.

## Specifications

- **Student Roll Number:** `24EG111A08`
- **Extracted Student ID:** `11108`
- **Pipeline Name:** `|calc`
- **Pipeline Depth:** 2 stages (`@0` and `@1`)
- **Throughput:** 1 input set accepted per cycle when not in reset.
- **Input Operands:** Derived from ID `11108`.

### Input Operand Calculation

Extracted digits:

- d1 = 1
- d2 = 1
- d3 = 1
- d4 = 0
- d5 = 8

Using the given operand formulas:

- A = 10 × d1 + d2 = 10 × 1 + 1 = **11** (`0x0B`)
- B = d3 = **1** (`0x01`)
- C = 10 × d4 + d5 = 10 × 0 + 8 = **8** (`0x08`)
- D = d1 + d2 + d3 + d4 + d5 = 1 + 1 + 1 + 0 + 8 = **11** (`0x0B`)

### Expected Arithmetic Result

\[
Z = A+B+C = 11+1+8 = 20
\]

\[
Y = Z\times D = 20\times11 = 220
\]

**Final Result: 220 (0xDC)**

## Pipeline Architecture

| Stage | Operation | Signals |
|:---:|:---|:---|
| **@0** | Load input operands and calculate intermediate sum | `$A[4:0]`, `$B[4:0]`, `$C[3:0]`, `$D[3:0]`, `$sum[5:0]`, `$valid_in` |
| **@1** | Calculate final multiplication result and propagate validity | `$result[7:0]`, `$valid_out` |

### Pipeline Working

**Stage @0: Addition**

- Load operands A, B, C and D.
- Calculate the intermediate sum: `$sum = A + B + C`.
- Generate the input validity signal.

**Stage @1: Multiplication**

- Multiply the registered intermediate sum by the registered operand D.
- Calculate `$result = $sum × $D`.
- Propagate the input validity signal to the output.

## 2. WAVEFORM OF tlv-2stage-arithmetic-pipeline

The design was simulated successfully using the Makerchip waveform viewer.

### Simulation Results

| Signal | Stage | Decimal | Hexadecimal |
|:---|:---:|---:|:---:|
| `$A` | @0 | 11 | 0x0B |
| `$B` | @0 | 1 | 0x01 |
| `$C` | @0 | 8 | 0x08 |
| `$D` | @0 | 11 | 0x0B |
| `$sum` | @0 | 20 | 0x14 |
| `$result` | @1 | **220** | **0xDC** |

### Waveform Observations

- Input operands are loaded correctly.
- The intermediate sum is calculated as 20 (`0x14`).
- The multiplication stage produces 220 (`0xDC`).
- `$valid_out` becomes HIGH after the pipeline latency.
- Simulation completion is controlled using `*cyc_cnt > 40`.
- The simulation completes successfully with no compilation errors.

**Screenshot:** `Wv_1.png`

## 3. PIPELINE DIAGRAM OF tlv-2stage-arithmetic-pipeline

The Makerchip NAV-TLV diagram illustrates the two pipeline stages and the signal flow between them.

- Stage `@0` performs operand loading and addition.
- Stage `@1` performs multiplication and validity propagation.
- Pipeline registers maintain the intermediate values between stages.

**Screenshot:** `diagram_1.png`

## Conclusion

The 2-stage arithmetic pipeline was successfully implemented and simulated using TL-Verilog in the Makerchip IDE.

The design correctly calculates:

\[
\boxed{Y=(11+1+8)\times11=220}
\]

The waveform confirms the expected operand values, intermediate sum, final multiplication result, and validity propagation.

**Simulation Status: PASSED**