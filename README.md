# LEAD: Direct Synthesis of Implicit Finite State Machines with Datapath in SystemVerilog for FPGAs

**Companion GitHub repository for the research paper:**  
*“LEAD: Direct Synthesis of Implicit Finite State Machines with Datapath in SystemVerilog for FPGAs”*

**Authors:** Shahriyar Masud Rizvi, Kazi Ahmed Asif Fuad, and Sukanto Baul  
**Affiliations:** American International University–Bangladesh (AIUB); Oregon State University (Kazi Ahmed Asif Fuad)  
**Paper status:** Accepted for ICREST 2027; publication details will be added when available.  
**Repository owner:** [shahriyar-rizvi](https://github.com/shahriyar-rizvi)  
**Contact:** [shahriyar.rizvi@gmail.com](mailto:shahriyar.rizvi@gmail.com)

> [!IMPORTANT]
> **Repository status — documentation only.** This public repository does **not currently contain** the RTL source code, testbenches, or synthesis constraints. These materials are intended for a later release. Consequently, the reported experiments cannot yet be reproduced from this repository.

## Overview

LEAD is a **SystemVerilog RTL coding methodology** for describing *implicit finite state machines with datapath* (FSMDs). Unlike explicit FSMD descriptions, implicit descriptions express sequencing through procedural control flow and clock-event controls without declaring a separate state variable or enumerating state transitions.

The methodology aims to preserve the intended **functional and clock-level temporal behavior** when such descriptions are synthesized directly for FPGAs, without RTL preprocessing or post-synthesis netlist modification. LEAD is a coding methodology, **not** a standalone synthesis tool or source-to-source translator.

### What LEAD stands for

- **L — Leading Status:** Assign status signals before the associated clock-event control so that they identify the intended control region.
- **E — Event-Control Placement:** Position clock-event controls between status assignments and the corresponding datapath operations.
- **A — Aligned Entry/Reentry Paths:** Express entry, reentry, and hold behavior within a unified procedural control structure, including bidirectional transitions.
- **D — Do-While Iteration:** Use SystemVerilog `do`–`while` loops for bottom-tested control regions rather than emulating them with top-tested conditions.

## Evaluated designs

The paper evaluates LEAD on three representative FSMD designs:

| Design | FPGA family | Synthesis tool | Comparison |
| --- | --- | --- | --- |
| Finite impulse response (FIR) filter | AMD Artix-7; Intel Cyclone V | Siemens EDA Precision RTL 2024.2 | Explicit, conventional implicit, and LEAD implicit FSMDs |
| Four-phase stepper-motor controller | Microchip IGLOO2 | Synopsys Synplify Pro Y-2026.03M | Explicit and LEAD implicit FSMDs |
| 16-bit RISC processor | Microchip IGLOO2 | Synopsys Synplify Pro Y-2026.03M | Explicit and LEAD implicit FSMDs |

The experiments use a **10 ns clock constraint** and **zero input/output delays**. Post-synthesis functional verification was performed for the evaluated designs; Vivado Simulator 2025.2 was used for the FIR and stepper-motor evaluations.

The reported results demonstrate intended execution for the LEAD implementations. In particular, the evaluated conventional implicit FIR exhibits additional accumulation updates and incorrect sums, whereas the LEAD implementation produces the intended results. LUT, flip-flop, and estimated timing comparisons are presented in the paper. **Timing values are post-synthesis estimates, not post-route measurements**, and depend on the target FPGA and synthesis tool.

## Planned repository contents

The following directory layout is **proposed**; the directories and files are **not available yet**, and the structure may change before release.

```text
.
├── rtl/
│   ├── fir/
│   ├── stepper_motor/
│   └── risc16/
├── testbench/
│   ├── fir/
│   ├── stepper_motor/
│   └── risc16/
├── constraints/
│   ├── artix7/
│   ├── cyclone_v/
│   └── igloo2/
└── README.md
```

When released, the intended materials are:

- **RTL:** Explicit and implicit reference implementations used in the case studies.
- **Testbenches:** Simulation stimuli and checks for functional and temporal behavior.
- **Synthesis constraints:** Clock and I/O timing constraints corresponding to the reported experiments.

Tool-specific run instructions and any necessary design-specific configuration details will be documented alongside the released files.

## Reproducing the experiments

**Reproduction is not yet supported from this repository**, because the design files, testbenches, and constraints have not been published. The study used Precision RTL and Synplify Pro for implicit-style RTL synthesis; these proprietary tools and FPGA device libraries are **not distributed** here. Vivado Simulator was used for selected post-synthesis simulations, not to synthesize the implicit-style RTL.

After the materials are released, users should be able to identify the relevant design, target FPGA, tool version, timing constraints, and verification procedure from the accompanying documentation. Results may vary with tool versions, target devices, and synthesis settings.

## Publication and citation

S. M. Rizvi, K. A. A. Fuad, and S. Baul, “LEAD: Direct Synthesis of Implicit Finite State Machines with Datapath in SystemVerilog for FPGAs,” **accepted for ICREST 2027**.

The final proceedings citation and DOI will be added if and when they become available.

## Availability and licensing

Making this repository public **does not mean that the RTL, testbenches, or constraints have been released**. No software license is assigned at this stage. Licensing terms for any subsequently published code will be stated explicitly at the time of release.

For questions about the work, contact **Shahriyar Masud Rizvi** at [shahriyar.rizvi@gmail.com](mailto:shahriyar.rizvi@gmail.com). Once the repository is created under the [shahriyar-rizvi](https://github.com/shahriyar-rizvi) GitHub account, you may also open an issue there.
