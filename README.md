# 3-Bit Synchronous Up/Down Counter using Verilog HDL

## 📌 Project Overview

This project implements a **3-bit Synchronous Up/Down Counter** using Verilog HDL.

The counter can count in both ascending and descending order depending on the mode control input. It uses T Flip-Flop toggle logic to implement the counting operation and includes a synchronous active-high reset.

The design was written in Verilog HDL and verified through testbench simulation using **Xilinx Vivado 2025.2**.

## 🎯 Project Objectives

- Design a 3-bit synchronous up/down counter.
- Understand the working principle of synchronous counters.
- Implement up-counting and down-counting operations.
- Understand T Flip-Flop toggle logic.
- Implement synchronous reset functionality.
- Verify the RTL design using a Verilog testbench.

## ⚙️ Features

- 3-bit counter (MOD-8).
- Synchronous operation using a positive-edge-triggered clock.
- Up-counting mode.
- Down-counting mode.
- Synchronous active-high reset.
- T Flip-Flop based toggle logic.
- Verilog testbench for functional verification.

## 🔌 Input and Output Description

| Signal | Direction | Width | Description |
|---|---|---|---|
| `clk` | Input | 1-bit | Clock signal |
| `rst` | Input | 1-bit | Synchronous active-high reset |
| `m` | Input | 1-bit | Mode control input |
| `Q` | Output | 3-bit | Counter output |

## 🔄 Mode of Operation

| Reset (`rst`) | Mode (`m`) | Operation |
|---|---|---|
| 1 | X | Reset counter to `000` |
| 0 | 0 | Up counting |
| 0 | 1 | Down counting |

### Up Counting Sequence (`m = 0`)

`000 → 001 → 010 → 011 → 100 → 101 → 110 → 111 → 000`

### Down Counting Sequence (`m = 1`)

`111 → 110 → 101 → 100 → 011 → 010 → 001 → 000 → 111`

**Note:** Since it is a 3-bit counter, it has 8 possible states (0 to 7). The counter automatically wraps around after reaching its maximum or minimum value.

## 🧠 Working Principle

The counter is implemented using T Flip-Flop toggle logic.

- The least significant bit toggles at every active clock edge when reset is inactive.
- The second bit toggles according to the least significant bit and mode input.
- The most significant bit toggles according to the lower two bits and mode input.
- All three bits update synchronously on the positive edge of the clock.
- When reset is high at a positive clock edge, the counter output becomes `000`.

The mode input determines the direction of counting.

## 💻 RTL Design

The main Verilog design is available in:

`rtl/up_down_counter_3bit.v`

## 🧪 Testbench and Verification

The design is verified using a Verilog testbench.

The testbench checks:

- Synchronous reset operation.
- Up-counting sequence.
- Down-counting sequence.
- Counter state transitions.
- Clock synchronization.

Testbench file:

`testbench/tb_up_down_counter.v`

## 📊 Simulation Results

The RTL design was simulated using Xilinx Vivado 2025.2.

The simulation waveform demonstrates:

- Reset operation.
- Up-counting sequence.
- Down-counting sequence.
- Synchronous output transitions.

### Simulation Waveform

![Simulation Waveform](simulation/waveform.png)

## 🛠️ Tools and Technologies Used

- **HDL:** Verilog HDL
- **Design Tool:** Xilinx Vivado 2025.2
- **Verification:** Verilog Testbench
- **Concepts:** Digital Electronics, Sequential Logic, T Flip-Flops, Synchronous Counters

## 📁 Repository Structure

```text
3-bit-synchronous-up-down-counter/
│
├── rtl/
│   └── up_down_counter_3bit.v
│
├── testbench/
│   └── tb_up_down_counter.v
│
├── simulation/
│   └── waveform.png
│
└── README.md
```

## 📚 Key Learning Outcomes

Through this project, I strengthened my understanding of:

- Sequential circuit design.
- Synchronous counters.
- T Flip-Flop toggle operation.
- Clock and reset behavior.
- Verilog RTL coding.
- Testbench development.
- Functional simulation and waveform analysis.

## 🚀 Future Improvements

- Design a parameterized up/down counter.
- Implement an asynchronous reset version.
- Extend the design to 4-bit and 8-bit counters.
- Explore FPGA implementation and hardware verification.

## 👨‍💻 Author

**B.Tech Electronics and Communication Engineering Student**

Interested in:
- VLSI Design
- RTL Design
- Digital Electronics
- Verilog HDL
- ASIC Design
- FPGA Design

---

⭐ If you find this project useful, feel free to star the repository!

