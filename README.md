# riscv-mlp-accelerator

**RISC-V hardware extension and MLP accelerator for real-time network anomaly detection at the edge.**

![HLS](https://img.shields.io/badge/HLS-Vitis%202022.2-blue)
![ISA](https://img.shields.io/badge/ISA-RV32I%20%2B%20custom-green)
![FPGA](https://img.shields.io/badge/FPGA-Artix--7%20xc7a100t-orange)
![License](https://img.shields.io/badge/license-MIT-lightgrey)

A pruned, fixed-point MLP inference accelerator built in C++/Vitis HLS and tightly coupled to a 5-stage pipelined RV32I core through three custom instructions (opcode `0x7B`). The CPU streams network-flow features to the accelerator and gets back a traffic class (benign vs. anomaly) in 84 cycles (0.84 µs at 100 MHz), with no bus-protocol overhead.

B.Tech capstone, Dept. of ECE, PES University (Aug 2025 - Dec 2026)
Guide: Dr. Rajeshwari B
Team: Aarush Anand, Pari Dwivedi, Pooja M B, Pratham U N

---

## Highlights

| | |
|---|---|
| Inference latency (NICA, via adapter) | **84 cycles = 0.84 µs @ 100 MHz** (IP alone: 80 cycles) |
| Speedup vs software on RV32IM | **~507x** (42,553 cycles in Ripes vs 84) |
| Accuracy (NICA, C-sim, 38,095 samples) | **97.44 %**, macro-F1 **93.81 %** |
| Hardware vs reference | **Bit-exact logits** on all four model configs |
| Full system (XC7A100T) | 27,768 LUTs (43.8 %), 64 DSP, 51 BRAM tiles, timing met @ 100 MHz (WNS 0.099 ns) |
| Est. on-chip power | 0.408 W (Vivado netlist estimate, not board-measured) |
| Retargeting | New dataset = new weight image + runtime config. **No re-synthesis.** |

- **Tightly coupled custom instructions** on reserved opcode `0x7B`: `mlpu.invoke`, `mlpu.result`, `mlpu.status`
- **Memory-mapped adapter (`mlp_accel`)** with its own feature and weight memories; weights are loaded once, then inference is repeated
- **Non-blocking invoke, stalling result**: `mlpu.invoke` starts the IP and lets the CPU keep running; `mlpu.result` stalls only Fetch/Decode (`MLPUStall`) until the class is ready
- **HLS MLP IP** (`mlp_inference_top`) with a fixed-point Q8.8 data path, rounding and saturation
- **Verified at three levels**: HLS C-sim/co-sim, standalone RTL sim with real samples, and full CPU+IP simulation in Vivado xsim

---

## Architecture

```
            +---------------------------- RISC-V core (RV32I, 5-stage) ----------------------------+
            |  IF -> ID -> EX -> MEM -> WB        hazard.sv: forwarding, load-use, MLPUStall        |
            +-------------------+-----------------------------------------------------------------+
                                | mlpu.invoke / mlpu.result / mlpu.status (opcode 0x7B)
                         +------v--------+
                         |mlpu_controller|  decode, start pulse, busy/done, MLPUStall, writeback
                         +------+--------+
                                | memory-mapped interface
                         +------v-------+       +-----------------------------------------+
                         |  mlp_accel   | <---> |  HLS MLP IP: mlp_inference_top          |
                         | feature mem  |       |  HW normalisation (LIN / LOG, Q8.8)     |
                         | weight mem   |       |  shared 64-lane MAC engine: L1->L2->L3  |
                         | config regs  |       |  argmax -> class index + 2-bit status   |
                         +--------------+       +-----------------------------------------+
```

### Custom instructions

| Instruction | Behaviour |
| ----------- | --------- |
| `mlpu.invoke rd, imm, rs1` | Starts an inference, non-blocking, returns a handle in `rd` |
| `mlpu.result rd, rs1` | Returns the predicted class for the handle; stalls F/D (never flushes EX) until it is ready |
| `mlpu.status rd` | Returns accelerator state, non-blocking |

Invalid dimensions or row indices return error code `0x8000023F` instead of a class, then the adapter recovers to idle.

### Key design decisions

- **Tight coupling, no AXI.** AXI-Lite needs a register transaction per input and output word, adding roughly 90+ cycles of protocol overhead to a design whose compute takes about 80 cycles. Direct handshakes add only 4 cycles (80 → 84). An AXI version of the IP was also exported for a latency comparison.
- **Decoupled execution.** `mlpu.invoke` is non-blocking and `mlpu.result` blocks only when the result is needed, so `T_decoupled = T_issue + max(T_inf, T_work)`.
- **`MLPUStall` does not flush Execute.** It freezes fetch/decode only, so the waiting `mlpu.result` stays in flight.
- **Q8.8 fixed point, 39-bit accumulator.** Exact accumulation with no intermediate rounding, proven overflow-free for up to 128 inputs. `ap_fixed<16,8,AP_RND,AP_SAT>` for data, `ap_fixed<39,23,AP_TRN,AP_WRAP>` for the accumulator.
- **On-chip normalisation.** Shifts, comparisons and leading-one detection (Mitchell log2), with no multipliers or dividers, so the CPU streams raw 32-bit values.
- **Sparse inputs.** Only active features plus row indices are sent (e.g. 41 of 60 rows for NICA).
- **One shared MAC engine, 64 banked weight memories.** R lanes per neuron adapt to layer width.

### Supported model limits (synthesised once)

Input rows 128, active entries 128, hidden-1 64, hidden-2 32, outputs 64.

---

## Results

| Dataset | Model (in-h1-h2-out) | Task | Accuracy | Macro-F1 | Logits vs reference |
|---|---|---|---|---|---|
| NICA (deployed) | 60-32-16-10 | 10-class | 97.44 % | 93.81 % | bit-exact (38,095) |
| NSL-KDD binary | 88-24-12-2 | 2-class | 99.80 % | 99.80 % | bit-exact (25,195) |
| NSL-KDD multi | 89-24-12-5 | 5-class | 99.56 % | 86.95 % | bit-exact (25,195) |
| CICIDS2017 | 77-64-32-14 | 14-class | 98.55 % (C-sim, 10,769 subset) | 84.23 % | bit-exact (10,769) |

Per-sample IP latency @ 100 MHz: NSL-KDD 0.69 µs, NICA 0.80 µs, CICIDS2017 1.64 µs. Rare classes (NICA `mitm`, NSL-KDD `u2r`, CICIDS2017 web attacks) pull macro-F1 below accuracy; see the report for per-class tables. For the deployed NICA model, one of the 10 classes is benign and all others are reported as **ANOMALY**.

**Hardware verification**
- Standalone adapter + IP: 479/479 match the QAT model (467/479 match true labels)
- CPU + IP simulation: 10/10 pass (one sample per class)
- 15-flow demo matches QAT on all 15 flows
- Error paths tested

---

## Repository structure

```
riscv-mlp-accelerator/
├── README.md
├── docs/                 # final report (PDF), poster, block diagrams
├── training/             # PyTorch / Colab: preprocessing, float + QAT training, export
├── hls/                  # Vitis HLS 2022.2 source: mlp_inference_top, config headers, csim testbench
│   └── export/           # weights.h, test_data.h, normalisation table (generated)
├── rtl/
│   ├── cpu/              # riscv.sv, datapath.sv, controller.sv, maindec.sv, hazard.sv, imem.sv, dmem.sv, top.sv
│   ├── mlpu/             # mlpu_controller, mlp_accel adapter
│   └── ip/               # exported HLS RTL (mlp_inference_top, no-AXI and AXI versions)
├── firmware/             # RISC-V assembly + .mem images (single-flow, multi-flow, 15-flow demo)
├── sim/                  # SystemVerilog testbenches (adapter+IP, CPU, single-flow, multi-flow)
└── scripts/              # Vivado / Vitis HLS tcl, helper scripts
```

---

## Toolchain

Python / PyTorch (Google Colab), Vitis HLS 2022.2, Vivado (xsim + implementation), SystemVerilog, Ripes (software baseline).
Target: Artix-7 `xc7a100tcsg324-1`, 10 ns clock.

## Getting started

**Prerequisites:** Vitis HLS 2022.2, Vivado, Python 3 with `numpy`, `torch`, `pandas`.

1. **Train, quantize, export** (`training/`): run the master script on a dataset CSV. It produces the float model, the Q8.8 QAT model, and the hardware headers/images. Set `torch.manual_seed(42)` and `np.random.seed(42)` for reproducibility.
2. **HLS** (`hls/`): open the project in Vitis HLS 2022.2, run C simulation (plain Run for large test sets), C synthesis, C/RTL co-simulation, then export the RTL IP.
3. **RTL sim** (`sim/`): add `rtl/` sources and a testbench in Vivado, point `$readmemh` at the matching `.mem` files, load the program, and run behavioural simulation.
4. **Live single-flow demo**: generate `mlp_demo.mem` from a chosen flow and run `tb_single_flow.sv`; the testbench prints NORMAL or ANOMALY.
5. **Implement**: run synthesis and implementation for `xc7a100tcsg324-1` at 100 MHz.

### Switching datasets

Retrain, regenerate `weights.h`, the normalisation table and runtime dimensions, then update the firmware row layout and `.mem` images. The hardware is unchanged. Feature order, units and categorical mappings must match training exactly.

---

## Design notes and lessons

- **`AP_SAT` is mandatory on data types.** Without saturation, `ap_fixed` wraps silently on overflow and activations collapse.
- **Validate an integer forward pass** that matches the HLS logic before locking weights; float accuracy does not guarantee hardware accuracy.
- **Simulation is not verification.** Synthesis caught missing weight ROM files and a register-file multi-driver problem that simulation hid.
- **`MLPUStall` must not flush Execute**, otherwise the waiting `mlpu.result` is lost.
- **Keep one canonical copy** of `mlp_config.h`, `weights.h` and the core files. Duplicates across project folders caused edits to hit inactive files; confirm which copy the compiler actually uses.
- **Testbench end-of-program detection** must wait for the last `mlpu.result` to complete.

---

## Limitations and future work

- Power is a Vivado netlist estimate, not measured on a board.
- The software baseline is a Ripes cycle count converted at 100 MHz, not a same-board measurement.

**Roadmap**

- [ ] Board bring-up (Nexys A7-100T / Arty A7-100T) with UART streaming from a host
- [ ] Full-test-set runs on hardware
- [ ] Simulate the AXI version for the AXI vs. no-AXI latency comparison
- [ ] Fairer comparison to published work using matching protocols; extra benchmarks beyond network traffic
- [ ] Activation-sparsity power gating
- [ ] Asymmetric quantization
- [ ] Waveform screenshots and demo video

---

## Reference

Lin, Chang, Huang, *An Efficient and Low-Power MLP Accelerator Supporting Structured Pruning, Sparse Activations and Asymmetric Quantization*, IEEE AICAS 2021.

## Authors

Aarush Anand, Pari Dwivedi, Pooja M B, Pratham U N.

## Acknowledgements

Guide Dr. Rajeshwari B, Dr. Shikha Tripathi (Chairperson, ECE) and the panel at PES University.

## License

MIT
