# THE_8BIT_CPU


## 📌 About the Project

This project is about designing and implementing a custom **8-bit CPU from scratch using Verilog HDL**.

Instead of building the entire processor at once, I am developing it step by step by designing individual hardware blocks, understanding how they work, and verifying their functionality through simulation.

My main goal is to understand how different digital hardware components work together to execute instructions and form a complete processor.

The complete CPU is currently under development.

---

## 🏗️ CPU Architecture

The following diagram represents the planned architecture of my custom 8-bit CPU.

```mermaid
flowchart TD
    PC["Program Counter (PC)"]
    ROM["Instruction ROM"]
    IR["Instruction Register (IR)"]
    DEC["Instruction Decoder"]
    CU["Control Unit"]
    RF["Register File<br/>32 × 8"]
    ALU["8-bit ALU"]
    RAM["Data RAM"]
    MUX["Write Back MUX"]

    PC --> ROM
    ROM --> IR
    IR --> DEC
    DEC --> CU
    DEC --> RF
    RF --> ALU
    CU --> ALU
    ALU --> RAM
    RAM --> MUX
    ALU --> MUX
    MUX --> RF
    CU --> MUX
    PC -.-> PC
```

### 🔄 Basic Instruction Flow

The processor is designed around the following instruction execution stages:

1. **Fetch:** The Program Counter provides the address of the instruction.
2. **Decode:** The Instruction Register stores the fetched instruction, and the Decoder extracts its fields.
3. **Read:** The Register File provides the required source operands.
4. **Execute:** The ALU performs the selected arithmetic or logical operation.
5. **Memory Access:** Data RAM is accessed when an instruction requires a memory operation.
6. **Write Back:** The result is selected and written into the destination register.

---

## ✅ Modules Implemented So Far

I have successfully completed and verified the following three hardware blocks.

### 1. Register File – 32 × 8

The Register File is used to store temporary data required during instruction execution.

**Implementation details:**
- 32 individual registers.
- Each register stores 8 bits.
- Two independent read ports.
- One synchronous write port.
- Write operation controlled by `write_en`.
- Read operations are asynchronous.

**Verilog concept:** Memory arrays, address selection, synchronous write and continuous assignment.

### 2. Instruction Register (IR) – 19 Bits

The Instruction Register temporarily stores the complete instruction received from the Instruction ROM.

**Implementation details:**
- 19-bit instruction input.
- 19-bit registered output.
- Synchronous storage.
- Captures the instruction on the positive edge of the clock.

**Verilog concept:** Sequential logic and non-blocking assignments.

### 3. Instruction Decoder – 19 Bits

The Decoder separates the instruction into individual fields so that the processor can understand which operation needs to be performed and which registers are involved.

**Instruction Format:**

| Field | Bit Positions | Width |
|---|---|---:|
| Opcode | [18:15] | 4 bits |
| Destination Register (RD) | [14:10] | 5 bits |
| Source Register 1 (RS1) | [9:5] | 5 bits |
| Source Register 2 (RS2) | [4:0] | 5 bits |

**Verilog concept:** Combinational logic, continuous assignments and bit slicing.

---

## 🧪 Simulation and Verification

Each implemented module has been tested individually using **Xilinx Vivado**.

Verification includes:
- Register File read and write operations.
- Instruction Register clock-based instruction storage.
- Decoder instruction field extraction.
- RTL schematic inspection and simulation waveform verification.

---

## 🛠️ Tools and Technologies

- **HDL:** Verilog
- **Design and Simulation:** Xilinx Vivado
- **Hardware Design Concepts:** Digital Logic Design, RTL Design and Computer Architecture
- **Verification:** Simulation Waveforms and RTL Schematics

---

## 🚧 Work in Progress – Upcoming Modules

The project is being developed incrementally.

My next implementation goals are:

- [ ] Program Counter (PC)
- [ ] Instruction ROM
- [x] Instruction Register (IR)
- [x] Instruction Decoder
- [ ] Control Unit
- [x] Register File
- [ ] ALU integration
- [ ] Data RAM integration
- [ ] Write Back MUX
- [ ] CPU Top Module
- [ ] Complete CPU simulation

---

## 🎯 Project Goal

My ultimate goal is to integrate all these individual hardware blocks into a working custom 8-bit CPU that can fetch, decode and execute instructions.

This project is a hands-on learning journey where I am exploring processor architecture from the hardware level, one module at a time.

**Built from fundamentals. Designed step by step. Verified through simulation.**

