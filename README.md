# AXI_project — Parameterized Vedic-MAC Hardware Accelerator

Parameterized Verilog RTL implementation of a Multiply-Accumulate (MAC) unit and multi-channel MAC array designed for quantized neural network inference. The datapath combines a recursive Vedic multiplier, Carry-Select Adder building blocks, overflow detection, and a piecewise-linear fixed-point Sigmoid activation unit.

## Repository Structure

| File | Module(s) | Description |
| --- | --- | --- |
| `mac_unit.v` | `mac_unit` | Parameterized MAC unit (`DATA_WIDTH=8`, `ACCUM_WIDTH=32`, `OUTPUT_WIDTH=16`, `FRAC_BITS=11`) with synchronous accumulation, `clear_acc`, `valid`, and `overflow` flags. |
| `mac_array.v` | `mac_array` | Parallel array of `NUM_CHANNELS` (default `4`) independent `mac_unit` instances. |
| `vedic_mult.v` | `vedic_mult` | Recursive `WIDTH`-bit Vedic multiplier (decomposed down to `2x2` blocks). |
| `vedic_2x2.v` | `vedic_2x2` | Base 2×2 Vedic multiplier block. |
| `sqrt_csla.v` | `sqrt_csla` | 16-bit Square-Root Carry-Select Adder (`2-3-4-5-2` bit grouping). |
| `rca.v` | `rca` | Parameterized Ripple-Carry Adder. |
| `bac.v` | `bec` | Parameterized Binary-to-Excess-1 Converter (`in + 1'b1`). |
| `sigmoid_activation.v` | `sigmoid_activation` | Piecewise-linear fixed-point Sigmoid approximation clamping outside `[-4, +4]`. |
| `mac_tb.v` | `tb`, `multi_width_test_runner` | Self-checking testbench covering corner cases, powers of two, sequential/random vectors, accumulation, clear, overflow, and Sigmoid activation. |
| `results.log` | — | QuestaSim 2021.1 simulation transcript (`161 / 161` tests passed). |

## Architecture Highlights

- **Multiplier (`vedic_mult`):** Recursively splits `N`-bit operands into four `(N/2)`-bit sub-multiplications down to `vedic_2x2` base units.
- **Accumulator & Control (`mac_unit`):** Accumulates `2*DATA_WIDTH`-bit products into an `ACCUM_WIDTH`-bit register with single-cycle `clear_acc`, registered `valid`, and sticky `overflow` status.
- **Activation (`sigmoid_activation`):** Approximates Sigmoid in fixed-point (`WIDTH=16`, `FRAC_BITS=11`) using threshold saturation (`0` below `-4`, all-ones above `+4`, linear `0.5 + x/8` in between).
- **Parallelism (`mac_array`):** Instantiates `NUM_CHANNELS` MAC lanes via a `generate` loop for multi-channel execution.

## Simulation (QuestaSim / ModelSim)

Compile and run the testbench from the repository root:

```sh
vlib work
vlog vedic_2x2.v vedic_mult.v rca.v bac.v sqrt_csla.v sigmoid_activation.v mac_unit.v mac_array.v mac_tb.v
vsim -c -do "run -all; quit" work.tb
```

Running `work.tb` executes the 8-bit MAC verification suite (`161` test cases across arithmetic, accumulation, overflow, and activation checks) and dumps waveforms to `mac_unit.vcd`.

## Related Software Model

A companion TensorFlow/Keras MNIST training and 8-bit quantization flow (`784 → 128 → 10` MLP in `SW_MODEL/model.py`, exporting `.hex`/`.mem` weights and biases) pairs with this hardware accelerator.
