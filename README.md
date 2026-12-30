#  RV32IM 5-Stage Pipelined Processor

A hardware implementation of a 32-bit RISC-V processor supporting the **RV32I** (Base Integer) and **RV32M** (Multiplication & Division) instruction set extensions using a classic 5-stage pipeline architecture.

---

## 🏗️ Pipeline Architecture

![Pipeline Architecture](./docs/pipeline_architecture.png)

---

## 🔄 1. Pipeline Stages

| # | Stage | Abbreviation | Primary Responsibility | Key Signals / Registers |
| :---: | :--- | :---: | :--- | :--- |
| 1 | **Instruction Fetch** | `IF` | Fetches the 32-bit instruction from Instruction Memory using the current Program Counter (`PC`) and computes `PC + 4`. | `PC`, `IF/ID` Register |
| 2 | **Instruction Decode** | `ID` | Decodes the instruction opcode/funct fields, reads source operands (`rs1`, `rs2`) from the Register File, generates the immediate value, and produces control signals. | `ID/EX` Register, Control Signals |
| 3 | **Execute** | `EX` | Performs arithmetic/logic operations (`ALU`), multiply/divide operations (`MDU`), calculates effective memory addresses, and evaluates branch/jump conditions. | `EX/MEM` Register, Branch Target |
| 4 | **Memory Access** | `MEM` | Reads from or writes to Data Memory for Load (`LB`, `LH`, `LW`, `LBU`, `LHU`) and Store (`SB`, `SH`, `SW`) instructions. | `MEM/WB` Register, MemRead/MemWrite |
| 5 | **Write Back** | `WB` | Writes the final result (from ALU, MDU, Data Memory, or `PC + 4` for jumps) back into the destination register (`rd`) in the Register File. | `RegWrite`, `WriteData` |

---

## 🧩 2. Core Components

| Component | Description | Pipeline Stage(s) |
| :--- | :--- | :---: |
| **Program Counter (`PC`)** | Holds the address of the current instruction to be fetched. | `IF` |
| **Instruction Memory (`IMEM`)** | Stores the program instructions and outputs the 32-bit word addressed by `PC`. | `IF` |
| **Adder (`PC + 4` / Branch)** | Computes sequential next PC (`PC + 4`) and branch/jump target addresses. | `IF`, `EX` |
| **Register File (`RegFile`)** | 32 × 32-bit general-purpose registers (`x0`–`x31`, with `x0` hardwired to `0`). | `ID`, `WB` |
| **Control Unit** | Decodes `opcode`, `funct3`, and `funct7` to generate pipeline control signals. | `ID` |
| **Immediate Generator (`ImmGen`)** | Extracts and sign-extends immediates for I, S, B, U, and J instruction formats. | `ID` |
| **ALU (`ALUunit`)** | Performs integer arithmetic, logical, shift, and comparison operations. | `EX` |
| **MDU (`MDUunit`)** | Handles RV32M multiplication (`MUL*`) and division/remainder (`DIV*`, `REM*`) operations. | `EX` |
| **Branch Controller** | Evaluates comparison flags (`Zero`, `LT`, `LTU`) against branch conditions to decide PC redirection. | `EX` |
| **Hazard & Forwarding Unit** | Detects data/control hazards, inserts stalls (bubbles), flushes pipeline registers, and forwards data from `MEM`/`WB` to `EX`. | `ID`, `EX` |
| **Data Memory (`DMEM`)** | Byte-addressable RAM supporting byte, half-word, and word loads/stores. | `MEM` |
| **Pipeline Registers** | Latches storing data and control signals between stages (`IF/ID`, `ID/EX`, `EX/MEM`, `MEM/WB`). | Between Stages |

---

## 📜 3. Instruction Set Implementation Status

> **Status Legend:** `📝 Planned` | `🔨 In Progress` | `🧪 Testing` | `✅ Done`

