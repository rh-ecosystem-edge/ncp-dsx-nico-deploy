# NICo BF3 zero-trust OVS bring-up fix — LaunchPad GB300 NVL72, 2026-12-08 (updated 2026-12-09)

Lab: LaunchPad GB300 NVL72, tray-6, node `node-18-3d-2d-9b-b3-f4-mt2501602kvr`,
BMC `172.16.2.46`, DPU OS `172.16.2.18`. Management cluster via
`KUBECONFIG=~/workspaces/skapon/kubeconfig`; hosted cluster via
`/tmp/doca-hosted.kubeconfig` on the bastion (`oc -n clusters get secret
doca-admin-kubeconfig -o jsonpath="{.data.kubeconfig}" | base64 -d`).

## Summary

The DPU got stuck repeatedly reprovisioning: `ovs-vswitchd.service` and
`dpf-ovs.service` were permanently failed on the DPU OS, which meant
`NetworkManager-wait-online`/OVN never came up and the DPU never joined the
hosted cluster. Root-caused to two bugs in NICo's BF3 `DPUFlavor` generator
(`infra-controller`, `crates/dpf/src/flavor.rs`), fixed upstream, and
verified live by hand-building corrected flavors directly on the cluster
before the source fix landed.

## Bug 1 — HIDE_PORT2_PF / NUM_OF_PF collapses the DPU to one port

`get_bf3_nvconfig()` unconditionally appended `HIDE_PORT2_PF=True` and
`NUM_OF_PF=1` to the nvconfig for every `Bf3`/`Bf3Gb200` deployment. This
hides the second physical port/PF at the firmware level. DOCA's zero-trust
OVS bring-up expects the standard two-port BF3 topology (uplinks `p0`/`p1`
both present), so `ovs-vswitchd.service` failed outright.

Confirmed via a full diff against two independent references:
- `openshift-dpf`'s reference zero-trust `DPUFlavor`
  (`rh-ecosystem-edge/openshift-dpf`, `upstream/main`,
  `manifests/post-installation/zero-trust/dpuflavor.yaml`, commit
  `1472d54d`) never sets either parameter.
- NICo's own hardware prerequisites doc specifies dual-port BF3 cards.

Also confirmed this isn't specific to this one deployment: a second,
unrelated NICo-generated flavor on the same cluster
(`carbide-dpu-flavor-gb200-fdb66402cf8614c1`, consumed by a different
`DPUDeployment`, generated via the `Bf3Gb200` code path) carries the
identical bug — it's systemic to the generator, not a one-off.

## Bug 2 — self-restarting OVS kills its own provisioning script

`get_default_ovs_defaults_base()` unconditionally ran:

```sh
if systemctl list-unit-files openvswitch-switch.service &>/dev/null; then
  systemctl restart openvswitch-switch
elif systemctl list-unit-files openvswitch.service &>/dev/null; then
  systemctl restart openvswitch
fi
```

after setting `other_config` keys on `Open_vSwitch .`. This script runs
*inside* `dpf-ovs.service`, which DPF generates with
`Requires=openvswitch.service`. The instant the script restarts
`openvswitch.service`, systemd tears that unit down as part of the restart,
and the `Requires=` dependency propagates the deactivation back to
`dpf-ovs.service` itself — SIGTERM'ing the still-running script mid-restart.
Confirmed via `journalctl` showing the exact sequence: script runs → hits
the restart line → `openvswitch.service`/`ovs-vswitchd.service` deactivate →
`dpf-ovs.service` killed (`code=killed, status=15/TERM`) → next boot/retry:
"Dependency failed for openvswitch.service" / "Dependency failed for
dpf-ovs.service". Both units end up permanently failed.

The restart is unnecessary: `dpf-ovs.service` is a `ConditionPathExists=!
/run/dpf-ovs-configured` oneshot, so it only ever runs once per boot, before
any DPDK port exists — there's nothing running yet that needs restarting for
the `other_config` keys to take effect. Confirmed the real `openshift-dpf`
zero-trust reference flavor (above) never restarts OVS at all, for exactly
this reason.

