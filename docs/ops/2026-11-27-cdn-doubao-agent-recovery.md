# CDN and Doubao Pulse Agent recovery — 2026-11-27

## Result

All 65 scoped Agents passed remote file SHA-256, runtime, identity and service
verification. All three Coordinators independently reported CDN 50/50 and
Doubao 15/15 `alive`, with observed heartbeat ages below the configured
time to live (TTL).

| Inventory tag | Runtime cluster | Hosts | Updated | Unchanged | Final failures |
| --- | --- | ---: | ---: | ---: | ---: |
| `cdn_new` | `cdn2` | 50 | 6 | 44 | 0 |
| `doubao` | `doubao` | 15 | 1 | 14 | 0 |

Only the repaired Doubao host received files: six missing artifacts. CDN
updates were Agent restarts with zero uploads. No Coordinator was restarted,
and all existing Coordinator start timestamps remained unchanged.

## Source and scope

- Central runtime: `/Users/bytedance/Documents/01_Projects/fleet-ops`,
  commit `26aa780`.
- Inventory: `hosts`, SHA-256
  `c63a1ed1d413ba57dac11c39bfc5b497f3b2b3acd57ab38054a9067f090978ef`.
- Exact ordered scopes: [CDN manifest](../cluster/cdn_new.manifest.json),
  SHA-256 `8f7c7b396fcb5630881207430e92709d3f56df87f3f232bbc8e0279d6c767a73`;
  [Doubao manifest](../cluster/doubao.manifest.json),
  SHA-256 `0c850cbfb2053faffa6b93b01a148aecd892808ce21f1eee70b97f557c1a0cfe`.
- Initial manifest delivery:
  `d650b2802597b4a07839e0ae41f8d91a0688cb9e`.
- This recovery record and the corrected CDN metadata are delivered together
  on `design/pulse-participant-protocol`. Resolve their delivery commit with
  `git log -1 --format=%H -- docs/ops/2026-11-27-cdn-doubao-agent-recovery.md`.
- Raw evidence:
  [`.tmp/auto-ops/agent-recovery-20261127/`](../../.tmp/auto-ops/agent-recovery-20261127/).
  `evidence-sha256.txt` binds the archived scripts, source bundle and evidence
  files; `delivery.json` records the resulting delivery commit and remote ref.

CDN's inventory tag is distinct from its runtime cluster. Its valid existing
roles are `cdn_new` and `unknown`; recovery preserved those labels. Newly
restored Agents use `agent`. The three Coordinator hosts have explicit
shared-JAR overrides and retained their deployed Coordinator build.

## Pinned artifacts

| Artifact | SHA-256 |
| --- | --- |
| Ordinary Agent JAR (Java archive) | `a6500e3b404d7414dd4a324b5dc38291b13ddb887d935dca29169e5094363115` |
| Shared Coordinator/Agent JAR | `319d82a11f2349b8ab555b5cad1c8fd9a6171d007388b27e19972c58c056714a` |
| Java 25.0.4 executable | `5d30130944347d3f88cff3b15a7d792ba52a7f9035b10e2aca0d73f4c86214e7` |
| Linux Java runtime archive | `aed3915f8facc0c80733ab2448bb0df4b494a36a2c5759e9a6e1eb979720f2b3` |
| `prepare-disk-layout.sh` | `aea80ffebb2077aa5d5df026c6aa0e01c4c734537fcda51bc9e1ffc3a6d3c59e` |
| `analyze-block-layout.py` | `721f9caeade2712293d11315752d48aa3079ce2885387e8a5b586fad773d8208` |
| `repair-corrupt-sqlite3.sh` | `7e18407dd9a0d36e91407be8a530df61c0bce440c7e52376ae0cb959e9d22d76` |

## Applied changes and rollback points

