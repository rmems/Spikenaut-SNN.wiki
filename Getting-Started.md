# Getting Started

## Prerequisites

- **Rust toolchain 1.98.1.** `rust-toolchain.toml` pins `channel = "1.98.1"`
  (with `rustfmt` and `clippy` components), so a rustup-managed setup picks
  it up automatically. The crate uses edition 2024 and declares
  `rust-version = "1.98.1"` in `Cargo.toml`.
- **Python 3.11** (the CI version). Top-level `tools/*.py` use the
  **standard library only**. The anticipation tests need NumPy and pytest
  (`tools/anticipation/requirements-test.txt`); acquisition needs CUDA
  PyTorch and plots need Matplotlib. Run Python tests with
  `python -m pytest -q` (`pytest.ini` is checked in).
- `git`, and optionally Vivado + a Digilent Basys3 if you want to follow the
  FPGA path (see [[Architecture]]).

## Clone

```sh
git clone https://github.com/rmems/Spikenaut-SNN.git
cd Spikenaut-SNN
```

The repository is public; no credentials are required.

## Build and test (Rust)

```sh
cargo build
cargo test
```

The crate is `spikenaut-snn` (v0.1.0, dual MIT/Apache-2.0, `publish = false`).
Its runtime dependencies all resolve from crates.io: `nir-rs 0.4.4`,
`axon-encoder 0.5`, `kinetic-signals 0.4`, `neuromod 0.7`,
`limbic-critic 0.3`, `synaptic-wiring 0.3`, `corpus-ipc 0.1` (default
features off), `silicon-bridge 0.3` (default features off, so no UART), plus
optional `plasticity-lab 0.2.1` with a `neuromod 0.6` alias (`training`
feature) and `myelin-accelerator =0.2.0` (`myelin` / `myelin-cuda`
features). The `nir-rs` `hdf5` feature is deliberately left off, and
`tests/nir_graph.rs` asserts the exact runtime dependency set. Optional
features:

```sh
cargo test --locked --features training   # plasticity-lab host experiment
cargo test --locked --features myelin     # CPU-safe myelin-accelerator stub
cargo run --example myelin_timing --features myelin-cuda   # needs CUDA sm_120
```

Note what the crate does **not** do: it does not run the network.
`Neuron::membrane_potential` is decoded and never advanced, and
`stim::LiveStimAdapter` builds the input the network would eat but does not
step it. The documented exception is the Python Hamming harness
(`tools/measure_hamming.py`), which steps weights through a keep-LIF
stepper in `tools/hamming_core.py`.

## Load the model (Rust)

From the crate-level example in `src/lib.rs`:

```rust
use spikenaut_snn::graph::{self, INPUT_NODE, LIF_NODE, LINEAR_NODE, OUTPUT_NODE};
use spikenaut_snn::model::{NEURON_COUNT, SnnModel};

let model = SnnModel::load_default()?;
assert_eq!(model.len(), NEURON_COUNT);

let nir = graph::build_lif_graph(&model)?;
assert_eq!(nir.len(), 4);
```

`SnnModel::load_default()` reads the shipped `dataset/merged_v2/`
artifacts; `graph::build_lif_graph` lifts them into a Neuromorphic
Intermediate Representation (NIR) graph of 4 nodes.

## Python tooling

All scripts under `tools/` run with stdlib-only Python 3:

| Script | Purpose |
|---|---|
| `tools/verify_q88.py` | Q8.8 encoding verifier for the `.mem` files |
| `tools/measure_hamming.py` | float-vs-Q8.8 Hamming holdout measurement (CLI; `--self-test` proves it can fail) |
| `tools/live_stim_parity.py` | Cross-language pin for the analog stim contract: reference encoder vs `src/stim.rs` over shared fixtures |
| `tools/live_stim_pin.py` | The pin itself |
| `tools/live_stim_selftest.py` | Self-test for the pin |

```sh
python3 tools/verify_q88.py
python3 tools/measure_hamming.py --self-test
python3 tools/live_stim_selftest.py
```

Fixtures live in `tools/fixtures/live_stim/` (`reading.jsonl`,
`expected_stim.json`) and are read by both `live_stim_parity.py` and the
Rust integration test `tests/live_stim.rs`.

## Next steps

- [[Architecture]] — what the 16 neurons, Q8.8 weights, and NIR graph are,
  and which front end to use for the shipped bank.
- [[Glossary]] — terms like *bank*, *front end*, *Dale*, and *keep-LIF*.