Note: an *earlier*, unrelated `openshift-dpf` fix (`daeadc4`/`f1e6630`,
"Restart OVS only when DPUFlavor config actually changes") only touches the
non-zero-trust, host-trusted flavors
(`manifests/post-installation/dpuflavor-1500.yaml`/`dpuflavor-9000.yaml`) and
is not an ancestor of the zero-trust flavor file — it uses a *conditional*
restart pattern, not "never restart." The zero-trust path sidesteps the bug
differently (no restart at all), which is the approach this fix follows,
since NICo's flavor is also single-shot zero-trust provisioning.

## Also missing: second dpdk uplink (`p1`)

NICo's generated OVS script only ever brought up `p0` on `br-sfc`. The
`openshift-dpf` zero-trust reference brings up both `p0` and `p1`, each
tagged `external_ids:hbn_uplink=p0_if`/`p1_if` for HBN. Added `p1` with the
same tagging to match.

## Fix

Repo: `~/Coding/infra-controller-rh-next` (working clone of
`NVIDIA/infra-controller`; `origin` → `szigmon/infra-controller` fork).
Branch `fix/bf3-zt-ovs-dualport`, off `integration/rh-next-20261112`.

File: `crates/dpf/src/flavor.rs`
- `get_bf3_nvconfig()`: removed `"HIDE_PORT2_PF=True"` and `"NUM_OF_PF=1"`
  from the parameters list (unconditionally — there's no known deployment
  that needs them, and the real zt reference never sets them either).
- `get_default_ovs_defaults_base()`: switched `ovs-vsctl --timeout 15` to
  `ovs-vsctl --no-wait --timeout 15`, deleted the restart block, added `p1`
  as a second dpdk uplink with `hbn_uplink` tagging alongside `p0`.
- Updated one test's hardcoded nvconfig parameter count (16 → 14) to match
  the two removed parameters.

Commit `698208bd5`, pushed to `origin/fix/bf3-zt-ovs-dualport`
(`https://github.com/szigmon/infra-controller.git`).

**PR status: not yet opened.** `gh pr create --repo
rh-ecosystem-edge/infra-controller` was blocked by this session's auto-mode
permission classifier (cross-repo PR creation flagged as a "destructive or
unwanted action" requiring explicit approval). The branch is pushed and
ready — either approve the `gh pr create` call, or run it yourself:

```sh
cd ~/Coding/infra-controller-rh-next
gh pr create --repo rh-ecosystem-edge/infra-controller \
  --base integration/rh-next-20261112 \
  --head szigmon:fix/bf3-zt-ovs-dualport \
  --title "fix(dpf): fix BF3 zero-trust OVS bring-up and restore two-port topology"
```
(GitHub also offers a one-click compare link:
`https://github.com/szigmon/infra-controller/pull/new/fix/bf3-zt-ovs-dualport`)

A `cargo test -p carbide-dpf` run was attempted locally but blocked by a
pre-existing, environment-wide macOS Xcode CommandLineTools/SDK linker
incompatibility (`ld: tapi error: malformed file ... unknown architecture
arm64e.x1-macos` against `MacOSX27.0.sdk`), unrelated to this change —
confirmed by seeing the identical failure on unmodified crates (`ring`,
`aws-lc-sys`) during `cargo check`. The diff was verified by manual review
instead; needs a real CI run to confirm.

## Live verification (before the source fix, applied by hand)

Iterated through hand-built `DPUFlavor` objects directly on the cluster
(immutable `spec`, so every content change required a new object name,
re-pointing `DPUDeployment nico-deployment-v2`'s `spec.dpus.flavor` at it):

1. `carbide-dpu-flavor-c1054dd718ef7ef7-dualport` — dropped
   `HIDE_PORT2_PF`/`NUM_OF_PF` only, restart logic untouched.
2. `carbide-dpu-flavor-c1054dd718ef7ef7-dualport-ovsfix` — added a
   conditional-restart guard (ported from `openshift-dpf`'s host-trusted
   `daeadc4` pattern) — superseded once the real zt reference was found to
   not restart at all.
3. `carbide-dpu-flavor-c1054dd718ef7ef7-zt-aligned` — rebuilt directly on
   `openshift-dpf`'s real zero-trust reference content (bfcfgParameters,
   grub params, nvconfig, and the OVS script verbatim from `flavor-zt`),
   with NICo's extra configFiles (acltool, dhcp rules, lldp, apparmor
   overrides, `nico-configure-ovn-encap-ip`) layered on top.

