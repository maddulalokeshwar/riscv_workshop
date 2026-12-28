# Day 3 — Digital Logic with TL-Verilog and Makerchip

This lab focused on designing digital circuits using TL-Verilog in Makerchip. I explored combinational logic, sequential logic, calculators, counters, pipelining, and validity signals.

## 1. Inverter

An inverter changes a binary input to its opposite value. The diagram shows the circuit structure, and the waveform shows the input and output behavior.

![Inverter Diagram](inverter_diagram.png)

![Inverter Waveform](inverter_waveform.png)

## 2. Addition of Two Vectors

This exercise demonstrates binary addition using vector signals in TL-Verilog.

![Addition of Two Vectors](addition_of_2vectors.png)

## 3. Multiplexer (MUX)

A multiplexer selects an input based on a select signal. I explored how selection changes the output in the waveform.

![Multiplexer](mux.png)

## 4. Combinational Calculator

The calculator supports addition, subtraction, multiplication, and division. A 2-bit opcode selects the result through a 4:1 MUX.

![Calculator Diagram](calculator_diagram.png)

![Calculator Waveform](calculator_waveform.png)

| Opcode | Operation |
|--------|-----------|
| `00` | Addition |
| `01` | Subtraction |
| `10` | Multiplication |
| `11` | Division |

## 5. Calculator with Reset and Feedback

The sequential calculator uses the previous output as the next input. Reset clears the output to zero.

The TL-Verilog expression `>>1$out` references the previous cycle's output.

![Calculator with Reset](calculator_using_reset.png)

![Calculator Reset Diagram](calculator_using_reset_diagram.png)

## 6. Counter

The counter increments on each clock cycle and returns to zero when reset is asserted.

![Counter Diagram](counter_diagram.png)

![Counter Waveform](counter_waveform.png)

## 7. Fibonacci Sequence

The Fibonacci circuit calculates each new value using the previous two values.

The recurrence uses `>>1$num` and `>>2$num` to access earlier values.

![Fibonacci Diagram](fibonacci_diagram.png)

![Fibonacci Waveform](fibonacci_waveform.png)

![Fibonacci Using Pipeline](fibonacci_using_pipeline.png)

## 8. Pythagoras Theorem

This exercise calculates the hypotenuse using the Pythagorean theorem.

The circuit squares both inputs, adds the squares, and calculates the square root.

![Pythagoras Theorem Waveform](pythagoras_theorem_waveform.png)

## 9. Pythagoras Using Validity

Validity signals identify which pipeline transactions contain meaningful results.

This exercise demonstrates how validity can control computation across pipeline stages.

![Pythagoras Validity Diagram](pythagoras_using_validity_diagram.png)

![Pythagoras Validity Waveform](pythagoras_using_validity_waveform.png)

## 10. Calculator Using Pipeline

The calculator and counter are placed inside the `|calc` pipeline.

The `@1` stage contains the calculator logic and the counter. Temporal references maintain feedback across cycles.

![Calculator Pipeline Diagram](calculator_using_pipeline_diagram.png)

![Calculator Pipeline Waveform](calculator_using_pipeline_waveform.png)

## 11. Total Distance Calculation

The total distance calculation extends the Pythagorean computation across multiple pipeline stages.

The design uses validity signals to accumulate results and track meaningful transactions.

![Total Distance Diagram](total_distance_calculation_diagram.png)

![Total Distance Waveform](total_distance_calculation_waveform.png)

## Tools Used

- Makerchip IDE
- TL-Verilog
- SystemVerilog
- Git and GitHub

## What I Learned

- Design combinational and sequential circuits.
- Work with vector signals and multiplexers.
- Implement arithmetic operations in TL-Verilog.
- Use `>>1` and `>>2` for temporal references.
- Define pipelines using `|calc`.
- Organize logic into stages using `@1`, `@2`, and `@3`.
- Use reset and validity signals.
- Analyze circuit diagrams and waveforms in Makerchip.

---

*This folder contains Makerchip screenshots documenting the Day 3 digital logic labs.*