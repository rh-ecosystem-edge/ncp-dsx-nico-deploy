# NICo + DPF Zero-Trust — Week Recap (2026-12-08 to 2026-12-13)

## TL;DR

A BlueField-3 DPU provisioned end-to-end through NICo + DPF zero-trust on real
GB300 NVL72 hardware (NVIDIA LaunchPad) and joined the hosted cluster as
Ready. Getting there required finding and fixing two real bugs in NICo's
generated DPU config, plus two smaller gaps. One fix is pushed and ready for
PR review; two more already had open PRs we didn't know about. Two things
are still broken and need people outside this debugging session: a network
routing gap (switch/router team) and a wedged host BMC (physical/BMC-admin
access).

## What we fixed

1. **BF3 DPUFlavor had two bugs that broke OVS.** NICo's own generated
   config (not DPF's) was hiding the DPU's second physical port and causing
   OVS to kill its own provisioning service via a systemd dependency loop.
   Root-caused by diffing the broken flavor against a known-good reference
   on the live rig. Fix is code-level (Rust, in NICo's `infra-controller`),
   not a YAML/config change — the generated `DPUFlavor` CR is produced at
   runtime from this code.
2. **`hbn-user-password` was missing.** Turned out to be a documented,
   one-time manual setup step that simply got skipped — not a bug. Created
   it; the HBN (host-based networking) service came up clean and we
   verified it's genuinely functioning (FRR routing daemon up), not just
   superficially "Running."
3. **BFB (boot image) selection landmine, closed.** NICo's live config had
   no explicit BFB reference — on its next restart it would have silently
   pointed the DPU at NVIDIA's default Ubuntu image instead of this lab's
   RHCOS image. Fixed by committing an explicit site values file.
4. **Saved a known-good reference.** Pulled the live, confirmed-working
   `DPUFlavor` object and committed it to the repo, independent of the code
   fix landing — a fallback/diff target if anything regresses.

## Is it reproducible / pushed?

| What | Where | Status |
|---|---|---|
| BF3 DPUFlavor fix (2 bugs) | `szigmon/infra-controller`, branch `fix/bf3-zt-ovs-dualport` | **Pushed.** PR not yet opened against `rh-ecosystem-edge/infra-controller` — needs a manual click: [compare & open PR](https://github.com/rh-ecosystem-edge/infra-controller/compare/integration/rh-next-20261112...szigmon:infra-controller:fix/bf3-zt-ovs-dualport?expand=1) |
| Known-good `DPUFlavor` reference, lab docs | `szigmon/ncp-dsx-nico-deploy`, branch `feat/metallb-vip-complete` | **Pushed** |
| Site config (`bfb_url` fix) | `ncp-dsx-nico-deploy` (local) | Written, **not committed** — it's per-site config that's gitignored by design (never shared across sites), and not yet applied to the live cluster |
| Node-selector fix (NFD empty-label match) | NVIDIA upstream, PR #8609 "Match DPU capability labels by presence" | **Already open**, found independently of this week's work |
| Host-BMC-label fix (was reading the wrong BMC for reboot) | NVIDIA upstream, PR #8183 "feat(dpf): reuse an externally installed DPF platform" | **Already open** |

So: the one new fix from this week needs one manual step (open the PR) to
be fully shareable/reproducible by someone else. Everything else involved
either already has an open PR, or is local, gitignored-by-design config
that every site maintains for itself (not meant to be shared via git).

## Still broken, needs outside help

- **Host BMC (`172.16.2.66`) Redfish service is down** — confirmed via
  direct `curl`, not a credentials issue (`503 ServiceInUnknownState` from
  the BMC's own AMI MegaRAC Redfish daemon, before auth is even checked).
  The BMC itself and its web UI/KVM work fine — just this one service is
  wedged. Needs someone with BMC admin access to restart it (web UI
  "Restart Redfish service" or a BMC reset) — not fixable via `oc`/SSH.
  Doesn't block the DPU's current Ready state, but will block any future
  from-scratch reprovision test.
- **Network routing gap** between the DPU's OOB VLAN and the site VIP
  VLAN — confirmed to be a switch/router config issue, not application
  code. Blocks the DPU agent and `fmds` from reaching NICo's API directly.

## Known, not yet fixed (lower priority / needs a decision)

- `DPFHCPProvisioner` reverts our flavor selection on every reconcile
  (harmless today, will bite on any future DPU recreate).
- NICo's own inventory still shows this DPU as `failed` from 2026-11-30 —
  confirmed this is an intentional "don't auto-retry" design, not a bug,
  but needs a manual reset once the host BMC and routing gap are resolved.
- DPF version gap: lab on v26.4.1, reference stack has moved to a v26.11
  dev build — needs an evaluation, not a blind upgrade.
- Image/chart access: currently self-built images on a personal quay.io
  account — needs real NGC/registry access to be anything but a personal
  lab setup.

## Full detail

- `dpf-nico-master-status-20261208.md` — complete status, all findings
- `dpf-nico-bf3-zt-ovs-dualport-fix-20261208.md` — full technical narrative
- `dpf-nico-open-tasks-20261208.md` — the engineering task list
