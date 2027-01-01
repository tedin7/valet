# Join valet

Pure-Blood (`caps: []`) resilient Google Colab GPU/TPU allocation and anti-orphan reconciliation state machine for timeout/disconnect recovery (#398/#390).

- Live site: https://tedin7.github.io/valet/
- Source: https://github.com/tedin7/valet
- Issues: https://github.com/tedin7/valet/issues

## Pick a task in 60 seconds

1. Clone and verify locally:
   ```sh
   blood pkg add https://github.com/tedin7/valet.git --tag v0.2.0 --name valet
   ```
2. Check open `good first issue` tickets at https://github.com/tedin7/valet/issues.
3. Send your coding agent with this prompt:
   > Clone https://github.com/tedin7/valet, install the skill (`npx skills add tedin7/valet`), read `AGENTS.md` and `CONTRIBUTING.md`, pick an open `good first issue`, implement the smallest clean fix, run `blood check && blood test`, and open a PR summary.

## Ground rules

- Small, focused PRs with verifiable behavior tests.
- Keep existing safety guarantees intact (no new capabilities/FFI unless discussed first).
- Be clear about AI assistance and test results in your PR description.