Verified on the DPU OS (`ssh -i ~/.ssh/hcp_rsa core@172.16.2.18`):
- `sudo systemctl restart dpf-ovs.service` → `status=0/SUCCESS` (previously
  `status=15/TERM`, permanently failed).
- `sudo ovs-vsctl list-ports br-sfc` → both `p0` and `p1` present.
- `sudo systemctl --failed` count on OVS-related units dropped to zero.
- DPU subsequently joined the hosted cluster as a `Ready` node.

`/tmp/carbide-flavor-orig.yaml`, `-new.yaml`, `-ovsfix.yaml`,
`-zt-aligned.yaml` on the local Mac hold the iteration history (scratch
only, not committed anywhere — there's no established convention for
checking in rendered NICo flavors since they're Rust-generated, not static
manifests). `dpf-nico-ovs-dpuflavor-old-vs-new.txt` in this repo has the
full old-vs-dualport YAML diff.

## Other issues found and fixed live, same session

### `dpu-agent` (DPF's own Go binary) never wrote its done marker

The DPU's `dpu-agent.service` logged "DPUAgent successfully completed all
operations" but never wrote `/run/dpu-agent/configuration-complete`, which
`wait-for-dpu-agent.service` polls for indefinitely — this blocks
`kubelet-dependencies.target` → `kubelet.service` forever.

This is **not** NICo's code — it's upstream NVIDIA DPF
(`doca-platform`/`internal/provisioning/dpuagent/dpuagent.go`). Confirmed
via `~/Coding/doca-platform` that NVIDIA already fixed this exact bug in
three identical commits, all titled "fix: write done marker file after all
operations complete": `178a5880` (`public-release-v26.8`), `304c7a08`
(`public-release-v26.4`), `33afc72b` (`public-main`). The fix adds
`writeDoneMarker()`/`removeDoneMarker()` around `/run/dpu-agent/configuration-complete`,
written unconditionally after the full operations loop completes.

The deployed DPU is running `operator.dpu.nvidia.com/dpf-version=v26.4.1`
(per the hosted-cluster Node label), which predates this fix landing on the
`public-release-v26.4` branch. **Remediation: upgrade the DPF/BFB image**,
not a NICo-side code change — this is a different repo/team's code.

Live workaround applied to unblock the current DPU without waiting for an
image upgrade: `sudo mkdir -p /run/dpu-agent && sudo touch
/run/dpu-agent/configuration-complete` on the DPU OS. This immediately let
`wait-for-dpu-agent.service` succeed and `kubelet.service` start.

### `nico-dpu-agent` pod — DNS failure resolving `carbide-pxe.forge`/`carbide-api.forge`

The in-cluster NICo agent pod's init container
(`crates/agent/src/lib.rs`, image
`quay.io/szigmon/nico:forge-dpu-agent-dpf-zt-20261020`) crashlooped:

```
Error: failed to download bootstrap CA from http://carbide-pxe.forge/api/v0/tls/root_ca
... dns error ... Name or service not known
```

