# NICo + DPF Zero-Trust on OpenShift — Implementation Guide

**This is the single place listing every code fix and manual step needed to
reproduce this deployment.** It supersedes the scattered per-finding notes
elsewhere in this repo — if something here conflicts with an older note,
this file wins.

Validated on DPF **v26.4.1**, NVIDIA LaunchPad GB300 NVL72, BlueField-3,
RHCOS. **Not yet re-validated on any newer DPF version** — see the version
note at the bottom before relying on this for a new deployment.

Follow in order. Each step says whether it's a one-time prerequisite, a
config change, or a code fix, and exactly where that fix lives and its
current merge status.

## Prerequisites (assumed done before this guide starts)

- DPF operator pre-installed on the management cluster. **NICo never
  installs DPF itself** — it only consumes DPF's CRDs (`BFB`, `DPUFlavor`,
  `DPUDeployment`, `DPUCluster`, `DPU`).
- A HyperShift-hosted cluster target for the DPU to join (`DPUCluster`
  object, `Ready`).
- An RHCOS BFB image available at a URL NICo's config can reference.

## Step 1 — Point NICo at the right BFB (config, not code)

If `bfb_url` isn't set explicitly, NICo silently falls back to NVIDIA's
stock Ubuntu BFB — wrong for RHCOS.

In the site's NICo values file (`helm/values/nico-core-<site>.yaml`):

```toml
[dpf]
enabled = true

[dpf.deployments.bf3]
bfb_url = "https://<your-rhcos-bfb-url>"
flavor_name = "<your-flavor-name>"
deployment_name = "<your-deployment-name>"
node_label_key = "carbide.nvidia.com/controlled.node.v2"
```

This file is per-site and intentionally gitignored. Apply with
`make deploy-site SITE=<name>` (dry-run/diff first on a live site).

## Step 2 — Fix NICo's BF3 DPUFlavor generator (code fix, required)

`crates/dpf/src/flavor.rs` in `infra-controller` generates every BF3/
BF3-GB200 zero-trust `DPUFlavor` unconditionally, one code path, no
host-OS branch. As shipped it has two bugs that break OVS on real hardware:

1. `get_bf3_nvconfig()` sets `HIDE_PORT2_PF=True`/`NUM_OF_PF=1`
   unconditionally — collapses the DPU to one visible PF; OVS expects both
   ports' uplinks/representors to exist.
2. The generated OVS bring-up script restarts OVS from inside a flow that
   `dpf-ovs.service` requires OVS to already be running for — a systemd
   dependency loop that kills its own provisioning service.

**Status:** fixed, **PR open**: https://github.com/rh-ecosystem-edge/infra-controller/pull/4
(base `next` — the first compare link pointed at `integration/rh-next-20261112`,
which checking actual PR history showed nobody targets; re-cherry-picked
onto `next` before opening).

**Consequence:** `DPUFlavor` content feeds its own identity hash. Merging
this reprovisions every existing BF3/BF3-GB200 zero-trust deployment, not
just new ones.

**Until merged**, apply by hand: diff your generated `DPUFlavor` against
`helm/values/reference/dpuflavor-working-launchpad-zt-aligned.yaml` (saved
known-good version in this repo) and reconcile.

## Step 3 — Create `hbn-user-password` (manual prerequisite, easy to miss)

Documented one-time step (`infra-controller`'s `docs/manuals/dpf.md`
§1.2.a). Without it, the HBN DPUService can't start.

```bash
oc create secret generic hbn-user-password \
  --from-literal=password="$(openssl rand -base64 24)" \
  -n dpf-operator-system

oc label secret hbn-user-password \
  dpu.nvidia.com/image-pull-secret="" \
  -n dpf-operator-system
```

The label makes DPF mirror the secret onto the hosted cluster
automatically — confirm it appeared there within a few seconds, and that
the FRR routing daemon inside `doca-hbn` actually came up, not just pod
status.

## Step 4 — HCP provisioner operator fixes

Three separate fixes in `dpf-hcp-provisioner-operator`, not all merged:

- **PR #353** "Mark HCP DPU flavors for large bf.cfg" — **open**, tracking.
- **PR #383** "Skip legacy VF MAC setup in zero trust mode" — **open**,
  tracking.
- `fix/dpu-nvconfig-query-retry` — retries `mstconfig ... query` up to 12x
  over 6 minutes instead of failing on the first transient error right
  after boot (device/driver still settling). **Fixed, pushed** to
  `szigmon/dpf-hcp-provisioner-operator`. **PR not yet opened** — and before
  it is, note this is a blind retry/backoff around a race condition, not a
  real readiness check on the device. It unblocks a redeploy, but isn't
  clean enough to hand a reviewer as-is; worth replacing the sleep loop
  with an actual device-ready check first.

## Step 5 — Two already-open upstream fixes (NVIDIA's own repo, no action needed beyond tracking)

