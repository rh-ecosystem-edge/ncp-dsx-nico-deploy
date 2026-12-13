# NICo + DPF Zero-Trust on OpenShift — Implementation Guide

What it actually took to get a BlueField-3 DPU provisioning end-to-end
through NICo + DPF zero-trust on OpenShift (RHCOS), validated on an NVIDIA
LaunchPad GB300 NVL72 rig. Follow in order; each step notes whether it's a
one-time prerequisite, a config change, or a code fix (and where that code
fix currently lives).

## Prerequisites (assumed done before this guide starts)

- DPF operator pre-installed on the management cluster. **NICo never installs
  DPF itself** — it only consumes DPF's CRDs (`BFB`, `DPUFlavor`,
  `DPUDeployment`, `DPUCluster`, `DPU`). If DPF isn't already there, install
  it first via `openshift-dpf`'s automation or by hand.
- A HyperShift-hosted cluster target for the DPU to join (`DPUCluster`
  object, `Ready`).
- An RHCOS BFB image available at a URL NICo's config can reference
  (ours: `rhcos.mirror.openshift.com/.../rhcos-....aarch64.bfb`).

## Step 1 — Point NICo at the right BFB (config, not code)

NICo generates its own `BFB`/`DPUFlavor`/`DPUDeployment` objects at startup
from its site config. If you don't set `bfb_url` explicitly, it silently
falls back to NVIDIA's own default (a stock Ubuntu BFB) — wrong for RHCOS.

In the site's NICo values file (`helm/values/nico-core-<site>.yaml`, under
`nico-api.siteConfig.nicoApiSiteConfig`):

```toml
[dpf]
enabled = true

[dpf.deployments.bf3]
bfb_url = "https://<your-rhcos-bfb-url>"
flavor_name = "<your-flavor-name>"
deployment_name = "<your-deployment-name>"
node_label_key = "carbide.nvidia.com/controlled.node.v2"
```

This file is per-site and intentionally **gitignored** (`helm/values/
nico-core-*.yaml` — "never commit real site values"). Every site keeps its
own copy locally; it's not meant to be shared via git. Apply with:
`make deploy-site SITE=<name>`.

## Step 2 — Fix NICo's BF3 DPUFlavor generator (code fix)

NICo's own code — not DPF's — generates the `DPUFlavor` content for every
BF3/BF3-GB200 zero-trust deployment unconditionally (one code path, no
host-OS branch: `crates/dpf/src/flavor.rs` in `infra-controller`). As
shipped, it has two bugs that break OVS on real hardware:

1. `get_bf3_nvconfig()` sets `HIDE_PORT2_PF=True`/`NUM_OF_PF=1`
   unconditionally — collapses the DPU to one visible PF; OVS expects both
   ports' uplinks/representors to exist.
2. The generated OVS bring-up script restarts OVS from inside a flow that
   `dpf-ovs.service` requires OVS to already be running for — a systemd
   dependency loop that kills its own provisioning service.

