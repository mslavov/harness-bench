# Codex CLI versus Felan with all extensions

Benchmark `codex-vs-felan-all` revision 3, batch `20260911-143658-6517`, on
[`codex-vs-felan-checkout`](../../evals/cases/agent-comparison/checkout/case.eval.yaml)
at Storzy commit `9cb213463222732cb955067953220d665b2f561b`.

This batch **reverified offline** the six agent executions from revision 2,
batch `20260911-135326-9859`, with the revision-3 verifier. It made no new
provider calls; do not count both batches as separate agent runs. The retained
image ran Codex CLI `0.154.0` and Felan `0.24.7`. Both used `gpt-5.6-sol` at max
reasoning/thinking; Felan also recorded `gpt-5.6-luna` usage.

| Arm | Pass | Agent time mean / median (s) | Wall time mean (s) | Prompt tokens mean | Cache-read tokens mean | Output tokens mean | Reported USD mean / total |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `codex-clean` | 3/3 | 395.083 / 394.488 | 432.728 | 1,709,775 | 1,635,712 | 22,888 | Not reported; API estimate below |
| `felan-all-extensions` | 3/3 | 362.274 / 376.841 | 400.586 | 2,424,922 | 2,188,416 | 26,037 | $0.917 / $2.750 |

Both arms met the benchmark's 80% quality gate. Felan's median agent time was
4.47% lower. Codex CLI did not report dollar cost; the estimate below is not
an observed charge or directly comparable to Felan's agent-reported cost.

## Codex API-equivalent token cost

The three Codex runs reported 222,189 uncached input tokens, 4,907,136 cached
input tokens, and 68,665 output tokens (including reasoning). They reported no
cache-write tokens. Using OpenAI's [GPT-5.6 Sol API pricing](https://developers.openai.com/api/docs/pricing)
as observed September 23, 2026, the **short-context** rates per million tokens
are $4 / $0.40 / $20 for Standard input / cached input / output, and
$8 / $0.80 / $40 for [Fast mode](https://developers.openai.com/api/docs/guides/fast-mode).
The Standard rates are promotional through at least November 21, 2026.

| Trial | Uncached input | Cached input | Output | Standard short context | Fast short context |
| --- | ---: | ---: | ---: | ---: | ---: |
| 1 | 73,884 | 1,829,504 | 24,151 | $1.510 | $3.021 |
| 2 | 74,430 | 1,655,168 | 23,108 | $1.422 | $2.844 |
| 3 | 73,875 | 1,422,464 | 21,406 | $1.293 | $2.585 |
| **Total** | **222,189** | **4,907,136** | **68,665** | **$4.225** | **$8.450** |
| **Per trial** | **74,063** | **1,635,712** | **22,888** | **$1.408** | **$2.817** |

For example, Standard total =
`(222189 × $4 + 4907136 × $0.40 + 68665 × $20) / 1000000 = $4.2249104`.
The Codex command requested `service_tier="priority"`, which OpenAI now calls
Fast mode, but the OAuth run artifacts do not confirm the effective service
tier. Nor do they expose per-request context sizes: requests above 272K input
tokens have higher rates. If *all* usage had long-context pricing, the totals
would instead be $7.763 Standard or $15.526 Fast; actual mixed-context API
equivalents may fall between the corresponding short- and long-context totals.
None of these API equivalents is the amount billed for Codex's OAuth usage.

Pass requires agent completion and hidden-verifier reward `1`. Agent time is
`duration.stepsMs`; wall time is `duration.ms`, including setup and verification.
Figures are averages over all three trials per arm. Prompt tokens include
cache reads; reported USD is not a billing statement. Batch membership is in
`.harness-evals/batches/<batch-id>.json`, with observations in each run's
`result.json` (local, ignored artifacts).
