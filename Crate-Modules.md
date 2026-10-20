<!-- Written by Wiki Keeper (Grok Bot) from src/lib.rs, Cargo.toml and src/*.rs at main @ 20e442d. -->

# Crate Modules

`spikenaut-snn` 0.1.0 (`publish = false`, edition 2024, MSRV 1.98.1). Every module below is declared in `src/lib.rs`; the crate root re-exports their main types.

| Module | Feature | What it does |
| :--- | :--- | :--- |
| `model` | — | Loads the shipped `merged_v2` model (`SnnModel`, `Neuron`, `MERGED_V2_PROVENANCE`, `quantize_q8_8`). |
| `graph` | — | Builds the `Input → Linear → LIF → Output` NIR graph (`build_lif_graph`, `load_default_lif_graph`, `load_lif_graph_from_mem_dir` → `MemBankGraph`, `Provenance`). |
| `mem` | — | Strict Q8.8 `.mem` bank reader (`Q88MemBank`, `MEM_BANK_FILENAMES`, `MemBankError`). |
| `json` | — | Model JSON parsing helpers. |
| `encode` | — | Live 5-column rate encoder (`LiveTelemetryEncoder`, `LIVE_COLUMNS`) and the deprecated coin `TelemetryEncoder` / `CHANNEL_MAP`; both refuse the shipped bank. |
| `stim` | — | `LiveStimAdapter`, the shipped bank's analog front end. |
| `kinetic` | — | `LiveKineticFrontEnd` / `KineticPipeline`: kinetic-signals features upstream of the live rate encoder. |
| `neuromod_host` | — | `HostLif` adapter plus neuromod 0.7 experiments `HostNetwork` (seeded non-negative R-STDP) and `HostGifLayer` (sparse GIF). |
| `critic` | — | `HostCritic`: checked TD modulators from `limbic-critic`, copied into neuromod. |
| `wiring` | — | `ExperimentalDaleMesh` / `DaleMeshConfig`: deterministic 12:4 Dale recurrent topology proposal from `synaptic-wiring`. |
| `ipc` | — | Validated, versioned `corpus-ipc` messages (`spike_message`, `stimulus_message`, `neuromodulator_message`), no transport. |
| `silicon` | — | `export_shipped_fpga_image()`: checked signed Q8.8 export of all four FPGA images via `silicon-bridge`. |
| `decision` | — | Readout row → typed shadow decision. See [[Decision-Contract]]. |
| `training` | `training` | `HostTrainingSession`: plasticity-lab 0.2.1 over a same-shape neuromod 0.6 bank. |
| `myelin` | `myelin` / `myelin-cuda` | Optional `myelin-accelerator` 0.2.0 consumer; CPU-safe stub by default, real `sm_120` launches with `myelin-cuda`. |

None of the experiment modules (`neuromod_host`, `critic`, `wiring`, `ipc`, `training`, `myelin`) executes or rewrites the shipped signed bank, Distill, or FPGA artifacts. `silicon` is the one deployment boundary, and it only regenerates parameter images.

```mermaid
flowchart TD
    subgraph Shipped["Shipped artifact path"]
        model --> graph_mod["graph"]
        mem --> graph_mod["graph"]
        stim --> graph_mod["graph"]
        graph_mod["graph"] --> decision
        mem --> silicon
    end
    subgraph Experiments["Host-side experiments (never touch exp-025)"]
        kinetic --> encode
        neuromod_host
        critic --> neuromod_host
        wiring
        ipc
        training
        myelin
    end
```

## myelin feature notes

The `myelin` feature pins `myelin-accelerator = "=0.2.0"` from crates.io without its `cuda` feature, so the default build needs no toolkit or GPU. Weighted LIF has no high-level wrapper in myelin v0.2.0 and its raw symbols need a direct `cust` launch, which this crate does not depend on, so raw LIF launches are out of scope. Gaps and numerical contracts are recorded in `docs/MYELIN_COMPATIBILITY.md`; the timing example is `examples/myelin_timing.rs`.
