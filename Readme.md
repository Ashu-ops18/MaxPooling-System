# Hardware 2x2 Max-Pooling Accelerator

## Overview
Max-Pooling is widely used in CNN accelerators to reduce feature-map dimensions while preserving dominant activations. This project demonstrates how such an operation can be implemented efficiently in synthesizable Verilog using a modular datapath-controller architecture. 

The module processes four parallel input values represented in **16-bit fixed-point (Q8.8) format** and outputs the maximum value truncated to an **8-bit integer**.

## Features
- **16-bit Q8.8 fixed-point datapath** with automatic 8-bit integer truncation.
- **3-State FSM controller** for precise pipeline orchestration.
- **Hierarchical comparator tree** for efficient combinational evaluation.
- **Modular Verilog design** separating control logic from data processing.
- **Automatic verification testbench** with cycle-accurate evaluation.
- **Python golden reference model** using NumPy for mathematical verification.

## Project Architecture

The design is highly modular, separating the control logic (FSM) from the datapath, and utilizing a custom hierarchical comparator tree to resolve the maximum value.

### Block Diagram
```mermaid
flowchart TB
    subgraph maxpool ["maxpool.v (Top Level)"]
        direction LR
        
        ctrl["maxpool_controller.v<br>(3-State FSM)"]
        dp["maxpool_datapath.v<br>(Data Processing)"]

        ctrl -- "load_en" --> dp
        ctrl -- "output_en" --> dp
        
        subgraph datapath ["Datapath Internal"]
            direction TB
            regs["Input Registers<br>(4x 16-bit Q8.8)"]
            tree["cmp_tree.v<br>(Combinational Tree)"]
            trunc["Truncation Logic<br>(16-bit to 8-bit)"]
            
            regs --> tree
            tree --> trunc
        end
    end
    
    Inputs["data_in (A, B, C, D)"] --> regs
    sys["clk, rst"] --> ctrl
    sys --> dp
    trunc --> Output["max_result_out (8-bit)"]
    ctrl --> Valid["output_valid"]
```

### Synchronous Timing Graph
The following waveform demonstrates the 3-cycle pipeline execution of a single 2x2 max-pool operation.

```text
              ___     ___     ___     ___     ___     ___
clk        __/   \___/   \___/   \___/   \___/   \___/   \__
             |       |       |       |       |       |
rst        ▔▔\______________________________________________
             |       |       |       |       |       |
State      --[S_LOAD][S_COMP][S_OUT ][S_LOAD][S_COMP][S_OUT]
             |       |       |       |       |       |
data_in    --[ Val0 ][ Val1 ][ Val2 ][ Val3 ]---------------
             |       |       |       |       |       |
load_en    __/▔▔▔▔▔▔\________________/▔▔▔▔▔▔\_______________
             |       |       |       |       |       |
reg_a..d   --[      ][ Latch Val0   ][      ][ Latch Val3  ]
             |       |       |       |       |       |
cmp_tree   ----------[   Tree Eval  ]--------[   Tree Eval ]
             |       |       |       |       |       |
output_en  __________________/▔▔▔▔▔▔\________________/▔▔▔▔▔▔
(valid)      |       |       |       |       |       |
max_out    ------------------[ MAX0 ]----------------[ MAX3]

```
### Hardware Modules (Verilog)
* **`maxpool.v`**: The Top-Level module. It instantiates and wires the datapath and controller together, exposing the system clock, reset, 4 data inputs, and the final output/valid signals.
* **`maxpool_controller.v`**: A 3-state Finite State Machine (FSM) that orchestrates the operation pipeline.
    * `S_LOAD`: Triggers the datapath to latch the input data.
    * `S_COMPARE`: Allows the combinational comparator tree to settle.
    * `S_OUTPUT`: Asserts the `output_valid` flag, signaling the datapath output is ready.
* **`maxpool_datapath.v`**: The data processing core. Contains the input registers, manages the truncation logic (Q8.8 to 8-bit integer), and houses the comparator tree.
* **`cmp_tree.v`**: A 4-input hierarchical comparator tree. It processes four 16-bit values in two parallel stages to find the maximum.
* **`cmp2.v`**: A basic combinational 2-input comparator unit used as the building block for `cmp_tree.v`.

### Verification & Testing
* **`tb_maxpool.v`**: A robust Verilog testbench that generates the clock, feeds test vectors into the top-level module, and automatically verifies the output against expected results.
* **`verify_input.py`**: A Python script acting as the "Golden Model". It reads data from `input.txt`, mathematically performs the 2x2 max-pooling using NumPy, and prints the expected results so you can verify the hardware behaves exactly as the software expects.
* **`input.txt`**: A sample text file containing raw space-separated values representing the feature map to be pooled.

---

## Data Format Specifications
* **Input Data:** 16-bit Signed/Unsigned Fixed-Point (`Q8.8` format). 
    * *Upper 8 bits:* Integer part
    * *Lower 8 bits:* Fractional part
* **Output Data:** 8-bit Integer. The datapath automatically strips the lower 8 fractional bits to return the standard integer maximum.

---

## Prerequisites
To simulate and verify this project, you will need:
1.  A Verilog Simulator (e.g., **Icarus Verilog**, ModelSim, Vivado, or Verilator).
2.  **Python 3.x** installed on your system.
3.  The **NumPy** Python library (`pip install numpy`).

---

## How to Run the Verification

### 1. Generate the Golden Model (Software)
Run the Python verification script to see the expected outputs based on `input.txt`. This script reshapes the input and calculates the maximum of every 2x2 block.
```bash
python verify_input.py
```

### 2. Run the Hardware Simulation
Compile and run the Verilog files using your preferred simulator. Here is an example using **Icarus Verilog**:

```bash
# Compile the design and testbench
iverilog -o maxpool_sim tb_maxpool.v maxpool.v maxpool_controller.v maxpool_datapath.v cmp_tree.v cmp2.v

# Run the simulation
vvp maxpool_sim
```

The testbench will output the simulation results to your console, comparing the hardware's calculated outputs against the hardcoded expected values and providing a final pass/fail summary.

---

## Design Trade-offs & Architecture Notes

* **Combinational Depth vs. Pipelining:** The current design uses an unpipelined hierarchical comparator tree (`cmp_tree.v`) to resolve the maximum value in a single clock cycle. While this simplifies the FSM, introducing pipeline registers between the tree stages would be required to achieve a higher maximum clock frequency ($F_{max}$) in a production ASIC/FPGA.
* **Static vs. Parameterized Bit-widths:** The datapath is currently hardcoded for standard 16-bit to 8-bit integer truncation for simplicity. In a broader DSP library, these widths would be abstracted into Verilog `parameter` declarations to support INT8, FP16, and FP32 dynamically.