**Where the fix lives today:** `szigmon/infra-controller`, branch
`fix/bf3-zt-ovs-dualport` — pushed, PR not yet opened against
`rh-ecosystem-edge/infra-controller` (Red Hat's downstream fork, not
NVIDIA's upstream). Open it here:
https://github.com/rh-ecosystem-edge/infra-controller/compare/integration/rh-next-20261112...szigmon:infra-controller:fix/bf3-zt-ovs-dualport?expand=1

**Important consequence, not optional reading:** `DPUFlavor` content feeds
its own identity hash. Merging this fix changes that hash, so **every
existing BF3/BF3-GB200 zero-trust deployment gets reprovisioned** the
moment it ships, not just new ones.

**Until merged**, apply the fix content by hand to a running cluster: diff
your generated `DPUFlavor` against
`helm/values/reference/dpuflavor-working-launchpad-zt-aligned.yaml` (the
known-good version saved in this repo) and reconcile.

## Step 3 — Create `hbn-user-password` (manual prerequisite, easy to miss)

This is a **documented** one-time step
(`infra-controller`'s `docs/manuals/dpf.md` §1.2.a) — not a bug, just easy
to skip. Without it, the HBN (host-based networking / FRR) DPUService can't
start.

```bash
oc create secret generic hbn-user-password \
  --from-literal=password="$(openssl rand -base64 24)" \
  -n dpf-operator-system

oc label secret hbn-user-password \
  dpu.nvidia.com/image-pull-secret="" \
  -n dpf-operator-system
```

The label is what makes DPF mirror the secret onto the hosted cluster
automatically — confirm it appeared there within a few seconds. Verify HBN
is actually healthy (not just `Running`) by checking the FRR routing daemon
came up inside the `doca-hbn` container, not just pod status.

## Step 4 — Two more upstream fixes you'll want (already proposed, not yours to redo)

These were found independently during this work but **already have open
PRs** against NVIDIA's actual upstream (`dsx-ai-factory/infra-controller`)
— no action needed beyond tracking them to merge:

- **PR #8609** "Match DPU capability labels by presence" — NICo's generated
  `dpuNodeSelector` used `matchLabels` requiring an exact `"true"` value,
  but NFD (Node Feature Discovery) emits the DPU-capability label with an
  **empty** value, so the selector would never match any node without this.
- **PR #8183** "feat(dpf): reuse an externally installed DPF platform" —
  bundled inside a larger feature, but includes a fix for DPU reboot
  handling reading the **host's** BMC IP from `DPU.spec.bmcIP` (which is
  actually the **DPU's own** BMC address) instead of a NICo-added label.

## Step 5 — Two OpenShift compatibility fixes still needing a PR (new, not yet proposed anywhere)

Found sitting uncommitted during this work; confirmed via full history/PR
search that **neither exists anywhere yet** — these still need a branch and
PR of their own:

- `helm/charts/nico-api/templates/migration-job.yaml`: Crunchy PGO's
  `pguser` secrets use key `user`, not `username` — the chart hardcodes
  `username`, breaking the DB migration job on Crunchy-backed deployments.
- `helm/rest/nico-rest/charts/nico-rest-db/templates/migration-job.yaml`:
  pins `runAsUser: 1000`/`fsGroup: 1000`, which OpenShift's
  `restricted-v2` SCC rejects (UIDs/GIDs are auto-assigned from the
  namespace range). Needs the pinned values removed/made conditional.

Both are annotated "kustomize post-renderer patches cannot reach helm hook
resources" — meaning this repo's existing kustomize-patch mechanism
genuinely cannot fix these; they must be fixed in the upstream template
itself.

## Step 6 — DNS fix for the DPU agent (already-known OpenShift gap)

The DPU agent needs to resolve the management API/PXE endpoints; on
OpenShift this needed a `hostAliases` entry added via Helm values
(confirmed applied and present in the pod spec). This alone isn't
sufficient end-to-end on every site — see the open network gap below.

## What this guide does *not* get you to "fully automated" yet

- **Network routing**: the DPU's OOB VLAN must route to wherever NICo's
  site VIP lives, or the DPU agent/`fmds` can't actually connect even with
  DNS fixed. This is switch/router config, outside anything in this repo.
- **Host BMC Redfish must be healthy** for NICo's own host discovery/
  inventory to complete and for any future delete-and-reprovision cycle —
  not required for the DPU's initial provisioning to reach Ready, but
  required to re-discover a host from scratch.
- **`DPFHCPProvisioner` flavor-reference bug**: a hardcoded default reverts
  flavor selection on every reconcile. Harmless for an already-provisioned
  DPU, will bite on recreation. Needs its own fix/CR correction.
- **`bfb_url` has no guardrail**: if step 1's config block is ever omitted
  again, it silently falls back to the wrong default with no error. Worth
  a safety check, not yet built.
- No scripted end-to-end test (delete DPU → reprovision → Ready) exists
  yet — everything above was validated once, by hand, on one rig.

## Reference files in this repo

- `helm/values/reference/dpuflavor-working-launchpad-zt-aligned.yaml` —
  the exact known-good `DPUFlavor`, for diffing/reconciling until Step 2's
  code fix merges.
- `dpf-nico-master-status-20261208.md` — full status detail.
- `dpf-nico-bf3-zt-ovs-dualport-fix-20261208.md` — full technical narrative
  and evidence for every finding above.
