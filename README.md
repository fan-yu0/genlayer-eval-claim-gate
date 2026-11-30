# Evaluation Claim Gate

A reusable GenLayer Intelligent Contract for verifying public benchmark claims
against independent evidence. A publisher registers a model ID, a claim source,
an independent evidence source, a benchmark name, the claimed score in basis
points, and a tolerance. Anyone can trigger an assessment.

Validators independently fetch both sources and compare whether each source
supports the claim. Deterministic contract code returns `VERIFIED`,
`REVIEW_REQUIRED`, or `REJECTED`.

## Decision policy

| Condition | Decision |
| --- | --- |
| The benchmark is absent or sources conflict | `REVIEW_REQUIRED` |
| Both sources support the claimed score | `VERIFIED` |
| The claim source supports the score but independent evidence does not | `REJECTED` |
| The claim source itself does not support the score | `REVIEW_REQUIRED` |

## Contract interface

| Method | Type | Purpose |
| --- | --- | --- |
| `register_claim(model_id, claim_url, evidence_url, benchmark, claimed_score_bps, tolerance_bps)` | write | Register a claim and its evidence |
| `assess(model_id)` | write | Fetch both sources through validator consensus |
| `withdraw(model_id)` | write | Publisher-only withdrawal |
| `is_verified(model_id)` | view | Boolean signal for procurement or listing |
| `get_assessment(model_id)` | view | Full public assessment record |
| `policy_catalog()` | view | Expose the fixed decision codes |

## Why GenLayer

Benchmark claims are live, unstructured, and frequently copied from vendor
marketing pages. A static allowlist cannot notice when a claim source changes or
when independent evidence disagrees. This gate makes the evidence reads, the
validator comparison, and the final policy decision public and reproducible.

## Local verification

```shell
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
genvm-lint check contracts/eval_claim_gate.py
pytest tests/direct/ -q
```

## Live deployment

| Field | Value |
| --- | --- |
| Network | GenLayer Studio |
| Contract | `0x6F720E0DA299b66dDD298A8e3188063A8b78f3Db` |
| Deploy tx | `0xd25d3e73675af68bd10106cd4b51cbbfe21a9588cf1b756ec1e9d409982f6977` |
| Register tx | `0xa27a2a43e8503e5d7af7e2fe1d44f79e26f017f4a224f4ca3c3400aad694dbad` |
| Assessment tx | `0xca4fb5a15cfcf0acc66b3e4720b54204301a9f6e950cc678aef86490d041f4ce` |
| Live model | `demo-model-v1` |
| Live result | `VERIFIED`, MMLU `80.00%`, `claim_supported=true`, `evidence_supported=true` |

The deployed contract returns `is_verified("demo-model-v1") == true`.

The repository also contains a second example for `google/gemma-2-9b-it`
whose assessment returns `REVIEW_REQUIRED`, demonstrating the fail-closed path
when the benchmark claim is absent from the sources.

## License

MIT
