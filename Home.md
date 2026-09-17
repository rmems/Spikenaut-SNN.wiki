# Spikenaut-SNN Wiki

Spikenaut-SNN is a 16-neuron Leaky-Integrate-and-Fire (LIF) spiking neural
network research artifact: a compact temporal model of machine state built
from live hardware and node telemetry, targeting a Xilinx Artix-7 FPGA
(Digilent Basys3).

**This is explicitly not an LLM.** It is a neuromorphic systems project —
spikes, membrane potentials, and fixed-point weights, no transformers or
language modeling.

> **Status:** this is a **research artifact, not a validated supervisor**.
> The shipped weight bank (`dataset/merged_v2/`, exp-025) is not established
> as trained to the stated supervisory task, and there is no decision
> contract for the three output rows. See the README's *Status — read this
> first* section before relying on any shipped weight.

## Pages

- [[Home]] — this index.
- [[Getting-Started]] — prerequisites, build, tests, and the Python tooling.
- [[Architecture]] — the 16-LIF network, Q8.8 weight format, and front ends.
- [[Glossary]] — key terms used across this wiki and the repository.

Canonical source of truth is the repository itself
([github.com/rmems/Spikenaut-SNN](https://github.com/rmems/Spikenaut-SNN));
anything here that disagrees with the README or the code is wrong.
