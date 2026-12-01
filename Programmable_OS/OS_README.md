# Architecture

MIPS 24KEc

RISC Processor for DSP Application-Specific Extension

Good for embedded Controller

• ISA & Extensions: Implements the MIPS32 Release 2 architecture with the DSP ASE for signal processing, plus optional MIPS16e code compression.

• Pipeline: Uses an 8-stage integer pipeline (IF, IS, RF, AG, EX, MS, ER, WB) with dynamic branch prediction.

• Interrupt Handling: Includes vectored interrupts and shadow register sets to reduce and bound hardware interrupt latency.

• Cache & Bus: Features a programmable L1 cache controller and an OCP bus interface unit, along with EJTAG debug and MIPS Trace support.