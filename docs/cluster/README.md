# Pulse cluster manifests

| Manifest | Inventory tag | Maximum hosts | Production Agent JAR |
| --- | --- | ---: | --- |
| [CDN](cdn_new.manifest.json) | `cdn_new` | 50 | `a6500e3b…` with three explicit shared-JAR overrides |
| [Doubao](doubao.manifest.json) | `doubao` | 15 | `a6500e3b…` |

The manifests bind the exact ordered host scope, inventory source and digest,
Coordinator endpoints, Agent identity, Java runtime, task checksums, and recovery
templates. Inventory remains owned by fleet-ops; compare its current tag with
the manifest before every operation and update the manifest when membership
changes. A different whole-file inventory digest also requires reviewing the
selected tag; unrelated tag edits do not authorize expanding this scope.

The CDN inventory tag `cdn_new` maps to runtime cluster `cdn2`. Existing CDN
Agents use the historical role labels `cdn_new` or `unknown`; these are explicit
accepted existing values in its manifest. Newly restored Agents use `agent`.
Recovery preserves valid existing metadata and does not normalize all labels.

CDN's three Coordinator hosts share `/data24/otf/pulse/bin/pulse.jar` with their
Agent. Their `host_jar_overrides` pin the currently deployed Coordinator build.
Do not replace that JAR with the ordinary Agent build or restart the Coordinator
during Agent recovery.

## Recovery contract

```text
Current fleet-ops inventory + manifest
                  |
                  v
Dry-run -> Orthrus demand -> per-host SHA/service probe
                                  |
                        +---------+---------+
                        |                   |
                     healthy             missing
                        |                   |
                    unchanged      donor SHA validation
                                            |
                                            v
                                single-host recovery plan
                                            |
                                            v
                                 differential upload
                                            |
                                            v
                                Agent start + SHA verify
                                            |
                                            v
                              Coordinator heartbeat verify
```

Run all host operations through central-runtime `scripts/call.sh`, with the
manifest's exact inventory/tag and `--max-hosts`. Refresh Orthrus permissions
immediately before SSH verification. Keep raw per-host evidence under
`.tmp/auto-ops/`; write a new operation record under `docs/ops/`.

Recover the pinned JAR and tasks from the manifest's healthy `donor_host`,
verify their local SHA-256 values, and compare every destination before upload.
Validate the cached Linux JRE archive against `jre_archive_sha256` and the
installed executable against `java_binary_sha256`.

Render [the Agent environment](pulse-agent.env.template) with `HOST`, `CLUSTER`,
`COORDINATOR_URLS`, and the actual Tidelet `AREA`; the area must come from the
host's running Tidelet environment. Install [the systemd unit](pulse-agent.service)
only when absent. Preserve valid per-host environment and unit files.
Create the Agent log directory before starting its unit.

Start or restart the Agent when its executable/runtime/configuration was
restored. Task-only updates must preserve both Agent and Coordinator start
timestamps. Verify the running process's cluster, role, identity, Java version,
heap options and JAR age; a deployment summary alone is insufficient.

The [2026-11-27 recovery record](../ops/2026-11-27-cdn-doubao-agent-recovery.md)
binds this manifest snapshot to the exact production evidence and delivery
commits.
