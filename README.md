# harness-bench — Felan harness comparisons

This repository contains cross-agent comparisons and adapter smoke tests for
Felan, powered by [`harness-evals`](https://www.npmjs.com/package/harness-evals).
Felan extension benchmarks are maintained with the extension source in the
Felan repository under [`evals/`](https://github.com/felan-ai/felan/tree/main/evals).

## Repository layout

```text
agent-comparison-evals.yaml       cross-agent comparison configuration
smoke-evals.yaml                  isolated Felan adapter smoke configuration
evals/cases/agent-comparison/     comparison task and verifier
evals/cases/smoke/                smoke task and verifier
evals/fixtures/felan-adapter-smoke/
evals/runtimes/felan/             shared Node, pnpm, Git, Ripgrep, RTK, and MarkItDown runtime image
results/                         retained benchmark summaries
```

See [recorded benchmark results](results/README.md) for the Codex and Claude
Code comparisons.

## Commands

Requirements: Bun, Docker, Git, and credentials for any selected live agent.

```sh
bun install
bun run list:comparison
bun run list:smoke
bun run build:runtime
bun run run:comparison --benchmark codex-vs-felan-all --concurrency 1
# Run only after explicitly authorizing six provider-backed attempts:
env -u ANTHROPIC_API_KEY -u ANTHROPIC_AUTH_TOKEN -u ANTHROPIC_BASE_URL \
  bun run run:comparison --benchmark claude-oauth-vs-felan-gateway-opus-5-5 --concurrency 1
bun run smoke
bun run view:comparison
```

Listing is offline. Comparison and smoke runs may consume paid or subscription
usage and require explicit authorization. The Claude Code versus Felan benchmark
uses Claude Opus 5.5 through Claude OAuth and Felan's `anthropic/claude-opus-5.5`
through Vercel AI Gateway. Export `CLAUDE_CODE_OAUTH_TOKEN` from the same Claude
account and `AI_GATEWAY_API_KEY` for Felan before running; keep both secret. On
macOS, Claude's Keychain login is not available in Docker, so create a Claude
Code setup token once and provide it through a secure shell environment. Unset
`ANTHROPIC_API_KEY`, `ANTHROPIC_AUTH_TOKEN`, and `ANTHROPIC_BASE_URL` for this
run to prevent overriding Claude OAuth. Details are in
[`evals/cases/agent-comparison/README.md`](evals/cases/agent-comparison/README.md).

Do not commit credentials, run artifacts, caches, or local authentication
state. Preserve the optional no-save local `harness-evals` link.
