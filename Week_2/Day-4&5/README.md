# Day 4 & 5 — Building a RISC-V CPU with TL-Verilog and Makerchip

These labs focused on developing a RISC-V processor using TL-Verilog in the Makerchip IDE. The implementation explores processor architecture, instruction fetching, Program Counter (PC), instruction decoding, pipeline stages, and processor simulation.

## 1. Program Counter (PC) and Instruction Fetch

The Program Counter keeps track of the address of the instruction to be executed. It is initialized to zero during reset and incremented to fetch subsequent instructions.

The instruction memory interface uses the PC to generate the instruction address and retrieve the corresponding instruction.

![Instruction Fetch Waveform](imp_fetch_waveform.webp)

![Instruction Fetch Diagram](imp_waveform_diagram.webp)

## 2. RISC-V Processor Architecture

This exercise introduces the basic architecture of a RISC-V processor using TL-Verilog.

The processor is organized into pipeline stages, with the initial stages responsible for maintaining the Program Counter, fetching instructions, and transferring instruction data for further processing.

The implementation uses TL-Verilog pipeline markers such as `@0` and `@1` to organize the logic.

![RISC-V Processor Architecture](mp_diagram.webp)

## 3. Instruction Type Decode

Instruction decoding identifies the type of instruction based on its opcode and instruction fields.

The implementation identifies different RISC-V instruction formats, including:

- R-type instructions
- I-type instructions
- S-type instructions
- B-type instructions
- U-type instructions

Instruction fields are extracted to determine the operation and prepare the required control signals for subsequent processing.

![Instruction Type Decode](instruction_type_decode.webp)

## 4. RISC-V Processor Visualization

Makerchip provides a graphical representation of the processor architecture, showing the relationships between different hardware blocks and their connections.

The visualization helps understand how the processor components interact during execution.

![RISC-V Processor Visualization](mp_visualization.webp)

## 5. Processor Simulation and Waveform Analysis

Waveform analysis is used to observe the behavior of the processor during simulation.

Important signals such as the Program Counter, instruction memory address, instruction data, reset, and decoded instruction signals can be monitored across clock cycles.

This helps verify instruction fetching and understand the behavior of the processor pipeline.

![RISC-V Processor Waveform](mp_waveform.webp)

## Tools Used

- Makerchip IDE
- TL-Verilog
- SystemVerilog
- RISC-V Instruction Set Architecture (ISA)
- Git and GitHub

## What I Learned

- Understand the basic architecture of a RISC-V processor.
- Implement the Program Counter using TL-Verilog.
- Understand instruction fetching and instruction memory interfaces.
- Identify different RISC-V instruction formats.
- Extract instruction fields and decode opcodes.
- Organize processor logic using TL-Verilog pipeline stages.
- Understand processor architecture through Makerchip visualization.
- Analyze processor behavior using simulation waveforms.

---

*This folder contains TL-Verilog implementation files and Makerchip screenshots documenting the RISC-V processor development exercises from Day 4 & 5 of the MYTH Workshop.*