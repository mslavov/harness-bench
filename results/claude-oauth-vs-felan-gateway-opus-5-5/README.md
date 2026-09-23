# Claude Code versus Felan Gateway · Opus 5.5

The baseline is the **three Claude-only results** from benchmark
`claude-oauth-vs-felan-gateway-opus-5-5` revision 4, batch
`20260923-051610-03a5`. The Felan arm of that batch had the wrong config and
is **entirely excluded**, including its one completion and two timeouts. The
candidate is the separate, unbenchmarked **Felan-only** batch
`20260923-065504-0624` (three trials). Both use
[`codex-vs-felan-checkout`](../../evals/cases/agent-comparison/checkout/case.eval.yaml)
at Storzy commit `9cb213463222732cb955067953220d665b2f561b`. This is a manual
cross-batch comparison, not a combined harness benchmark report.

Claude Code `2.1.280` used Opus 5.5 at medium effort with OAuth. The Felan-only
batch reused a cached image with Felan `0.24.10`; it used Gateway Opus 5.5 at
medium thinking for the root and Gateway Haiku 4.5 for Prewalk implementation.

| Arm | Pass | Agent time mean / median (s) | Wall time mean (s) | Prompt tokens mean | Cache-read tokens mean | Output tokens mean | Reported USD mean / total |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `claude-opus-oauth` | 3/3 | 152.662 / 156.753 | 195.108 | 900,584 | 848,544 | 15,621 | $0.898 / $2.695 |
| `felan-opus-gateway` | 2/3 | 355.799 / 321.033 | 413.668 | 2,939,339 | 2,822,966 | 25,726 | $0.556 / $1.668 |

Felan's reported cost per attempt was 38.1% lower, while its mean agent time
was 2.33 times higher and it used 3.26 times as many prompt tokens. The third
Felan trial completed without timing out but failed three unauthenticated
checkout/completion guard tests: it redirected to `/cart` instead of the login
route `/`. Type checking and builds passed. Including that failed trial's
reported cost, cost per verifier pass was $0.834 for Felan and $0.898 for
Claude; Felan passed 2/3 versus Claude's 3/3. Felan's 2/3 pass rate would not
meet the declared benchmark's 80% quality gate.

Pass requires agent completion and hidden-verifier reward `1`. Agent time is
`duration.stepsMs`; wall time is `duration.ms`, including setup and verification.
Figures are averages over all three trials per arm, including Felan's completed
verifier failure. Prompt tokens include cache reads. These agent-reported USD
figures do not establish actual OAuth subscription or Gateway charges. Batch
membership is in `.harness-evals/batches/<batch-id>.json`, with observations in
each run's `result.json` (local, ignored artifacts).