| Host | Finding and action | Raw mutation evidence |
| --- | --- | --- |
| `fdbd:dc03:14:600::32` | `/data24/otf/pulse` missing after repair. Restored JAR, three tasks, environment and Java runtime; retained the matching service unit. Actual Tidelet area is `lq`. Started Agent. | `canary.raw.log` |
| `fdbd:dc05:11:634::45` | Agent process predated the shared JAR replacement. Restarted Agent to load the pinned build. | `restart-canary.raw.log` |
| `fdbd:dc05:13:10c::40` | Same shared-JAR process age issue. Restarted Agent. | `overlap-restart.raw.log` |
| `fdbd:dc07:0:810::44` | Same shared-JAR process age issue. Restarted Agent after an SSH connection failure and a fresh state check. | `overlap-retry.raw.log` |
| `fdbd:dc05:4:236::54` | Active service absent from all Coordinator host snapshots; Agent reported repeated HTTP timeouts. Restart canary restored registration. | `heartbeat-canary.raw.log` |
| `fdbd:dc05:4:248::46` | Same missing heartbeat behavior; recovered after canary acceptance. | `heartbeat-rollout.raw.log` |
| `fdbd:dc05:4:248::48` | Same missing heartbeat behavior; recovered after canary acceptance. | `heartbeat-rollout.raw.log` |

The Doubao restoration compared every destination SHA before uploading and
verified replacements afterward. Its rendered environment SHA is
`a36bad8b77843e1881f8c6949d8d875bf7163c0630b7f72e4e8d47e06782138b`.
Its retained service unit SHA is
`666dae42db89905c39c5f8dc4a6c29e569c95c8832f87df3896478a1db0f7acb`.

Doubao's rollback directory is
`/data24/.tmp/pulse-recovery-1-90487/rollback`; its staging directory retains
`changed.tsv`. The pre-operation installation was absent, so restoring that
state requires stopping Agent and removing only the newly installed paths
listed there, while preserving the existing service unit. No rollback was run.

For the six restart-only hosts, artifacts and configuration are unchanged.
Their before/after JAR SHA and Agent/Coordinator start timestamps are recorded
in the mutation logs. A prior process cannot be restored; any subsequent
operational recovery must use the same pinned files and reverify heartbeat.

## Execution

```text
Inventory + manifests
          |
          v
Dry-run -> Orthrus permissions -> remote SHA/service probe
          |
          +-> Missing installation -> donor SHA -> differential restore
          |
          +-> Process issue -> read-only plan -> Agent restart canary
          |
          v
Full remote verification -> three Coordinator snapshots -> per-host audit
          |
          v
Commit + push + immutable knowledge card
```

All host commands ran from the central runtime through `scripts/call.sh`.
The archived callees are in `scripts/final/` under the evidence root.

```bash
# Entire cluster verification; refresh Orthrus demand immediately beforehand.
bash scripts/call.sh -f scripts/demand.sh -t cdn_new -i ./hosts --max-hosts 50 --parallel 1
bash scripts/call.sh -f scripts/demand.sh -t doubao -i ./hosts --max-hosts 15 --parallel 1
bash scripts/call.sh -f /tmp/pulse-recovery-20261127/verify.sh -t cdn_new -i ./hosts --max-hosts 50 --parallel 5 --timeout 45 -- /Users/bytedance/Documents/01_Projects/pulse/docs/cluster/cdn_new.manifest.json
bash scripts/call.sh -f /tmp/pulse-recovery-20261127/verify.sh -t doubao -i ./hosts --max-hosts 15 --parallel 3 --timeout 45 -- /Users/bytedance/Documents/01_Projects/pulse/docs/cluster/doubao.manifest.json

# Missing installation: plan, dry-run and apply scoped to one host.
bash scripts/call.sh -f /tmp/pulse-recovery-20261127/restore.sh -t doubao -i ./hosts --limit 'fdbd:dc03:14:600::32' --max-hosts 1 --yes -- /Users/bytedance/Documents/01_Projects/pulse/docs/cluster/doubao.manifest.json /tmp/pulse-recovery-20261127/bundle /Users/bytedance/Documents/01_Projects/pulse/.tmp/runtime/java25/OpenJDK25U-jre_x64_linux_hotspot_25.0.4_7.tar.gz apply
```

