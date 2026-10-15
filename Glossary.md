# Glossary

Terms used across this wiki and the Spikenaut-SNN repository. When a term
means something different here than in the general SNN literature, this page
wins.

- **SNN** — Spiking neural network. Communicates via discrete spike events
  rather than continuous activations.
- **LIF** — Leaky-Integrate-and-Fire neuron. A neuron that integrates
  incoming current into a membrane potential `v`, leaks by a decay factor
  each tick (`v = decay * v + W @ stim`), fires a spike when `v` crosses its
  threshold, then resets.
- **Bank** — A shipped set of weight artifacts. The live bank is **exp-025**
  under `dataset/merged_v2/`; it replaced the older linear-ramp bank
  (tracked in issue #2).
- **Q8.8** — Fixed-point format used for all `.mem` weight files: 8 integer
  bits + 8 fractional bits, stored as 4-digit hex per line, float value =
  code / 256. Negatives are two's complement.
- **Front end** — The adapter that turns raw sensor readings into the
  stimulus the network consumes. The shipped bank's front end is
  `stim::LiveStimAdapter` (analog current).
- **Live map** — The five legal GPU sensors on axons 0–4
  (`mem_util_pct`, `power_w`, `gpu_temp_c`, `sm_clock_mhz`,
  `mem_clock_mhz`) with axons 5–15 held at zero. Game-blind: no game-id or
  title channels.
- **Analog current** — The modality the shipped bank was trained on: the
  `stim` vector is a real-valued current (`v = decay * v + W @ stim`), not
  a spike train. Rate-coding the same sensors changes the input distribution
  and is refused by the adapter.
- **Rate encoder** — Turns a signal into a spike train whose firing rate
  encodes magnitude (e.g. `LiveTelemetryEncoder`). Correct for
  spike-consuming consumers such as the FPGA path, but the wrong modality
  for the shipped bank.
- **Dale** — Dale's principle: neurons are either excitatory or inhibitory.
  The live bank has outgoing Dale 12:4 — neurons 12–15 are marked
  `inhibitory` on the readout.
- **Decay / keep** — The per-tick membrane leak. The live bank uses a
  uniform Distill keep of 0.85 (all `00DA`), giving `tau = -dt / ln(decay)` =
  6.21 ms at `dt = 1 ms`.
- **NIR** — Neuromorphic Intermediate Representation. The standard
  interchange graph format produced by `graph::build_lif_graph` (crate
  `nir-rs`), letting the model leave the repository in a standard form.
- **Hamming (holdout)** — The published float-vs-Q8.8 measurement:
  per-tick spike Hamming (%) between the JSON float model and the Q8.8
  `.mem` export on the holdout, via the keep-LIF stepper
  (`tools/measure_hamming.py`). Reported as a measurement, not a pass/fail
  gate. Live bank: k=none **14.960%**, k=4 **49.095%**.
- **keep-LIF** — The standard-library Python stepper in
  `tools/hamming_core.py` that steps the shipped weights through a membrane
  for the Hamming measurement. The only place in the repository that steps
  *these weights* through a membrane.
- **E-prop / OTTT** — Learning rules recorded in the training provenance
  (E-prop = eligibility propagation, OTTT = online training through time).
  Externally reported; no learning rule is implemented in this repository.
- **Reward-modulated STDP** — A learning rule named in an earlier revision of
  the model card. It disagrees with the E-prop/OTTT record; the conflict is
  unresolved and recorded as-is in the provenance.
- **Distill sidecar** — `SynapticDistill.jl`, the training sidecar that wrote
  the `.mem` artifacts (pin `a1fa491`). Not a Cargo dependency; this
  repository does not run it.
- **FPGA parity** — Software↔FPGA agreement on spikes, actions, membrane
  potentials, and quantization error. Not yet measured (issue #6 stays
  open); distinct from the Phase C live-smoke heartbeat that passed.
- **Decision contract** — `spikenaut-output-row-v1` in `src/decision.rs`
  (Linear RM-1328): one scored `(comfort, temp, power)` row → argmax with
  lowest-index ties → `Propose` or `Abstain`, failing closed on malformed
  rows. It is a software replay path, not an actuator, and RM-1150's
  `ALLOW/WARN/THROTTLE/PAUSE/YIELD_GPU` list stays unbound. A Hamming pass
  threshold (issue #20) is still open. See [[Decision-Contract]].
- **Interoception** — The research program's name for the idea: an
  artificial nervous system that senses an AI system's *internal*
  computational state (telemetry) rather than the external world.
- **Milestones (M0–M6)** — The program ladder: M0 data contracts → M1
  Machine Interoception Benchmark → M2 distillation → M3 bounded online
  adaptation → M4 FPGA parity → M5 assisted supervisor under the hard Rust
  shield → M6 LLM/coding-agent nervous-system experiment.
