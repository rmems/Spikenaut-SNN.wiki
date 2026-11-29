# Architecture

Spikenaut-SNN is a 16-neuron Leaky-Integrate-and-Fire (LIF) network, clocked
at a nominal 1 kHz (1 ms resolution), designed to learn a compact temporal
representation of machine state from live hardware telemetry. Whether the
shipped weights learned that representation remains an open research question. The repository ships the model
artifact — the weight files and the Q8.8 export contract — plus a thin Rust
package that reads them and a Python verification toolchain.

## Core network

| Spec | Value |
|---|---|
| Neuron model | Leaky-Integrate-and-Fire (LIF) |
| Neurons | 16 |
| Input channels | 16 wide; live exp-025 map uses axons 0–4, axons 5–15 held at zero |
| Weight format | Q8.8 fixed-point |
| Clock | 1 kHz (1 ms tick) |
| Memory footprint | 672 bytes (336 Q8.8 codes) |
| FPGA target | Xilinx Artix-7 xc7a35tcpg236-1 (Digilent Basys3) |

The live weight bank is **exp-025** (Distill sidecar pin, seed 123, 20
epochs). Decay is a uniform Distill keep of 0.85 — every
`parameters_decay.mem` word is `00DA` (0.8515625), so `tau = -dt / ln(decay)`
is 6.21 ms on all 16 units. Thresholds: twelve cells ≈1.60, four cells 0.45
(neurons 6–9). Outgoing Dale is 12:4 (`inhibitory` on neurons 12–15).

The NIR graph built by `src/graph.rs` has three edges:
`Input → Linear → LIF → Output`, with no back edge and fixed thresholds.
`graph::build_lif_graph` returns a 4-node graph. Since #68 (RM-1713),
`load_lif_graph_from_mem_dir` builds the same graph straight from the four
canonical Q8.8 `.mem` files without opening `snn_model.json`, validating
UTF-8, word counts, and decay semantics first; the returned `MemBankGraph`
carries the 48 neuron-major output weights separately for the decision
module.

```mermaid
flowchart LR
    S["5 raw GPU sensors"] --> A["stim::LiveStimAdapter<br/>(frozen min-max, axons 5-15 = 0)"]
    A --> I["Input (16)"]
    subgraph NIR["NIR graph (graph.rs)"]
        I --> L["Linear (16x16 Q8.8 W)"] --> F["LIF (16, decay 0.85)"] --> O["Output (hidden spikes)"]
    end
    M1["snn_model.json"] --> NIR
    M2["*.mem Q8.8 images"] -.->|"load_lif_graph_from_mem_dir"| NIR
    O --> R["decision::score_readout<br/>(48 output weights, 16x3)"]
    R --> D["replay_output_row → Decision<br/>(comfort / temp / power)"]
    M2 --> X["silicon::export_shipped_fpga_image<br/>(checked signed Q8.8)"]
```

The diagram shows data paths the code defines; the crate itself does not
advance a membrane. The Python stepper in `tools/hamming_lif.py` and the
frozen replay command do. See [[Crate-Modules]].

## Membrane update

The bank's front end is analog current. The reference stepper advances the
membrane as:

```text
v = decay * v + W @ stim
```

where `decay` is the per-neuron keep, `W` the 16×16 hidden matrix, and
`stim` the 16-wide analog stim vector (see Front ends below).

## Q8.8 weight format

All `.mem` files use Q8.8 fixed-point: each line is a 4-digit hex value,
`value / 256 = float`. Examples: `0100` → 1.0, `00DA` → 0.8515625,
`00CC` → 0.796875. Negatives are two's complement: `FFF9` → -0.027.

`dataset/merged_v2/` ships five files:

| File | Contents |
|---|---|
| `parameters.mem` | 16 neuron thresholds (Q8.8 hex) |
| `parameters_decay.mem` | 16 decay rates (Q8.8 hex) |
| `parameters_weights.mem` | 16×16 weight matrix (Q8.8 hex) |
| `parameters_output_weights.mem` | Output layer weights (signed Q8.8) |
| `snn_model.json` | Full model definition (float values) |

