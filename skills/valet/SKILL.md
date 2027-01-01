---
name: valet
description: Integrate or test valet's anti-orphan Google Colab GPU/TPU allocation state machine in pure Blood (ColabTransport, Sleeper, assign_resilient).
---

# valet

Pure-Blood (`caps: []`) resilient Google Colab GPU/TPU allocation and anti-orphan reconciliation state machine for timeout/disconnect recovery (#398/#390).

Install:
```sh
blood pkg add https://github.com/tedin7/valet.git --tag v0.2.0 --name valet
```

Verify:
```sh
blood check && blood test
```

## When to use
- Implementing a resilient Colab GPU/TPU allocator that must survive `POST /tun/m/assign` edge timeouts (#398) and dropped connections (#390).
- Writing offline deterministic tests using `ColabTransport.Fake` and `Sleeper.Recording`.
- Wiring a custom `ColabTransport.Live` layer using the provided URL builders and XSSI/JSON parsers.

## Key rules
- Never regenerate `nbh` on retry — preserve the caller's exact notebook hash.
- Keep `caps: []` and enforce `MAX_RESPONSE_BYTES` (1 MiB) before parsing JSON.
- Run `blood check && blood test` after edits.