- **PR #8609** "Match DPU capability labels by presence" (`dsx-ai-factory/
  infra-controller`) — NICo's generated `dpuNodeSelector` required an exact
  `"true"` value but NFD emits this label empty.
- **PR #8183** "feat(dpf): reuse an externally installed DPF platform"
  (`dsx-ai-factory/infra-controller`) — bundled fix for DPU reboot handling
  reading the host's BMC IP from the wrong field (`DPU.spec.bmcIP`, which
  is the DPU's own BMC, not the host's).

## Step 6 — Submodule pin is stale; two "fixes" here are actually already upstream (no PR needed)

Earlier notes in this guide claimed two OpenShift compatibility bugs in
`migration-job.yaml` (hardcoded `username` key breaking Crunchy PGO,
hardcoded `runAsUser: 1000`/`fsGroup: 1000` breaking `restricted-v2` SCC)
still needed a PR. **Checked again before opening one — both are already
fixed on NVIDIA's actual upstream** (`NVIDIA/infra-controller` and
`dsx-ai-factory/infra-controller` are the same repo, confirmed identical
`main` tip), via a more general mechanism than what this repo's vendored
copy has: a configurable `envFrom.databaseCredentials.usernameKey` (default
`username`, override to `user` for Crunchy) and an optional
`podSecurityContext` block (omit it entirely, SCC auto-assigns).

**The real gap:** `helm/vendor/infra-controller` (this repo's submodule) is
pinned to `42afd7711`, which predates both fixes and isn't even an ancestor
of current upstream `main` (1620+ commits behind). So this deployment is
still exposed to the original bugs until that pin is bumped forward, plus
a values override added:

```yaml
envFrom:
  databaseCredentials:
    usernameKey: user
