# AI-Verse Repository State Ledger

> GENERATED FILE. Do not hand-edit. Machine truth is `governance/repository-registry.json` for static facts and `governance/repository-state.json` for dynamic facts.

Regenerate with `python scripts/refresh_repository_state.py --write-ledger`. Verify with `python scripts/refresh_repository_state.py --check-ledger`.

## Snapshot

- State schema: `ai-verse.repository-state/v1`
- Registry binding blob: `88839264a3270d65d21297ade089f111aa843975`
- Refresh mode: `full-refresh`
- Refresh scope: `global`
- Refresh status: `partial`
- Refresh evidence revision: `f286449b277b87f65a9ce018d01ec17d28d4bcdb`
- Last full refresh: `f286449b277b87f65a9ce018d01ec17d28d4bcdb`
- Watchdog: `WATCHDOG-FAILED`
- Watchdog reason: Global watchdog attempt at 2026-12-04T04:16:15Z did not produce a successful full heartbeat; missed_expected_scans=0; failures=1364457521:descriptor:failed, 1364457521:repository:failed.

## Repository state

| Repository | Component | Observed HEAD | Owner acceptance | Distribution pin | Descriptor | System sync | Freshness |
| --- | --- | --- | --- | --- | --- | --- | --- |
| aiverse-filmmakers/AI-Verse-System | ai-verse-system | `f286449b277b` | not-applicable | not-applicable | not-applicable | not-applicable | fresh / global |
| aiverse-filmmakers/ai-verse-distribution | ai-verse-distribution | `5bf29d35fbb4` | accepted `cd2eea9531d5` | not-applicable | observed `cd2eea9531d5` / accepted | synchronized `90d3f430da49` | fresh / global |
| aiverse-filmmakers/AI-Verse-OS | ai-verse-os | `06d22e26ba2b` | accepted `ce3ae963ba1b` | pinned `ce3ae963ba1b` / core-os-0.3.17-candidate-2026-11-15 | observed `ce3ae963ba1b` / accepted | synchronized `90d3f430da49` | fresh / global |
| aiverse-filmmakers/AI-Verse-Brain | ai-verse-brain | `a43c369eff28` | accepted `14ded0120c11` | pinned `14ded0120c11` / core-os-0.3.17-candidate-2026-11-15 | observed `14ded0120c11` / accepted | synchronized `967013147705` | fresh / global |
| aiverse-filmmakers/AI-Verse-Memory | ai-verse-memory | `d753c99fbc76` | accepted `181bf983fcfd` | pinned `181bf983fcfd` / core-os-0.3.17-candidate-2026-11-15 | observed `181bf983fcfd` / accepted | synchronized `1ff43cd377e7` | fresh / global |
| aiverse-filmmakers/AI-Verse-Skills | ai-verse-skills | `d2792f27d314` | accepted `8651b310ce03` | pinned `8651b310ce03` / core-os-0.3.17-candidate-2026-11-15 | observed `8651b310ce03` / accepted | synchronized `cbd448f7cebe` | fresh / global |
| aiverse-filmmakers/AI-Verse-Data | ai-verse-data | - | failed | pinned `f8978f8f7a1b` / core-os-0.3.17-candidate-2026-11-15 | failed | synchronized `b4d6ec721c5d` | failed / global |
| aiverse-filmmakers/AI-Verse-Gateway | ai-verse-gateway | `ceb8849ec062` | unverified | unpinned | observed `386ff40135a8` / candidate | unverified | fresh / global |
| aiverse-filmmakers/AI-Verse-Automations | ai-verse-automations | `fda8b25b11b8` | unverified | unpinned | observed `287ce9d6718e` / candidate | unverified | fresh / global |
| aiverse-filmmakers/AI-Verse-Multiple-Bots | ai-verse-multiple-bots | `b4ad4315e560` | unverified | unpinned | observed `ddf70ac19736` / candidate | unverified | fresh / global |
| aiverse-filmmakers/ai-verse-token | ai-verse-token | `363dde3d87ed` | unverified | unpinned | observed `d36916323abb` / candidate | unverified | fresh / global |
| aiverse-filmmakers/AI-Verse-Connections | ai-verse-connections | `b6eedea9a1ab` | unverified | unpinned | observed `602a1c52ab78` / candidate | unverified | fresh / global |
| aiverse-filmmakers/AI-Verse-Dashboard | ai-verse-dashboard | `91aad66592ab` | unverified | unpinned | observed `bd26986e202d` / candidate | unverified | fresh / global |
| aiverse-filmmakers/AI-Verse-Apps | ai-verse-apps | `db5b0115bf59` | unverified | not-applicable | not-applicable | unverified | fresh / global |

## Open drift

| Severity | Scope | Drift | Repositories | Reason | Required action |
| --- | --- | --- | --- | --- | --- |
| WARNING | global | repository-watchdog-failed | ai-verse-system | Global watchdog attempt at 2026-12-04T04:16:15Z did not produce a successful full heartbeat; missed_expected_scans=0; failures=1364457521:descriptor:failed, 1364457521:repository:failed. | Run the same Registry-derived global watchdog refresh successfully. Do not auto-rewrite sibling repositories or treat silence as CLEAN. |

## Authority and freshness rules

- This ledger is a projection only and is never machine authority.
- Static repository identity, ownership and lifecycle facts come only from the Registry.
- Dynamic HEADs, pins, descriptor observations, acceptance evidence, sync state, freshness, watchdog state and drift come only from Repository State.
- Dates are informational only. Exact Git identity, evidence refs and refresh scope determine freshness and lineage.
- `WATCHDOG-STALE` and `WATCHDOG-FAILED` are not CLEAN. A valid scoped refresh may prove a scoped decision while the full watchdog is stale, subject to the governance contract.
- Any intersecting or global `BLOCKING` drift blocks the relevant future release decision until reconciled.
