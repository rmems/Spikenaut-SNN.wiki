# Spikenaut-SNN Wiki

![Banner](images/banner.jpg)

Spikenaut-SNN is a 16-neuron Leaky-Integrate-and-Fire (LIF) spiking neural
network research artifact: a compact temporal model of machine state built
from live hardware and node telemetry, targeting a Xilinx Artix-7 FPGA
(Digilent Basys3).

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
