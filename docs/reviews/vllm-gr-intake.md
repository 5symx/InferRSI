# vLLM-GR repository intake

Status: **descriptor-only / intake-plan**. This report registers the target
repository descriptor for the ongoing optimization task. It adds no operating
skill, knowledge record or SearchSpace coverage credit.

## Identity and license

- Canonical repository: [vllm-project/vllm-gr](https://github.com/vllm-project/vllm-gr).
  Local working checkout: `/data/workspace/vllm-gr`.
- Locally inspected revisions: `main` at
  `661c3cf14134abd4837c1971a77ceb79c1781bd6` (2026-12-01,
  "feat: preserve SID MTP v1 single-token compatibility and parity baseline")
  and the working branch `v5` at
  `101b8069c03b869d1a4d3aaf7157fe5f3ec46da0` (2026-12-10). These are local
  checkout facts recorded for the optimization task; upstream pins for any
  campaign remain issue-scoped.
- [LICENSE](https://github.com/vllm-project/vllm-gr/blob/main/LICENSE) is
  Apache-2.0 (verified in the local checkout).
- The [pack descriptor](../../src/inferrsi/resources/repo_packs/vllm_gr.json)
  is new. Scenarios are `recommendation.next_item`,
  `recommendation.beam_search` and `recommendation.accuracy`; execution
  requires caller-supplied external commands, and CUDA/ROCm/Ascend
  compatibility stays `unverified`.

## Selected mechanism and scope

vLLM-GR extends vLLM to generative recommendation serving: beam search over
item IDs (semantic IDs) with catalog-constrained decoding, BeamAttn and
prefix-cache reuse, and CUDA plus Ascend backends. The packaged OneRec-1.7B
model and OpenOneRec-RecIF benchmark dataset are available locally
(see `docs_agi/vllm-gr-env-config.md` for the non-repository environment
contract).

The optimization task replaces vLLM-Omni with vLLM-GR as the target
environment and uses the offline OneRec benchmarks
(`benchmarks/open_one_rec/one_rec_main.py bench throughput`, cache-miss
protocol) as the performance benchmark and
`benchmarks/open_one_rec/one_rec_acc_test.py` (recall / pass@k) as the
quality gate.

## Ownership, applicability and boundaries

- Reuse the repository identity `vllm_gr`; no other registry is created.
- No knowledge records, skills or Box adapters are registered for `vllm_gr`
  in this intake. `find --repo-type vllm_gr` returns no local records until a
  separately authorized extraction adds them. Upstream `vllm` common records
  remain the nearest existing guidance.
- The target's own benchmark/accuracy tooling is caller-supplied external
  command surface; this descriptor claims no launcher and no validated
  accelerator matrix.
- The CUDA package contract pins `vllm==0.30.0` (per the target's
  installation documentation at the inspected revision); the frozen
  dependency tuple must be recorded with any measured evidence.

## Discovery and checks

```mermaid
flowchart LR
    S["Local vllm-gr checkout (main / dev branch)"] --> I["This intake report"]
    I --> P["repository_packs.py REPO_TYPES + repo_packs/vllm_gr.json"]
    P --> C["doctor / plan / run accept --repo-type vllm_gr"]
    I -.-> F["Future authorized extraction; no skill added"]
```

Verification on the `dev_vllm-gr` branch: the descriptor-related test subset
(`tests/apps/test_cli_catalog.py`, `test_mlx_discovery.py`,
`test_inspection.py`, `test_codex_plugin.py`,
`tests/repository/test_first_wave_isolation_policy.py`) passes and
`ruff check src tests` passes. Remaining `tests/repository/test_doc_navigation*`
failures are pre-existing environment limits (local Git 2.43.7 < the 2.45
required by those tests) and are unrelated to this registration.
