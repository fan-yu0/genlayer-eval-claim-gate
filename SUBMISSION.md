# Portal submission draft

## Category

Builder -> Intelligent Contract

## Description (English, under 1,000 characters)

Evaluation Claim Gate is a reusable GenLayer primitive for verifying public AI benchmark claims against independent evidence. A publisher registers a model ID, claim source, independent evidence source, benchmark name, claimed score in basis points, and tolerance. Anyone can trigger an assessment. Validators independently fetch both sources and compare whether each source supports the claim. Deterministic contract code verifies a supported claim, rejects a claim contradicted by independent evidence, and requires review when the benchmark is absent or the sources conflict. Other contracts can consume `is_verified(model_id)`. The repository includes source, tests, deployment instructions, and a live example for model marketplaces, procurement, leaderboards, and agent registries.

## Live evidence

- Public source repository: https://github.com/fan-yu0/genlayer-eval-claim-gate
- Contract: `0x6F720E0DA299b66dDD298A8e3188063A8b78f3Db`
- Deployment transaction: `0xd25d3e73675af68bd10106cd4b51cbbfe21a9588cf1b756ec1e9d409982f6977`
- Register transaction: `0xa27a2a43e8503e5d7af7e2fe1d44f79e26f017f4a224f4ca3c3400aad694dbad`
- Assessment transaction: `0xca4fb5a15cfcf0acc66b3e4720b54204301a9f6e950cc678aef86490d041f4ce`
- Live result: `VERIFIED`, MMLU `80.00%`, `claim_supported=true`, `evidence_supported=true`, `source_consistency=consistent`

## First live example

```text
model_id: demo-model-v1
claim_url: https://raw.githubusercontent.com/fan-yu0/genlayer-eval-claim-gate/master/examples/claim-source.md
evidence_url: https://raw.githubusercontent.com/fan-yu0/genlayer-eval-claim-gate/master/examples/independent-evidence.md
benchmark: MMLU
claimed_score_bps: 8000
tolerance_bps: 50
```

Then call `assess("demo-model-v1")`. The recorded result is `VERIFIED`, and
`is_verified("demo-model-v1")` returns `true`.

A second assessment for `google/gemma-2-9b-it` returns `REVIEW_REQUIRED` because
the benchmark is not present in the sources, demonstrating the fail-closed path.

## Reviewer checklist

- Persistent state and a clear lifecycle.
- Publisher-only registration and withdrawal.
- Permissionless evidence refresh.
- Validator independently re-fetches both sources.
- The LLM extracts only constrained evidence.
- The final decision is deterministic.
- Missing or conflicting evidence fails closed.
- Source, tests, documentation, and deployment instructions are public.
