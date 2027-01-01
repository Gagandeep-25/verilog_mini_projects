# Verilog Mini Projects

`VERILOG` · `FSM` · `PIPELINING`

Pipeline exercises alongside vending machine, ALU and sequence detector RTL.

## How it works

The three-stage example registers instructions through IF_ID and ID_EX before executing arithmetic. The five-stage example separates EX_MEM and MEM_WB. Simulate the examples individually.

**Instruction memory → IF_ID → ID_EX → Arithmetic**

[Start with the source](Simple_3stage_pipeline.v) · [Related implementation](simple_5_stage_pipeline.v)

## Suggested validation

Execute ADD and SUB on 9 and 4. After pipeline latency expect 13 and 5 respectively. Include dependent instructions to expose hazards.

## Review note

The three-stage SUB case uses addition. Implement subtraction in a separate RTL change and check both operations with unequal operands.

---

[Gagandeep L S](https://github.com/Gagandeep-25) · [Project files](https://github.com/Gagandeep-25/verilog_mini_projects)

---

<details>
<summary>Original project notes and supporting material</summary>

## Overview

This repository contains a collection of **Verilog mini projects** demonstrating various digital logic design concepts and implementations. Each project is a standalone design example suitable for learning and FPGA prototyping.

## Projects

The repository includes:
- **Combinational Logic:** Multiplexers, decoders, encoders
- **Sequential Logic:** Counters, shift registers, state machines
- **Arithmetic Circuits:** Adders, subtractors, multipliers
- **Memory Modules:** RAM, ROM implementations
- **Control Logic:** FSMs, simple processors
- **Interface Logic:** Communication protocols

## Key Features

- **Modular Design:** Each project is independent
- **Well-Commented Code:** Easy to understand and learn from
- **Synthesizable:** Ready for FPGA implementation
- **Testbenches Included:** Verification code provided
- **Scalable:** Easy to modify and extend

## Applications

- FPGA Design Learning
- Digital Logic Understanding
- RTL Coding Practice
- Design Verification
- Hardware Prototyping

## Getting Started

### Prerequisites
- Verilog simulator (ModelSim, Vivado, etc.)
- FPGA development board (optional)
- Basic digital logic knowledge

### Running Simulations

```bash
vlog project_name.v testbench.v
vsim work.testbench
run -all
```

## Design Patterns

- Parameterized modules for generalization
- Reset strategies
- Clock domain handling
- Synthesis optimization

## References

- Verilog HDL Reference
- FPGA Design Books
- Online HDL Tutorials

## License

MIT License

## Author

Gagandeep-25

</details>
