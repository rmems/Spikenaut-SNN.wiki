<!-- Written by Wiki Keeper (Grok Bot) from tools/anticipation/ and docs/anticipation/ at main @ 20e442d. -->

# Anticipation Pilot

Added by #64. This experiment forecasts changes in observed GPU temperature and power at one and five seconds from five inputs: VRAM occupancy (MiB), GPU power (W), GPU temperature (°C), graphics clock (MHz), and memory clock (MHz). The exp-025 bank is lineage only; its inputs and task don't support a direct comparison.

`tools/anticipation/` holds the pieces: `campaign.py` (acquisition runner around the `gaming-telemetry` collector), `hermes_campaign.py` and the `ollama_*` / `hermes_*` modules (a Hermes/Ollama agent-workload variant that verifies agent-written Python inside Bubblewrap), `train.jl` (Julia training against SynapticDistill), `evaluate.py`, `report.py`, and `plot.py`. The binding protocol is `docs/anticipation/campaign-spec.md`: 12 sessions fixed before acquisition (1–6 train, 7–9 validate, 10–12 test), at least 500 eligible examples per session, and a failed capture yields an incomplete campaign rather than a reassigned split.

Recorded outcome: both completed campaigns (controlled compute on 2026-09-21 and maximum-context Hermes/Ollama) finished all 12 recordings and six SNN training runs, and neither met the predeclared improvement criterion. Their captures and checkpoints stay as local artifacts, not in the repo.

CI runs the Python side with `python -m pytest -q` using `tools/anticipation/requirements-test.txt` (NumPy and pytest); the Julia test is `tools/anticipation/test_train.jl`.
