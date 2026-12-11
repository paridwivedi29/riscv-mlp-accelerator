# riscv-mlp-accelerator

**RISC-V hardware extension and MLP accelerator for real-time network anomaly detection at the edge.**

![HLS](https://img.shields.io/badge/HLS-Vitis%202022.2-blue)
![ISA](https://img.shields.io/badge/ISA-RV32I%20%2B%20custom-green)
![FPGA](https://img.shields.io/badge/FPGA-Artix--7%20xc7a100t-orange)
![License](https://img.shields.io/badge/license-MIT-lightgrey)

A pruned, fixed-point MLP inference accelerator built in C++/Vitis HLS and tightly coupled to a 5-stage pipelined RV32I core through custom instructions (opcode `0x7B`). The CPU streams network-flow features to the accelerator and gets back a traffic class (benign vs. anomaly) in about a hundred cycles, with no bus-protocol overhead.

Team capstone, B.Tech ECE, PES University. Guide: Dr. Rajeshwari B.
Team: Aarush Anand, Pari Dwivedi, Pooja M B, Pratham U N.

---

## Highlights

- **Tightly coupled custom instructions** on reserved opcode `0x7B`: `mlpu.invoke`, `mlpu.result`, `mlpu.status`
- **Memory-mapped adapter (`mlp_accel`)** with its own feature and weight memories; weights are loaded once, then inference is repeated
- **Non-blocking invoke + stalling result**: `mlpu.invoke` starts the IP and lets the CPU keep running; `mlpu.result` stalls only Fetch/Decode (`MLPUStall`) until the class is ready
- **HLS MLP IP** (`mlp_inference_top`), fixed-point Q8.8 data path with rounding + saturation
- **Verified at three levels**: HLS C-sim/co-sim, standalone RTL sim with real samples, and full CPU+IP simulation in Vivado xsim
- **Implemented on Artix-7 xc7a100t**, timing met at 100 MHz

---

## Architecture

```
            +---------------------------- RISC-V core (RV32I, 5-stage) ----------------------------+
            |  IF -> ID -> EX -> MEM -> WB        hazard.sv: forwarding, load-use, MLPUStall        |
            +-------------------+-----------------------------------------------------------------+
                                | mlpu.invoke / mlpu.result / mlpu.status (opcode 0x7B)
                         +------v-------+
                         |mlpu_controller|
                         +------+-------+
                                | memory-mapped interface
                         +------v-------+       +-------------------------+
                         |  mlp_accel   | <---> |  HLS MLP IP             |
                         | feature mem  |       |  mlp_inference_top      |
                         | weight mem   |       |  L1 -> L2 -> L3         |
                         | config regs  |       +-------------------------+
                         +--------------+
```

### Custom instructions

| Instruction | Behaviour |
| ----------- | --------- |
| `mlpu.invoke rd, imm, rs` | Starts an inference, non-blocking, returns a handle in `rd` |
| `mlpu.result rd, rs` | Blocks (stalls F/D, never flushes EX) until the predicted class is ready |
| `mlpu.status rd` | Reports accelerator progress |

### Why no AXI

AXI-Lite needs a register transaction per input and output word, which adds roughly 90+ cycles of protocol overhead for a design whose compute takes about 100 cycles. The problem statement asks for low-latency, tightly coupled inference, so the final design uses a dedicated scratchpad plus custom instructions. An AXI version of the IP was also exported for a latency comparison.

---

## Network and datasets

| Dataset | Topology (in-h1-h2-out) |
| ------- | ----------------------- |
| NICA (deployed) | 60-32-16-10, `active_count` = 41 |
| CICIDS2017 | 77-64-32-14 |
| NSL-KDD | binary and multiclass |

The synthesized maximum of the IP is 128-64-32-64. For the deployed model, one of the 10 classes is benign and all others are reported as **ANOMALY**.

---

## Results

| Check | Result |
| ----- | ------ |
| Standalone `mlp_accel` + final IP, 479 real samples | 479/479 match the QAT reference, 467/479 match labels |
| CPU + IP sim, one sample per class | 10/10 PASS |
| Cycles, first inference (includes one-time weight load) | `TODO: confirm final figure` (about 1.4k to 16.7k depending on IP version and memory size) |
| Cycles, later inferences | about 84 to 118 (`TODO: confirm for final IP`) |
| Clock | 100 MHz, timing met |
| Utilization (xc7a100t) | about 20% LUTs (`TODO: add FF / DSP / BRAM`) |
| Power | `TODO` |

---

## Repository structure

```
riscv-mlp-accelerator/
├── hls/            # Vitis HLS sources: mlp_core.cpp, mlp_config.h, weights.h, testbench
├── rtl/            # RISC-V pipeline (top, riscv, controller, datapath, hazard, maindec, imem, dmem)
│                   #   + mlpu_controller.sv, mlp_accel.sv
├── ip/             # exported HLS IP RTL (mlp_inference_top, no-AXI and AXI versions)
├── sim/            # Vivado testbenches + .mem programs (tb_single_flow, multi-flow, mlp_real.mem)
├── sw/             # firmware / assembly demo programs
├── python/         # training, pruning, QAT, fixed-point reference model, mem generation
├── docs/           # block diagram, ISA extension, report, poster
└── README.md
```

---

## Getting started

**Prerequisites:** Vitis HLS 2022.2, Vivado, Python 3 with `numpy`, `torch`, `pandas`.

1. **Train, quantize, export weights** (`python/`, Colab notebook works too). Set `torch.manual_seed(42)` and `np.random.seed(42)` for reproducibility.
2. **Run HLS** in `hls/`: C simulation, synthesis, C/RTL co-sim, export RTL.
3. **Simulate the CPU + IP** in Vivado: add `rtl/`, `ip/`, and a testbench from `sim/`, load the `.mem` program, run behavioral simulation.
4. **Live single-flow demo**: generate `mlp_demo.mem` from a chosen flow, run `tb_single_flow.sv`; the testbench prints NORMAL or ANOMALY.

---

## Design notes and lessons

- **`AP_SAT` is mandatory.** Without saturation, `ap_fixed` wraps silently on overflow and activations collapse. Always use `ap_fixed<W,I,AP_RND,AP_SAT>`.
- **Validate an integer forward pass** that matches the HLS logic before locking weights; float accuracy does not guarantee hardware accuracy.
- **Simulation is not verification.** Synthesis caught missing weight ROM files and a register-file multi-driver problem that simulation hid.
- **`MLPUStall` must not flush Execute**, otherwise the waiting `mlpu.result` is lost.
- **Watch for duplicate HLS files** (`mlp_config.h`, `weights.h`, `mlp_core.cpp`) in different project folders; confirm which copy the compiler actually uses.
- **Testbench end-of-program detection** must wait for the last `mlpu.result` to complete.

---

## Roadmap

- [ ] Simulate the AXI version for the AXI vs. no-AXI latency comparison
- [ ] Multi-flow testbench reporting anomaly/normal per flow
- [ ] FF / DSP / BRAM and power numbers from implementation
- [ ] Activation-sparsity power gating
- [ ] Asymmetric quantization
- [ ] Waveform screenshots and demo video

---

## Reference

Lin, Chang, Huang, *An Efficient and Low-Power MLP Accelerator Supporting Structured Pruning, Sparse Activations and Asymmetric Quantization*, IEEE AICAS 2021.

## Authors

Aarush Anand, Pari Dwivedi, Pooja M B, Pratham U N.

## License

MIT







# RISC-V Hardware Extension and Accelerator for Real-Time Anomaly Detection at the Edge

A fixed-point MLP accelerator (Vitis HLS) tightly coupled to a 5-stage RV32I processor through **three custom instructions** (opcode `0x7B`), a dedicated controller and a memory adapter. **No AXI bus.** Built for real-time network-flow classification on an Artix-7 FPGA.

> B.Tech capstone, Dept. of ECE, PES University (Aug 2025 - Dec 2026)
> Guide: Dr. Rajeshwari B
> Team: Aarush Anand, Pari Dwivedi, Pooja M B, Pratham U N

---

## Highlights

| | |
|---|---|
| Inference latency (NICA, via adapter) | **84 cycles = 0.84 us @ 100 MHz** (IP alone: 80 cycles) |
| Speedup vs software on RV32IM | **~507x** (42,553 cycles in Ripes vs 84) |
| Accuracy (NICA, C-sim, 38,095 samples) | **97.44 %**, macro-F1 **93.81 %** |
| Hardware vs reference | **Bit-exact logits** on all four model configs |
| Full system (XC7A100T) | 27,768 LUTs (43.8 %), 64 DSP, 51 BRAM tiles, timing met @ 100 MHz (WNS 0.099 ns) |
| Est. on-chip power | 0.408 W (Vivado netlist estimate, not board-measured) |
| Retargeting | New dataset = new weight image + runtime config. **No re-synthesis.** |

## Architecture

```
 RISC-V core (RV32I, 5-stage)
   IF -> ID -> EX -> MEM -> WB
        |  mlpu.invoke / mlpu.result / mlpu.status (opcode 0x7B)
        v
 mlpu_controller   decode, start pulse, busy/done, MLPUStall, result writeback
        v
 mlp_accel adapter feature mem, weight mem, config regs (0x1500-0x151C), error checks
        v
 mlp_inference_top (Vitis HLS IP)
   HW normalisation (LIN / LOG, Q8.8, clip +-5.0)
   -> shared 64-lane MAC engine: L1 -> L2 -> L3
   -> argmax -> class index + 2-bit status
```

### Key design decisions

- **Tight coupling, no AXI.** Register-by-register bus transfers cost ~90+ cycles, more than the inference itself. Direct handshakes add only 4 cycles (80 -> 84).
- **Decoupled execution.** `mlpu.invoke` is non-blocking, `mlpu.result` blocks only when the result is needed. `T_decoupled = T_issue + max(T_inf, T_work)`.
- **`MLPUStall` does not flush Execute.** It freezes fetch/decode only, so the waiting `mlpu.result` stays in flight.
- **Q8.8 fixed point, 39-bit accumulator.** Exact accumulation (no intermediate rounding), proven overflow-free for up to 128 inputs. `ap_fixed<16,8,AP_RND,AP_SAT>` for data, `ap_fixed<39,23,AP_TRN,AP_WRAP>` for the accumulator.
- **On-chip normalisation.** Shifts, comparisons and leading-one detection (Mitchell log2). No multipliers or dividers, so the CPU streams raw 32-bit values.
- **Sparse inputs.** Only active features plus row indices are sent (e.g. 41 of 60 rows for NICA).
- **One shared MAC engine, 64 banked weight memories.** R lanes per neuron adapt to layer width.

### Custom instructions

| Instruction | Behaviour |
|---|---|
| `mlpu.invoke rd, imm, rs1` | Start inference, return handle in `rd` (non-blocking) |
| `mlpu.result rd, rs1` | Return predicted class for the handle (stalls until done) |
| `mlpu.status` | Return accelerator state (non-blocking) |

Invalid dimensions or row indices return error code `0x8000023F` instead of a class, then the adapter recovers to idle.

## Supported model limits (synthesised once)

Input rows 128, active entries 128, hidden-1 64, hidden-2 32, outputs 64.

## Results

| Dataset | Model | Task | Accuracy | Macro-F1 | Logits vs reference |
|---|---|---|---|---|---|
| NICA | 60-32-16-10 | 10-class | 97.44 % | 93.81 % | bit-exact (38,095) |
| NSL-KDD binary | 88-24-12-2 | 2-class | 99.80 % | 99.80 % | bit-exact (25,195) |
| NSL-KDD multi | 89-24-12-5 | 5-class | 99.56 % | 86.95 % | bit-exact (25,195) |
| CICIDS2017 | 77-64-32-14 | 14-class | 98.55 % (C-sim, 10,769 subset) | 84.23 % | bit-exact (10,769) |

Per-sample IP latency @ 100 MHz: NSL-KDD 0.69 us, NICA 0.80 us, CICIDS2017 1.64 us. Rare classes (NICA `mitm`, NSL-KDD `u2r`, CICIDS2017 web attacks) pull macro-F1 below accuracy; see the report for per-class tables.

Hardware verification: standalone adapter + IP passes 479/479 vs the QAT model (467/479 vs true labels); CPU test passes 10/10 (one per class); 15-flow demo matches QAT on all 15 flows; error paths tested.

## Repository layout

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
│   └── ip/               # exported HLS RTL (mlp_inference_top)
├── firmware/             # RISC-V assembly + .mem images (single-flow, multi-flow, 15-flow demo)
├── sim/                  # SystemVerilog testbenches (adapter+IP, CPU, single-flow, multi-flow)
└── scripts/              # Vivado / Vitis HLS tcl, helper scripts
```

> Adjust folder names to match what you actually commit.

## Toolchain

Python / PyTorch (Google Colab), Vitis HLS 2022.2, Vivado (xsim + implementation), SystemVerilog, Ripes (software baseline). Target: Artix-7 `xc7a100tcsg324-1`, 10 ns clock.

## Quick start

1. **Train and export** (`training/`): run the master script on a dataset CSV. It produces the float model, the Q8.8 QAT model, and the hardware headers/images.
2. **HLS** (`hls/`): open the project in Vitis HLS 2022.2, run C simulation (plain Run for large test sets), C synthesis, C/RTL co-simulation, then export the RTL IP.
3. **RTL sim** (`sim/`): add `rtl/` sources and a testbench in Vivado, point `$readmemh` at the matching `.mem` files, run behavioural simulation.
4. **Implement**: run synthesis and implementation for `xc7a100tcsg324-1` at 100 MHz.

Keep one canonical copy of config, weight and core files. Duplicate copies across directories caused edits to hit inactive files during development.

## Switching datasets

Retrain, regenerate `weights.h` / normalisation table / runtime dimensions, update the firmware row layout and `.mem` images. The hardware is unchanged. Feature order, units and categorical mappings must match training exactly.

## Limitations and future work

- Power is a Vivado netlist estimate, not measured on a board.
- Software baseline is a Ripes cycle count converted at 100 MHz, not a same-board measurement.
- Next: board bring-up (Nexys A7-100T / Arty A7-100T), UART streaming from a host, full-test-set runs on hardware, fairer comparison to published work using matching protocols, extra benchmarks beyond network traffic.

## Acknowledgements

Guide Dr. Rajeshwari B, Dr. Shikha Tripathi (Chairperson, ECE) and the panel at PES University.
