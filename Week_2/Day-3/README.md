# Day 3 — TL-Verilog and Makerchip Workshop

This day focused on designing digital circuits using TL-Verilog in Makerchip. I practiced building calculators, adding sequential feedback, implementing counters, and using pipeline stages to organize computations.

## 1. Combinational Calculator

The combinational calculator performs addition, subtraction, multiplication, and division on two 32-bit inputs. A 4:1 multiplexer selects the result using a 2-bit opcode.

The inputs use small random values from `$rand1[3:0]` and `$rand2[3:0]`. Division by zero is handled by returning zero.

![Combinational Calculator](images/combinational_calculator.png)

## 2. Sequential Calculator

The sequential calculator remembers the previous result and uses it as the first input for the next calculation.

The expression `>>1$out` accesses the previous cycle's output. The reset signal initializes the output to zero.

![Sequential Calculator](images/sequential_calculator.png)

## 3. Calculator and Counter in Pipeline

The calculator and counter are placed inside the `|calc` pipeline at stage `@1`.

The counter increments on each cycle and returns to zero when reset is asserted. This exercise helped me understand pipeline stages and temporal references in TL-Verilog.

![Calculator and Counter](images/calculator_counter.png)

## 4. Two-Cycle Calculator

The two-cycle calculator performs a calculation every other cycle.

The feedback reference changes to `>>2$out`, and a single-bit `$valid` signal identifies alternating calculation cycles. The multiplexer is placed in stage `@2`.

![Two-Cycle Calculator](images/two_cycle_calculator.png)

## 5. Waveform Analysis

The Makerchip waveform helps verify the behavior of the calculator across clock cycles.

I inspected the opcode, inputs, output, reset, and valid signals to understand operation selection and feedback timing.

![Calculator Waveform](images/waveform.png)

## Opcode Table

| Opcode | Operation |
|--------|-----------|
| `00` | Addition |
| `01` | Subtraction |
| `10` | Multiplication |
| `11` | Division |

## Tools Used

- Makerchip IDE
- TL-Verilog
- SystemVerilog
- Git and GitHub

## What I Learned

- Design combinational and sequential circuits using TL-Verilog.
- Implement a 4:1 multiplexer using a 2-bit opcode.
- Handle division by zero.
- Use `>>1` and `>>2` for feedback references.
- Define pipelines using `|calc`.
- Organize computations using `@1` and `@2` stages.
- Use reset and valid signals to control circuit behavior.
- Inspect circuit diagrams and waveforms in Makerchip.

---

*This folder documents the Day 3 TL-Verilog labs using Makerchip screenshots.*