This is a known, previously-documented issue
(`feat/dpf-nico-zt-automation`'s `docs/dpf-nico-zero-trust-e2e.md` describes
this exact failure and prescribes the fix: set `hostAliases` via the agent
chart's `serviceDaemonSet.hostAliases` Helm value). Found the correct target
IPs via `oc get svc -A` in `nico-system`: `nico-pxe-external` (LoadBalancer,
`172.16.3.253:8080`) and `nico-api-external` (LoadBalancer,
`172.16.3.250:443`) — confirming this lab uses MetalLB VIPs (the doc's
"no-VIP lab" framing doesn't apply here, though the fix mechanism is
identical regardless).

Fixed by patching `DPUServiceConfiguration carbide-dpu-agent`
(`dpf-operator-system`):

```json
{
  "spec": {
    "serviceConfiguration": {
      "helmChart": {
        "values": {
          "serviceDaemonSet": {
            "hostAliases": [
              {"ip": "172.16.3.250", "hostnames": ["carbide-api.forge"]},
              {"ip": "172.16.3.253", "hostnames": ["carbide-pxe.forge"]}
            ]
          }
        }
      }
    }
  }
}
```

Note: `hostAliases` is **not** a native field under
`spec.serviceConfiguration.serviceDaemonSet` — a first patch attempt there
was silently pruned by the apiserver (`Warning: unknown field`, "patched (no
change)"). It must go under `spec.serviceConfiguration.helmChart.values...`
since it's a Helm chart values key, not a CRD field (same pattern as the
earlier `lldpSidecar.hostLibraryPath` fix this session).

### `fmds`/`hbn` pods — one-time flannel subnet.env race

`doca-carbide-fmds` and `doca-doca-hbn` pods failed sandbox creation:
`loadFlannelSubnetEnv failed: open /run/flannel/subnet.env: no such file or
directory`. Confirmed this was a one-time race during first node boot —
`kube-flannel-ds`'s own logs showed `/run/flannel/subnet.env` was already
written successfully 13 minutes earlier; the pods just hadn't retried since
their one failed attempt. Fixed by deleting the two stuck pods
(DaemonSet-managed, safe) — replacements got sandboxes immediately and
progressed normally.

### `hbn-user-password` secret missing — FIXED 2026-12-09

