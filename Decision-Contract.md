<!-- Written by Wiki Keeper (Grok Bot) from src/decision.rs and tools/decision_core.py at main @ 20e442d. -->

# Decision Contract

`src/decision.rs` (Linear RM-1328) is the pure software replay path from one readout score row to a typed shadow-policy decision. It does not actuate the host. A Python twin lives in `tools/decision_core.py`, with parity checked by `tools/decision_parity.py` and pinned by `tools/decision_pin.py`.

## Constants

| Constant | Value |
| :--- | :--- |
| `CONTRACT_ID` | `"spikenaut-output-row-v1"` |
| `OUTPUT_WIDTH` | `3` |
| `OUTPUT_WEIGHT_COUNT` | `NEURON_COUNT * OUTPUT_WIDTH` (48) |
| `SHIPPED_VOCABULARY` | `["comfort", "temp", "power"]` (Distill regression rows, `HeadChannel`) |

`SupervisorAction` (`ALLOW`, `WARN`, `THROTTLE`, `PAUSE`, `YIELD_GPU`) is documented as RM-1150's vocabulary but deliberately not bound to the three-wide head; mapping one onto the other would be a guess.

## Functions

| Function | Input | Behavior |
| :--- | :--- | :--- |
| `decide(row, &DecisionConfig)` | scored row + config | Argmax with lowest-index ties; returns `Decision { kind, diagnostics }`. |
| `replay_output_row(row)` | one scored row | `decide` with `DecisionConfig::shipped()`. |
| `score_readout(..)` | neuron-major weights + spikes | Sums the readout; refuses overflowing sums. |
| `replay_tick(neuron_major, spikes)` | weights + one tick of spikes | `score_readout` then `replay_output_row`. |

`DecisionKind` is `Propose` or `Abstain(AbstainReason)`, where `AbstainReason` is `LowConfidence` or `Tie`. `DecisionConfig` holds the vocabulary, a confidence floor, and `abstain_on_tie`.

`DecisionError` fails closed on `EmptyRow`, `WidthMismatch`, `NonFinite` input, `EmptyVocabulary`, `InvalidLabel`, `DuplicateLabel`, `InvalidConfidenceFloor`, and `DerivedNonFinite` (a finite row whose margin or confidence overflows).

```mermaid
flowchart LR
    S["hidden spikes (16)"] --> SR["score_readout<br/>(16x3 neuron-major)"]
    SR --> R["row: comfort, temp, power"]
    R --> V{"valid? width 3, finite, no overflow"}
    V -- "no" --> E["Err(DecisionError)"]
    V -- "yes" --> AM["argmax, lowest-index tie"]
    AM --> T{"tie / below floor?"}
    T -- "yes" --> AB["Abstain(Tie | LowConfidence)"]
    T -- "no" --> P["Propose (winning_action)"]
```

```rust
use spikenaut_snn::{DecisionKind, replay_output_row};

let decision = replay_output_row(&[0.9, 0.2, 0.1])?;
assert_eq!(decision.kind, DecisionKind::Propose);
assert_eq!(decision.diagnostics.winning_action, "comfort");
# Ok::<(), spikenaut_snn::DecisionError>(())
```
