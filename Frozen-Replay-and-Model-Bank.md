<!-- Written by Wiki Keeper (Grok Bot) from tools/replay_frozen.py, tools/replay_core.py, tools/model_bank*.py and dataset/merged_v2/model_bank.json at main @ 20e442d. -->

# Frozen Replay and Model Bank

## Attested model bank (#56)

`dataset/merged_v2/model_bank.json` registers the shipped checkpoint. `tools/model_bank.py` (with `model_bank_io.py`, `model_bank_fields.py`, and friends) verifies an entry's digest before it can be selected, and consumers use the digest-verified checkpoint bytes rather than re-reading the file. `tools/verify_model_bank.py` and `tools/model_bank_selftest.py` check it; fixtures under `tools/fixtures/model_bank/` cover a valid bank, a tampered checkpoint, and an unsupported version. The entry's `feature_map_id` and `output_contract_id` must match the implemented contracts.

## Offline shadow replay (RM-1692, #61)

`tools/replay_frozen.py` composes, in order: attested model-bank selection, the exp-025 five-sensor analog encoder (`hamming_encode.py`, frozen min-max lineage `74acdd0f`), the reference keep-LIF stepper (`hamming_lif.py`, membrane reset at each `episode_id` boundary), and the shipped readout (`decision_core.py` `replay_output_row`). Argmax over `comfort` / `temp` / `power` is a diagnostic, not a validated supervisory policy.

```bash
# Method fixture (synthetic committed rows; not measured hardware):
python3 tools/replay_frozen.py

# Real-session qualification on explicit paths:
python3 tools/replay_frozen.py \
    --jsonl PATH/state_telemetry.jsonl --split test \
    --split-manifest PATH/splits.json --out-dir out/
```

Outputs (default `replay_out/`): `trace.jsonl` (one object per step, including the names of missing sensors) and `manifest.json` (checkpoint and input digests, contract identifiers, configuration, source revision, trace digest). Neither has wall-clock fields, so both are byte-identical across runs on the same inputs.

A missing or `null` live column encodes to 0 and is named in `missing`; `--missing-policy reject` refuses such rows instead. Unset knobs come from the checkpoint (`k` from its `k_wta`, `--i-drive` from `exp023_knobs.I_DRIVE`). Path confinement is tested in `tests/test_path_confinement.py`.

```mermaid
flowchart LR
    MB["model_bank.json + checkpoint"] -->|"digest verify"| SEL["model_bank.py select"]
    J["state_telemetry.jsonl"] --> ENC["hamming_encode.py<br/>(5-sensor analog)"]
    SEL --> LIF["hamming_lif.py keep-LIF"]
    ENC --> LIF
    LIF --> DEC["decision_core.replay_output_row"]
    DEC --> T["trace.jsonl"]
    DEC --> M["manifest.json"]
```
