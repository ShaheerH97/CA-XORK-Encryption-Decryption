# Microcoded Data Encryption and Decryption Processor Using CPUSim

**Course:** CSL 327 – Computer Architecture (Fall 2026)  
**Department:** Department of Computer Science, Bahria University, Islamabad (H-11 Campus)  
**Instructor:** Mr. Ihtisham Ullah  
**Simulation Tool:** CPUSim 4.x  

## Team Members
* **M. Shaheer Haroon** — `09-134242-028` (Datapath, Microcode & CPUSim Architecture)
* **Abdul Haseeb** — `09-134242-002` (ISA Design, Assembly Verification)
* **Yousaf Shabbir** — `09-134242-034` (Cycle Analysis & Documentation)
---

## Project Overview
This repository contains the complete CPUSim machine definition, microinstruction control sequences, assembly verification testbench, project report, and presentation slides for a custom **16-bit microcoded encryption and decryption processor**.

The processor extends a basic accumulator architecture with dedicated cryptographic and loop-control hardware (`KEY`, `X`, `Y`, `COUNT`, `Zc`, and a single-cycle `XOR` ALU operation `XORK`) to perform multi-word repeating-key XOR encryption and two-pass decryption directly in `4096 × 16` RAM.

---

## Repository Structure

```text
CSL327-XOR-Processor-Fall2026/
├── README.md                                  # Project documentation and execution guide
├── machine/
│   └── CA_Project_Machine.cpu                 # CPUSim machine definition file
├── assembly/
│   └── encrypt_decrypt_test.a                 # Multi-pass XOR verification assembly program
├── screenshots/
│   ├── 01_hardware_modules.png                # Registers, ConditionBits, and mainRAM setup
│   ├── 02_microinstructions.png               # TransferRtoR, Logical, MemoryAccess, Test
│   ├── 03_fetch_and_instructions.png          # Fetch sequence & Machine Instructions
│   ├── 04_debug_step_execution.png            # Debug single-step register trace
│   └── 05_final_mainRAM_verification.png      # Final RAM verification (Addresses 44–67)
├── report/
│   └── CSL327_Project_Report_Fall2026.pdf     # Final semester project report (10+ pages)
└── presentation/
    └── CSL327_Project_Presentation.pptx       # Project defense slides (10 slides)
```

---

## Architecture & ISA Summary

* **Word & Bus Widths:** 16-bit data words (`ACC`, `KEY`, `IR`, `MDR`), 12-bit memory addresses (`PC`, `MAR`, `X`, `Y`, `COUNT`), 1-bit `HALT_REG`, 1-bit condition flags (`Zc`, `Halt Bit`), and `4096 × 16` `mainRAM`.
* **Instruction Format (Right / LSB-0 Bit Indexing):** `[ Opcode: Bits 15..12 (4 bits) | Operand / Address: Bits 11..0 (12 bits) ]`

| Opcode (Hex) | Binary | Mnemonic | Operand | RTL Operation | Total Microcycles (Fetch + Exec) |
| :---: | :---: | :--- | :--- | :--- | :---: |
| `0x0` | `0000` | `HALT` | `unused` | `HALT_REG[0] <- 1` (Stops execution) | 5 |
| `0x1` | `0001` | `LDK` | `addr` | `KEY <- mainRAM[addr]` | 8 |
| `0x2` | `0010` | `LDX` | `imm` | `X <- imm` | 6 |
| `0x3` | `0011` | `LDY` | `imm` | `Y <- imm` | 6 |
| `0x4` | `0100` | `LDC` | `imm` | `COUNT <- imm` | 6 |
| `0x5` | `0101` | `LDXI` | `unused` | `ACC <- mainRAM[X]; X <- X + 1` | 9 |
| `0x6` | `0110` | `XORK` | `unused` | `ACC <- ACC XOR KEY` | 6 |
| `0x7` | `0111` | `STYI` | `unused` | `mainRAM[Y] <- ACC; Y <- Y + 1` | 9 |
| `0x8` | `1000` | `DEC` | `unused` | `COUNT <- COUNT - 1` | 6 |
| `0x9` | `1001` | `BNZ` | `addr` | `If (COUNT != 0) PC <- addr` | 7 |

---

## How to Run & Verify in CPUSim

1. Launch **CPUSim 4.x** (`java -jar CPUSim4.0.11.jar`).
2. Open the machine definition: **File → Open Machine** → select `machine/CA_Project_Machine.cpu`.
3. Open the testbench assembly file: **File → Open Text** → select `assembly/encrypt_decrypt_test.a`.
4. Assemble and load into `mainRAM`: **Execute → Assemble & Load** (`Ctrl+L`).
5. Run to completion: **Execute → Run** (`Ctrl+G`). The console will display:
   `EXECUTION HALTED NORMALLY due to the setting of the bit(s): [Halt Bit]`
6. Open the `mainRAM` window, set display mode to **Unsigned Decimal (`Dec`)**, and scroll to **addresses `44–67`** to verify all three test cases:
   * **Test Case 1 (`KEY = 12`, Addr 44):** `plain1 [25, 7, 50]` → `cipher1 [21, 11, 62]` → `recov1 [25, 7, 50]`
   * **Test Case 2 (`KEY = 0`, Addr 45):** `plain2 [0, 25, 65535]` → `cipher2 [0, 25, 65535]`
   * **Test Case 3 (`KEY = 65535`, Addr 46):** `plain3 [0, 255]` → `cipher3 [65535, 65280]` → `recov3 [0, 255]`