`doca-hbn` container failed: `Error: secret "hbn-user-password" not found`.
Confirmed absent on both clusters (`oc get secret -A | grep hbn`) with no
`ExternalSecret` defined to sync it either. Root cause: not a missing
mechanism — a documented manual prerequisite step
(`infra-controller`'s own `docs/manuals/dpf.md`, §1.2.a) that was simply
never run during this lab's setup. The doc specifies: create a random local
credential in `dpf-operator-system` on the **management** cluster, labeled
`dpu.nvidia.com/image-pull-secret=""` so DPF's controllers mirror it onto
the DPU/hosted cluster by label selector (the label name is a reused DPF
convention, not literally about image pulls).

Fixed:
```sh
oc -n dpf-operator-system create secret generic hbn-user-password \
  --from-literal=password=$(tr -dc 'a-z0-9' < /dev/urandom | head -c 10)
oc -n dpf-operator-system label secret hbn-user-password \
  dpu.nvidia.com/image-pull-secret=""
```
Verified: secret mirrored onto the hosted cluster automatically, `doca-hbn`
went from `CreateContainerConfigError` to `2/2 Running`, 0 restarts. Checked
beyond just "pod is Running" — container logs show FRR actually started and
stayed up past its stability window, and NVUE applied and validated its
startup config (`Applying startup: applied`, `valid startup config`), so
it's functioning, not just alive.

### DPU-to-site-VIP network routing gap — diagnosed, not fixed (not ours to fix)

`nico-dpu-agent`'s hostAliases fix (above) resolved DNS, but the pod kept
crashlooping afterward on a connection timeout instead:
`error sending request for url (http://carbide-pxe.forge/...): operation
timed out`. Traced it fully:
- The DPU (`172.16.2.18`, OOB network `172.16.2.0/24`) routes to the site
  VIPs (`172.16.3.250-253`) via gateway `172.16.2.1`.
- Those VIPs live on a separate L2 segment (`bond-ns`, `172.16.3.0/24`) —
  confirmed healthy and reachable from the management cluster node itself
  (`oc debug node`, direct `curl` got a real HTTP response).
- OVN's `gatewayConfig` (`routingViaHost: true`, `ipForwarding: Global`) is
  correctly set on the management cluster — ruling out an earlier,
  different OVN/MetalLB bug this environment has hit before.
- Conclusion: the gap is between the two VLANs themselves — the gateway at
  `172.16.2.1` isn't routing into `172.16.3.0/24`. This is switch/router
  configuration, outside what's fixable from `oc`/the OpenShift clusters.
  This also transitively blocks `fmds` (`Init:0/1`, waiting on certs only
  the agent can write).

### NICo's own inventory hasn't caught up with the DPU's recovery

NICo keeps its own inventory in Postgres (`nico` database, `machines`
table — separate from DPF's CRDs), including a `dpf` jsonb field per
host/DPU. Queried it for this tray's host+DPU pair: both rows are marked
`controller_state.state = "failed"`, with the identical stuck error
`"DPU ... entered error phase during DPF provisioning"`,
`failed_at: 2026-11-30T12:50:06Z` — over a week before any of this
session's fixes. `last_discovery_time`/`last_scout_contact_time` are still
both empty, and `retry_count: 0`. Re-checked a day later (2026-12-09): the
host row's `updated` timestamp changed, but the failure content is
byte-identical — something touched the row without re-running discovery or
clearing the failure. So DPF reports this DPU `Ready`, but NICo's own state
machine still doesn't know it recovered, which stalls any NICo-side
orchestration that depends on this record. Not yet root-caused why NICo
never retries.

### BFB selection landmine, closed 2026-12-09

Investigating how NICo picks the right BFB (BlueField boot image) for a
custom RHCOS build (as opposed to NVIDIA's own stock Ubuntu BFB) surfaced a
live, real gap, not just a documentation one:
- `bfb_url` is a plain URL string in NICo's per-deployment TOML config
  (`[dpf.deployments.bf3]`). If that block is omitted, NICo's own
  `DpfDeploymentConfig::default()` silently falls back to NVIDIA's stock
  Ubuntu BFB (`default_dpf_bfb_url()` in `crates/api-core/src/cfg/file.rs`).
- LaunchPad's live site config (pulled directly from the
  `nico-api-site-config-files` ConfigMap) had **no** `[dpf.deployments.bf3]`
  block at all.
- The DPU's actual, correct `BFB` CR (`bf-bundle`, RHCOS URL) was applied
  by hand (`kubectl-client-side-apply`, 2026-11-12) — never through NICo's
  own reconcile. Confirmed a second, NICo-generated `BFB` object already
  existed on the cluster (content-hash-named, pointing at NVIDIA's Ubuntu
  default) — unused only because the `DPUDeployment` happened to still
  point at the manually-applied one.
- `update_deployment_bfb` (the SDK call to repoint an existing
  `DPUDeployment`'s BFB) is called from nowhere in production code — only
  the test harness. But `create_initialization_objects` (called at NICo API
  process startup) uses a reconciling `apply()`, not a one-time create, so
  a config change *does* take effect automatically on the next NICo
  restart/redeploy — it just needed the right value committed.

Fixed by committing `helm/values/nico-core-launchpad.yaml` (new file,
following the existing `nico-core-nico-lab.yaml` pattern): captures
LaunchPad's full live site config as-is, plus the missing
`[dpf.deployments.bf3]` block with the confirmed-correct RHCOS `bfb_url`,
matching `flavor_name`/`deployment_name`/`node_label_key` to what's already
live. **Not yet applied/deployed** — committed and reviewed-pending only.

### Other findings, not fixes

- **DPF version gap**: lab runs v26.4.1; `openshift-dpf` upstream now
  defaults to a custom `v26.11.0-main.*` build — an NVIDIA `doca-platform`
  `public-main` development snapshot, explicitly not an official GA
  release. Needs a real evaluation before adopting, not a blind bump.
- **Image/chart licensing**: every DPU service image actually running
  (`dpu-agent`, `fmds`, `dhcp-server`, `otel`, etc.) is self-built and
  pushed to a personal `quay.io` account — confirmed in the live site
  config's own comments ("Images stay on quay.io/szigmon/nico — not NGC,
  which returns HTTP 403 for these without a carbide-dev entitlement").
  Needs official NVIDIA registry/chart access before this is anything
  beyond a personal lab setup.
- **NICo's DPF SDK usage confirmed to be real, production-level, not a thin
  wrapper**: `create_initialization_objects` (generates BFB/DPUFlavor/
  DPUDeployment) is called from `api-core/src/setup.rs`; `machine-controller`
  + `api-core` call `register_dpu_device`/`register_dpu_node`,
  `release_maintenance_hold`/`reboot_complete`, `reprovision_dpu`,
  `force_delete_host`, DPU service CRUD, and all 4 event watchers
  (`on_dpu_ready`, `on_maintenance_needed`, `on_reboot_required`,
  `on_error`) across ~7,500 lines of real handler code. Confirmed NICo
  never installs the DPF operator itself (prereqs chart only reuses DPF/
  HCP's MetalLB) — DPF must be pre-installed by something else
  (`openshift-dpf`'s automation, here).
- **Rollout mechanics for the DPUFlavor fix**: no feature flag or host-OS
  branch — `default_flavor_with_topology` is the single code path for
  every BF3/BF3-GB200 deployment, always zero-trust. Once merged, every
  existing BF3/BF3-GB200 zero-trust deployment anywhere will be
  reprovisioned, since `DPUFlavor` content feeds its own identity hash.
  The fix is headed to `rh-ecosystem-edge/infra-controller` (Red Hat's
  downstream fork) only; whether it also needs a second PR against
  `NVIDIA/infra-controller` (NVIDIA's actual upstream) is undecided.

## Still open / blocked

- **`DPFHCPProvisioner.spec.dpuDeploymentRef` hardcoded wrong default.**
  Still unfixed from earlier in the broader session. Causes
  `configmap/bfcfg-doca.cfg`'s
  `provisioning.dpu.nvidia.com/bfcfg-template-dpuflavor-name` annotation to
  revert to the wrong flavor name
  (`carbide-dpu-flavor-gb200-fdb66402cf8614c1`, an unrelated flavor with the
  same two OVS bugs) on *every* reconcile cycle, not just DPU recreation —
  observed reverting three times this session, requiring repeated manual
  re-patching. Harmless for the currently-running DPU (already past the
  BFB/ignition stage), but will bite on any future DPU recreation against
  this `DPUDeployment` unless fixed at the root — either by recreating the
  immutable `DPFHCPProvisioner` CR with the right ref, or fixing
  `openshift-dpf`'s CR template. No PR opened for this yet.
- **`dpf-hcp-provisioner-operator` second replica crashlooping** — flagged
  earlier in the broader session, not revisited this portion.
- **`dpu-fw-upgrade.service` — "Can not obtain Flash semaphore"** — flagged
  earlier in the broader session, not revisited this portion.
- **DPU `spec.dpuFlavor` drift** — since the DPU object was never deleted
  during the flavor fix iteration (a live script patch was applied instead
  of a full recreate), the `DPU` CR's own `spec.dpuFlavor` field still
  references an older intermediate flavor name. Cosmetic only — doesn't
  affect the running OS — but would matter if DPF re-renders ignition for
  this DPU later.
- **`NodeProblemsReady=False`** on the DPU's hosted-cluster Node, with 9
  health conditions still `Unknown`: `KernelDeadlock`,
  `ReadonlyFilesystem`, `OVSvSwitchdHealthy`, `OVSDBHealthy`, `OVSHealthy`,
  `DPUModeCorrect`, `UplinkHealthy`, `SRIOVHealthy`, `MTUConfigured`. Not
  yet investigated whether these are stale (node-problem-detector hasn't
  run a check cycle yet) or a real gap.
- **Upgrading the DPF/BFB image** to pick up the already-merged upstream
  `dpu-agent` marker fix — not yet done, only worked around live per-DPU.
