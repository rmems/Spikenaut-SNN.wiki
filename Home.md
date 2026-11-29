# Spikenaut-SNN Wiki

![A compact sixteen-node spiking network motif receives sensor traces before handing a signal to a generic FPGA silhouette](assets/wiki-cover.png)

*Wiki cover illustration by Codex (OpenAI).*

Spikenaut-SNN is a 16-neuron Leaky-Integrate-and-Fire (LIF) spiking neural
network research artifact designed to model machine state from live hardware
and node telemetry. It targets a Xilinx Artix-7 FPGA (Digilent Basys3).

**This is explicitly not an LLM.** It is a neuromorphic systems project —
spikes, membrane potentials, and fixed-point weights, no transformers or
language modeling.

> **Status:** this is a **research artifact, not a validated supervisor**.
> The shipped weight bank (`dataset/merged_v2/`, exp-025) is not established
> as trained to the stated supervisory task. The three output rows are
> Distill regression channels `(comfort, temp, power)`; `decision::replay_output_row`
> now documents how one scored row becomes a typed shadow decision
> (contract `spikenaut-output-row-v1`, Linear RM-1328), but it does not
> actuate anything and RM-1150's five-wide action list stays unbound.
> FPGA parity is still unmeasured (#6). See the README's *Status — read this
> first* section before relying on any shipped weight.

> [!IMPORTANT]
> **Refreshed by Wiki Keeper (Grok Bot) to main @ `20e442d`.** New pages:
> [[Crate-Modules]], [[Decision-Contract]], [[Frozen-Replay-and-Model-Bank]],
> [[Anticipation-Pilot]]. Code always wins over DeepWiki/Notion.

## Where execution happens

| Path | Role |
|------|------|
| Rust telemetry adapter | [`LiveStimAdapter`](https://github.com/rmems/Spikenaut-SNN/blob/b9da69fe32bcb822190464a7769799590def8099/src/stim.rs) converts the five exp-025 sensors into analog current for the shipped bank. [`LiveTelemetryEncoder`](https://github.com/rmems/Spikenaut-SNN/blob/b9da69fe32bcb822190464a7769799590def8099/src/encode.rs) supplies spikes for consumers that expect them. |
| Rust graph and decision APIs | [`src/graph.rs`](https://github.com/rmems/Spikenaut-SNN/blob/b9da69fe32bcb822190464a7769799590def8099/src/graph.rs) constructs the NIR graph through the hidden-spike output. [`src/decision.rs`](https://github.com/rmems/Spikenaut-SNN/blob/b9da69fe32bcb822190464a7769799590def8099/src/decision.rs) maps an already-scored row or supplied spikes to a typed shadow decision. |
| Offline replay | [`tools/replay_frozen.py`](https://github.com/rmems/Spikenaut-SNN/blob/b9da69fe32bcb822190464a7769799590def8099/tools/replay_frozen.py) selects and verifies the model bank, steps the keep-LIF membrane, and records replay outputs. See [[Frozen-Replay-and-Model-Bank]] for the experiment contract. |

[DeepWiki guide to the runtime and replay paths](https://deepwiki.com/search/d76857a1-2cf2-41da-b92a-ae829b13dde1)

## Pages

- [[Home]] — this index.
- [[Getting-Started]] — prerequisites, build, tests, and the Python tooling.
- [[Architecture]] — the 16-LIF network, Q8.8 weight format, and front ends.
- [[Crate-Modules]] — every module in `src/`, the optional `myelin` / `myelin-cuda` / `training` features, and the dependency set.
- [[Decision-Contract]] — readout row → typed shadow decision (`src/decision.rs`).
- [[Frozen-Replay-and-Model-Bank]] — attested model-bank selection and the offline `tools/replay_frozen.py` shadow replay.
- [[Anticipation-Pilot]] — the GPU temperature/power forecasting experiment under `tools/anticipation/`.
- [[Glossary]] — key terms used across this wiki and the repository.

Canonical source of truth is the repository itself
([github.com/rmems/Spikenaut-SNN](https://github.com/rmems/Spikenaut-SNN));
anything here that disagrees with the README or the code is wrong.
