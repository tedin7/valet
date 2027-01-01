<p align="center">
  <a href="https://tedin7.github.io/valet/">
    <img src="site/headline.png" alt="valet" width="838">
  </a>
</p>

<p align="center">
  <a href="https://tedin7.github.io/valet/"><strong>Website</strong></a> ·
  <a href="#install">Install</a> ·
  <a href="skills/valet/SKILL.md">Agent Skill</a> ·
  <a href="JOIN.md">Join</a> ·
  <a href="docs/ROADMAP.md">Roadmap</a> ·
  <a href="llms.txt">llms.txt</a>
</p>

# valet

[![BloodPkg](https://bloodpkg.org/badge/tedin7/valet.svg)](https://bloodpkg.org/pkg/tedin7/valet/)

<p align="center">
  <a href="https://tedin7.github.io/valet/">
    <picture>
      <source srcset="site/demo.webp" type="image/webp">
      <img src="site/headline.png" width="800" alt="valet live demo preview">
    </picture>
  </a>
</p>

A careful GPU valet in pure Blood: resilient Google Colab GPU/TPU runtime allocator and assignment-reconciliation state machine (`package valet`).

> Independent project — not part of Blood.

## Why `valet` exists

Automated Google Colab clients routinely leak paid GPU VMs under two recurring failure modes in Colab's `/tun/m/assign` API:

1. **30-second proxy `HTTP 503` timeouts (`google-colab-cli#398`):** a `POST /tun/m/assign` call can time out at the edge proxy while Colab's backend finishes booting the requested GPU VM. Naively retrying with a freshly minted notebook hash (`nbh`) orphans the first paid runtime and triggers `HTTP 412 Precondition Failed` (too many active assignments).
2. **Dropped connections mid-assign (`google-colab-cli#390`):** `RemoteDisconnected` or socket read timeouts leave the allocation outcome unknown unless the client reconciles both `/tun/m/assignments` and `GET /tun/m/assign` using the exact same `nbh`.

`valet` solves both problems with an explicit state machine:

1. Snapshots pre-existing endpoints via `list_assignments(authuser)` before issuing any assignment request.
2. Calls `get_assign(req)` with the caller's exact `nbh`, adopting immediately if already assigned.
3. Retries `post_assign(req, xsrf_token)` with bounded exponential backoff while **never changing `nbh`**.
4. On transient errors (`HTTP 502/503/504`, `ReadTimeout`, `ConnectionDropped`), actively polls both `list_assignments()` (diffing against baseline endpoints and matching the requested `Accelerator`) and `get_assign(req)` during the backoff window, adopting any newly provisioned VM immediately instead of leaking an orphan.
5. On `HTTP 412`: if an earlier `POST` was uncertain, runs late reconciliation before failing with `AssignError.TooManyAssignments`; an immediate `412` fails at once without wasting polls.
6. On `SslOrProxy` or `HTTP 400/403`, fails fast (`AssignError.FatalTransport` / `AssignError.NotEntitled`).

## Capabilities & Safety

- **`caps: []`** — pure Blood, zero host capabilities, zero `grants` required.
- Zero `unsafe`, zero FFI, zero external dependencies (uses `std` only).
- Untrusted JSON response payloads are bounded to `MAX_RESPONSE_BYTES` (1 MiB) before parsing.
- Network I/O and retry sleeps are modeled via Blood effect services (`ColabTransport` and `Sleeper`), so production callers can plug in `pkg/http` while tests use the built-in deterministic `ColabTransport.Fake` and `Sleeper.Recording` layers offline.

## Install

```sh
blood pkg add https://github.com/tedin7/valet.git --tag v0.2.0 --name valet
blood pkg lock
```

## Quickstart

```blood
namespace demo

pub fn main() -> u8 {
    let st = valet.FakeTransportState.new()
    st.push_list_ok([])
    st.push_get_ok(.TokenNeeded { xsrf_token: "xsrf-token-1" })
    st.push_post_err(.HttpStatus { status: 503, body: "upstream timeout" })
    st.push_list_ok([
        valet.ListedAssignment {
            endpoint: "m-s-recovered-l4"
            accelerator: .L4
            variant: .Gpu
            shape: .HighRam
        }
    ])

    let state = Shared.new_mutex(move st)
    defer Shared.release_mutex(move state)

    let req = valet.AssignRequest.new("nbh-demo-1", .L4)
    let res = provide {
        valet.ColabTransport.Fake(state.share()),
        valet.Sleeper.Noop,
    } {
        try valet.assign_resilient(req, valet.RetryConfig.default())
    }

    match res {
        .Ok(live) => {
            if live.endpoint == "m-s-recovered-l4" && live.is_reconciled() { 0 } else { 1 }
        }
        .Err(_) => 1
    }
}
```

## Public API Overview

- **Domain types (`lib.blood`):** `Accelerator` (`None`, `T4`, `L4`, `G4`, `A100`, `H100`, `V5E1`, `V6E1`), `Variant` (`Default`, `Gpu`, `Tpu`), `Shape` (`Standard`, `HighRam`), `AcquisitionSource`, `RuntimeProxyInfo`, `ListedAssignment`, `LiveAssignment`, `CcuInfo`, `AssignStep`, `TransportError`, `AssignError`, `AssignRequest`, `RetryConfig`.
- **Protocol & JSON (`protocol.blood`):** `strip_xssi_prefix`, `resolve_shape` (enforces `HighRam` for `L4`, `V5E1`, `V6E1`), `build_assign_url`, `build_assignments_url`, `build_unassign_url`, `build_ccu_info_url`, `parse_assign_step`, `parse_post_assign_response`, `parse_assignments_response`, `parse_ccu_info_response`.
- **Services & test layers (`transport.blood`):** `ColabTransport`, `Sleeper`, `Sleeper.Noop`, `Sleeper.Recording`, `SleepLog`, `ColabTransport.Fake`, `FakeTransportState`, `RecordedCall`.
- **Allocator (`allocator.blood`):** `assign_resilient`, `compute_backoff_ms`, `unassign_endpoint`.

## Limits

- `valet` intentionally does not bundle an HTTP/TLS client or OAuth login flow so it stays `caps: []` and independent of Blood's pre-alpha TLS stack. Production integrations implement `layer ColabTransport.Live: ColabTransport` using their chosen HTTP transport and call the provided URL builders and XSSI/JSON parsers.
- When `list_assignments()` fails transiently during the initial baseline snapshot, `assign_resilient` refuses to guess from list diffs (avoiding false adoption of pre-existing runtimes) and reconciles exclusively via `get_assign(same_nbh)`.

## Development & Verification

```sh
blood check
blood test --release
blood lint
```

## Notes

- **Independent project:** `valet` is maintained independently and is not an official part of the Blood language or standard library.
- **AI assistance:** Portions of the implementation, tests, and documentation were authored with AI assistance and verified with `blood check`, `blood test --release`, and `blood lint`.

## License

MIT — see [LICENSE](LICENSE).

---

## Agent Skill

Give your coding agent exact knowledge of `valet`:

```sh
npx skills add tedin7/valet
```

## Help build it

Pick an open issue at [https://github.com/tedin7/valet/issues](https://github.com/tedin7/valet/issues) or read [JOIN.md](JOIN.md), then send your agent:

> Clone `https://github.com/tedin7/valet`, install the skill (`npx skills add tedin7/valet`), read `AGENTS.md`, pick an open `good first issue`, implement the smallest tested fix (`blood check && blood test`), and open a PR summary.