Caution: `silicon-bridge`'s unsigned `.mem` export path zero-clamps
negatives to 0 — it would destroy the signed inhibitory weights. The crate
now uses `silicon-bridge` 0.3's **checked signed Q8.8** path:
`silicon::export_shipped_fpga_image()` regenerates all four memory images
(336 words) in memory, transposing the readout between the crate's K×N order
and the vault's N×K order, and its contract test matches the committed
`.mem` files byte-for-byte. That is an exact parameter image, not hardware
parity.

## Front ends — the live exp-025 map

The live bank was trained on **five** GPU sensors, held on axons 0–4 with
axons 5–15 exactly zero:

| Axon | Signal |
|---|---|
| 0 | `mem_util_pct` |
| 1 | `power_w` |
| 2 | `gpu_temp_c` |
| 3 | `sm_clock_mhz` |
| 4 | `mem_clock_mhz` |
| 5–15 | unused / held at zero |

**The shipped bank's front end is `stim::LiveStimAdapter`** (analog
current): it takes the five raw sensors, normalizes through the sidecar's
frozen min-max spans (`kinetic::LIVE_RAW_RANGES`, pinned to
`dataset/merged_v2/snn_model.json`), snaps raw samples to binary32, refuses
non-finite readings whole, and returns the 16-wide analog `stim` vector.
It is pinned value-for-value against the Python reference encoder
(`tools/hamming_encode.py` via `tools/live_stim_parity.py`).

Three constructors guard the wrong pairings:

| Constructor | Verdict |
|---|---|
| `TelemetryEncoder::for_shipped_merged_v2` | `Err(LiveMapMismatch)` — deprecated coin CHANNEL_MAP, wrong columns |
| `LiveTelemetryEncoder::for_shipped_merged_v2` | `Err(SpikeModalityMismatch)` — right columns, wrong modality (spikes vs analog) |
| `LiveStimAdapter::for_shipped_merged_v2` | **`Ok`** — the shipped bank's front end |

`tests/telemetry_encoding.rs` pins these refusals (#78, [`2f7dc03`](https://github.com/rmems/Spikenaut-SNN/commit/2f7dc03)):
`only_the_analog_live_adapter_accepts_the_shipped_bank` asserts exactly this
`[false, false, true]` pattern, so adding a fourth constructor or relaxing a
refusal means editing that test on purpose. The deprecated but still `pub`
`CHANNEL_MAP` has its full contents pinned (two channels each for Dnx, Quai,
Qubic, Kaspa, Monero, Ocean, Verus, Thermal, in `TelemetrySource::ALL` order),
and no coin source may share a name with a `LIVE_COLUMNS` entry. A third test
keeps the hazard behind the coin refusal measurable: at idle input the coin
encoder still emits its base rate on axons 5–15, which training held at zero.

`kinetic::LiveKineticFrontEnd` is a host-side kinetic-signals path upstream
of `LiveTelemetryEncoder` (one causal pipeline per live sensor); it is a
spike path, so it is not the shipped bank's front end either. Whether any
kinetic feature earns an axon is the open RAW / KINETIC / HYBRID ablation
(#14). `neuromod_host.rs` keeps a thin `LifNeuron` adapter and adds parallel
`neuromod` 0.7 experiments (`HostNetwork`, a caller-seeded non-negative
R-STDP network, and `HostGifLayer`, a sparse GIF layer). None of them steps
or rewrites the shipped weights.

## Hardware target

Vivado estimates for Basys3: 97 mW total (25 dynamic / 72 static), 1,063 /
20,800 LUTs (5.11%), 1,091 / 41,600 registers, WNS 3.727 ns. **These are
tool estimates, not board-measured** — no RTL, constraints, or reports are
checked into this repository, so they cannot be reproduced from it. Phase C
live smoke on a Basys 3 board passed (a programmed-board heartbeat), but
software↔FPGA spike/action/membrane parity has **not** been measured (#6
stays open).

FPGA loading uses `$readmemh` on the `.mem` files (see the README's
"Loading on FPGA" section for the Verilog snippet).

## Research framing

The program asks whether an event-driven SNN can maintain a useful temporal
representation of an AI system's internal computational state and learn
bounded supervisory behavior, while **deterministic software remains
responsible for hard safety constraints** ("learned systems propose;
deterministic safety rules constrain"). The milestone ladder runs
M0 (data contracts) → M4 (FPGA parity) → M6 (LLM/agent nervous-system
experiment); the program is currently at M0.