Restart calls used `/tmp/pulse-recovery-20261127/restart.sh`, `-t cdn_new`,
`-i ./hosts`, exact comma-separated `--limit`, matching `--max-hosts`,
read-only `plan`, `--dry-run`, then `--yes -- apply`:

| Stage | Exact limit | Maximum hosts |
| --- | --- | ---: |
| Shared-JAR canary | `fdbd:dc05:11:634::45` | 1 |
| Remaining shared-JAR hosts | `fdbd:dc05:13:10c::40,fdbd:dc07:0:810::44` | 2 |
| SSH retry after state check | `fdbd:dc07:0:810::44` | 1 |
| Heartbeat canary | `fdbd:dc05:4:236::54` | 1 |
| Remaining missing heartbeats | `fdbd:dc05:4:248::46,fdbd:dc05:4:248::48` | 2 |

Coordinator snapshots used remote `curl` to the local endpoint
`http://[::1]:9966/api/hosts` through SSH v23. The final capture callee
compresses the complete response during transport, then validates and saves
the original JSON locally. Scope is exactly
`fdbd:dc05:11:634::45,fdbd:dc05:13:10c::40,fdbd:dc07:0:810::44`,
tag `cdn_new`, inventory `./hosts`, maximum hosts 3.

## Verification and evidence

| Evidence | Acceptance |
| --- | --- |
| `probe/{cdn_new,doubao}.raw.log` | Original per-host files and service state. Actual SSH connections used IPv6; no IPv4 reachability claim. |
| `canary.raw.log` | Six missing artifacts uploaded and verified; matching unit retained; Coordinator untouched. |
| `network-diag.raw.log` | All three missing-heartbeat hosts reached all three Coordinators with HTTP 200; Agent and shell used the same network namespace. This supports a process-state issue, but does not prove its precise internal cause. |
| `final-verify-cdn.raw.log` | 50/50: five pinned file digests, process identity, accepted role, Java 25.0.4, `-Xms16m -Xmx128m`, active/enabled service, zero systemd automatic restarts, process start after JAR modification. |
| `final-verify-doubao.raw.log` | Same checks, 15/15. Restored Agent remained stable. |
| `api-stable/*.json`, `api-stable-acceptance.raw.log` | Three independent full snapshots; every scoped Agent `alive`, correct cluster/role, fresh heartbeat. CDN maximum observed age 6,295 ms; Doubao 3,676 ms. Restored host sequence 130 and four heartbeat confirmations on all three. |
| `completion-audit.raw.log`, `per-host-results.json` | 7 updated, 58 unchanged, zero final failures; every unchanged host's five file digests match its baseline. |

Earlier failures are retained and excluded from completion evidence:

- Initial CDN validation incorrectly equated inventory tag and runtime cluster
  and assumed a uniform role. The manifest and verifier were corrected to
  actual production identity; healthy metadata was not rewritten.
- An initial recovery planning loop let SSH consume file-list standard input.
  The final loop uses `ssh -n`; `plan-complete.raw.log` and `canary.raw.log`
  show all seven destinations compared and exactly six missing artifacts.
- `overlap-restart.raw.log` retains the IPv6 SSH proxy connection closure on
  the third shared-JAR host. It was not treated as a successful update; the
  subsequent plan confirmed no restart had occurred before retry.
- `api-after-canary-capture.raw.log` retains a truncated third snapshot due to
  transport timeout. Complete compressed captures supersede it.
- `api-final-acceptance.raw.log` rejected one unchanged CDN host in `warming`
  state. It reached `alive` in the subsequent `api-stable` snapshots without
  further mutation.

Validation: ordered inventory/digest checks, per-host remote checks, heartbeat
acceptance, mutation audit and `git diff --check`. No source behavior or
`docs/task/` files changed, so application tests and task-only differential
sync are not applicable. The three existing task artifacts were restored only
on the missing Doubao installation. No user interface changed; browser visual
acceptance is not applicable to this operation. The tracked patch was reviewed
as manifest, template and operations documentation.