```

for both `nico-api` and `nico-rest-db`'s database-credentials values (exact
path depends on each chart's values schema — check at bump time). No code
PR needed; this is a submodule-bump-plus-values-override task.

## Step 7 — Registry endpoint fix (open PR, now mergeable)

**PR open**: https://github.com/rh-ecosystem-edge/openshift-dpf/pull/480
(had been open since October, unmergeable since Nov 1; rebased onto
current `main` and a real conflict resolved — upstream had deliberately
dropped a privileged SCC grant this branch still called, so that call was
dropped rather than restored).

Idempotently points DPF's `provisioningController.registry` at the real
reachable `bfb-registry` NodePort address instead of leaving it
unconfigured. **Not confirmed this was actually LaunchPad's blocker** —
DPF has its own fallback (in-cluster service name, or the pod's `NODE_IP`)
which may or may not have been reachable from the DPU's isolated network
here. Check before assuming it's required:
`oc get dpfoperatorconfig -n dpf-operator-system dpfoperatorconfig -o jsonpath='{.spec.provisioningController.registry}'`.
If that's already set, this PR is a general automation fix, not something
LaunchPad specifically needed.

## Step 8 — DNS fix for the DPU agent (already-known OpenShift gap)

`hostAliases` entry added via Helm values so the DPU agent can resolve the
management API/PXE endpoints — confirmed applied and present in the pod
spec. Not sufficient end-to-end alone; see the network gap below.

## Step 9 — DPUDevice duplicate-serial race on reprovision (diagnostic fix open, root cause still unknown)

Hit live while recovering a host stuck in NICo's `Failed` state (cause
`DpfProvisioning`, no automated recovery — see the inventory note below).
`nico-admin-cli dpu reprovision restart` itself is broken (separate CLI bug:
it always sets `dpu_id` even when the server requires `host_id`-only for
`restart`; `dpu reprovision set` works around it). After `machine
force-delete` + rediscovery, the host reliably fails again with:

```
DPUDevice/DPUNode creation failed ... admission webhook "vdpudevice.kb.io"
denied the request: DPUDevice ... is invalid: spec.serialNumber: Duplicate
value: "MT2501602KVR"
```

**Root cause, confirmed in code:** `register_dpu_device_internal()` in
`crates/dpf/src/sdk.rs` (~line 3585) only recovers from a Kubernetes-native
`AlreadyExists`/`Conflict` (409) error when creating a `DPUDevice`. It does
**not** check for an existing `DPUDevice` with the same `spec.serialNumber`
under a *different* CR name — so when something else has already created a
`DPUDevice` named `mt2501602kvr` (serial-based name) for this device, NICo's
own attempt to create its correctly-named `device-<mac-id>` DPUDevice for the
same serial gets a 422 admission-webhook rejection instead of a 409, falls
through the `is_already_exists()/is_conflict()` guard, and hard-fails with no
recovery. Reproduced twice in a row, identically, after two separate
force-delete-and-rediscover cycles — this is a deterministic race, not stale
leftover state.

**Open question:** NICo-on-DPF is NVIDIA's own supported combination, so this
race shouldn't exist generically — it may be specific to something in this
OpenShift deployment (e.g. NFD/node-labeling timing, or an extra reconcile
pass triggered by OpenShift's admission chain) rather than a bug in
upstream NICo+DPF itself. Not yet confirmed either way — needs reproducing
against a non-OpenShift DPF+NICo reference deployment, or finding what
actually creates the `mt2501602kvr`-named CR (not present anywhere in
`infra-controller`'s own code — likely DPF's native device auto-discovery,
outside this repo).

**Status:** diagnostic fix **PR open**:
https://github.com/rh-ecosystem-edge/infra-controller/pull/5 (base `next`).
Detects the 422 `spec.serialNumber` rejection specifically, looks up the
colliding `DPUDevice` by serial, and returns a clear error naming it instead
of the opaque webhook message. **Does not auto-remediate** — ownership of the
colliding CR isn't known from this code path, so deleting/adopting it
automatically felt like the wrong default. Not locally compiled/tested (this
machine's Rust toolchain has an unrelated linker/SDK issue affecting
`rustls`/`aws-lc-sys`, reproduced in both a native toolchain and a fresh
`rust:1.97.1` container); verified by manual review only — needs CI to
confirm before merge.

**Still open:** what actually creates the serial-named `DPUDevice`
(`mt2501602kvr`) in the first place. Not present anywhere in
`infra-controller`'s own code — likely DPF's native device auto-discovery,
outside this repo. Until that's found, every force-delete/reprovision cycle
on an affected host will still hit this error, just with a clear message
instead of an opaque one.

## Outstanding, non-code item: RHCOS BFB builder pipeline

`rhcos-bfb-builder` (64k-page-kernel support for DOCA 3.2 — not needed for
the current v26.4.1 lab, but part of the real build pipeline, not "just a
URL" as earlier notes implied). Its canonical repo
`rh-ecosystem-edge/rhcos-bfb-builder` is **archived/read-only on GitHub**.
A better, already-reviewed implementation exists on
`szigmon/rhcos-bfb-builder` branch `doca-3.2-64k-support`, but there is
currently **no PR destination** since the canonical repo can't take PRs.
Needs a decision on where this repo's work should actually land.

## What this guide does *not* get you to "fully working" yet

- **Network routing gap**: the DPU's OOB VLAN doesn't currently reach the
  site's VIP network. DNS resolves (Step 9's fix), but the connection still
  fails. OVN config confirmed correct and the VIP confirmed healthy from a
  node on that VLAN, so this points at a switch/router config gap — not
  confirmed down to the exact hop (no packet trace done yet). Blocks the
  DPU agent and, transitively, `fmds`.
- **Host BMC Redfish must be healthy** for NICo's own host discovery to
  complete. Not required for the DPU's own provisioning (which reached
  `Ready` via PXE, not Redfish) but required for host-side onboarding and
  any future delete-and-reprovision cycle. The BMC's web console/KVM works
  fine — it's specifically the Redfish daemon that's down (`503
  ServiceInUnknownState`). Worth trying a Redfish service restart from the
  BMC's own web UI before treating this as something needing an outside
  BMC-admin team.
- **NICo's own inventory won't reflect reality until manually reset.**
  Confirmed via direct DB query and `nico-api` logs: this is intentional
  by-design behavior (a machine marked `failed` is never auto-retried), not
  a bug — but it means NICo's dashboard will keep showing this host/DPU as
  failed until someone resets it, even after every fix above is live.
- **`DPFHCPProvisioner` flavor-reference bug**: a hardcoded default reverts
  flavor selection on every reconcile. Harmless for an already-provisioned
  DPU, will bite on recreation.
- **`bfb_url` has no guardrail**: if Step 1's config block is ever omitted
  again, it silently falls back to the wrong default with no error.
- **No NVIDIA registry access**: DPU service images (`dpu-agent`, `fmds`)
  are self-built and hosted on a personal quay.io account. Need real
  NGC/nvcr.io access before this is more than a personal lab setup.
- No scripted end-to-end test (delete DPU → reprovision → Ready) exists —
  everything above was validated once, by hand, on one rig.

## DPF version — read before reusing this guide on a new deployment

Everything above was validated on DPF **v26.4.1**. The upstream reference
automation (`openshift-dpf`) has already moved to a `v26.11.0-main.*`
build — an NVIDIA `doca-platform` development snapshot, **explicitly not an
official GA release**. Migrating is its own task: evaluate the correct GA
target first, don't assume v26.11 is it, and re-validate every step in this
guide against whatever version is chosen before trusting it unchanged. (One
known plus: that newer line already includes a fix for the `dpu-agent`
kubelet-readiness marker bug, confirmed via matching upstream commits.)

## Reference files in this repo

- `helm/values/reference/dpuflavor-working-launchpad-zt-aligned.yaml` —
  the exact known-good `DPUFlavor`, for diffing/reconciling until Step 2's
  code fix merges.
- `dpf-nico-master-status-20261208.md` — fuller narrative status, written
  before this guide was made the canonical source; check dates if the two
  disagree.
- `dpf-nico-bf3-zt-ovs-dualport-fix-20261208.md` — full technical
  narrative and evidence for the Step 2 finding.
