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