| Ins Type | Subtype | Instructions | Count | Status |
| :--- | :--- | :--- | :---: | :---: |
| **R-type** | Integer ALU | `ADD`, `SUB`, `SLL`, `SLT`, `SLTU`, `XOR`, `SRL`, `SRA`, `OR`, `AND` | 10 | 📝 Planned |
| **R-type** | Multiply / Divide | `MUL`, `MULH`, `MULHSU`, `MULHU`, `DIV`, `DIVU`, `REM`, `REMU` | 8 | 📝 Planned |
| **I-type** | Jump |  `JALR` | 1 | 📝 Planned |
| **I-type** | Load |  `LB`, `LH`, `LW`, `LBU`, `LHU` | 5 | 📝 Planned |
| **I-type** | ALU Immediate / Shifts |  `ADDI`, `SLTI`, `SLTIU`, `XORI`, `ORI`, `ANDI`, `SLLI`, `SRLI`, `SRAI` | 9 | 📝 Planned |
| **B-type** | Branch |  `BEQ`, `BNE`, `BLT`, `BGE`, `BLTU`, `BGEU` | 6 | 📝 Planned |
| **S-type** | Store |  `SB`, `SH`, `SW` | 3 | 📝 Planned |
| **U-type** | Upper Immediate |  `LUI`, `AUIPC` | 2 | 📝 Planned |
| **J-type** | Jump |  `JAL` | 1 | 📝 Planned |
| **System / Fence** | Memory Ordering / System |  `FENCE`, `FENCE.TSO`, `PAUSE`, `ECALL`, `EBREAK` *(I-type encoding layout)* | 5 | 📝 Planned |
| **Total** |  **All Instructions** | **50** | **0 / 50 Done** |

---

## 📁 Project Structure

```text
RV32IM-Pipeline/
├── Adder/                # Adder module for PC + 4 and branch target calculation
├── ALUunit/              # Arithmetic Logic Unit (RV32I integer operations)
├── BranchController/     # Branch decision & jump redirection logic
├── ControlUnit/          # Main control unit & ALU/MDU decoder
├── CPU/                  # Top-level CPU module connecting all pipeline stages
├── DataMemory/           # Data memory (byte/half-word/word load & store)
├── ForwardingUnit/       # Data forwarding logic to minimize pipeline stalls
├── HazardUnit/           # Hazard detection unit (stalling & flushing)
├── ImmediateGenerator/   # Immediate extraction and sign-extension (I, S, B, U, J)
├── InstructionMemory/    # Instruction memory (ROM/RAM)
├── MDUunit/              # Multiply & Divide Unit (RV32M extension)
├── PipelineRegisters/    # IF/ID, ID/EX, EX/MEM, and MEM/WB register modules
├── ProgramCounter/       # PC register with stall and next-PC mux logic
├── RegisterFile/         # 32 x 32-bit general-purpose register bank
├── Testbenches/          # Simulation testbenches and assembly/hex test programs
├── docs/                 # Documentation assets (pipeline_architecture.png, etc.)
└── README.md             # Project overview and implementation tracker
```
---

## 🔧 Prerequisites
---
## 🚀 Getting Started
---
## 🎮 Simulation
---
## 🧪 Testing

---

## 👥 Team

### Team Members
- **E/22/322** - Rashmika U. D. T.  ([e22322@eng.pdn.ac.lk](mailto:e22322@eng.pdn.ac.lk))
- **E/22/131** - Hansika I. H. D. C.  ([e22131@eng.pdn.ac.lk](mailto:e22131@eng.pdn.ac.lk))
- **E/22/427** - Wickramarathna G. G. H. G.  ([e22427@eng.pdn.ac.lk](mailto:e22427@eng.pdn.ac.lk))

---

## 🔗 Links

- **Project Repository**: [GitHub](https://github.com/cepdnaclk/e22-co5210-RV32IM-pipeline-implementation-G08/tree/main)
- **Project Page**: [GitHub Pages]()
- **Department**: [Computer Engineering, UoP](http://www.ce.pdn.ac.lk/)
- **University**: [University of Peradeniya](https://eng.pdn.ac.lk/)
- **RISC-V Specifications**: [RISC-V ISA Manual](https://riscv.org/technical/specifications/)

---
