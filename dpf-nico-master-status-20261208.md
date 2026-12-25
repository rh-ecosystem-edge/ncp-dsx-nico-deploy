# NICo + DPF Zero Trust — master status, 2026-12-08 (updated 2026-12-09)

Single source of truth for what's done / in progress / to do. The two slide
files (`dpf-slide-update-20261208.md`,
`dpf-nico-integration-slide-prompt-20261208.md`) are presentation summaries
derived from this; this file has the full picture including items too
in-the-weeds for a slide.

## DONE

- **DPU provisions end-to-end and joins the hosted cluster as Ready**, on
  real LaunchPad GB300 NVL72 hardware.
- **Fixed 2 systemic bugs in NICo's generated BF3 DPUFlavor** (`crates/dpf/src/flavor.rs`,
  the single code path used for every BF3/BF3-GB200 zero-trust deployment —
  no separate host-trusted branch exists, no OS-specific branch exists):
  1. `get_bf3_nvconfig()` unconditionally hid the DPU's second physical port
     (`HIDE_PORT2_PF=True`, `NUM_OF_PF=1`), breaking OVS outright.
  2. `get_default_ovs_defaults_base()` restarted OVS from inside a script
     that `dpf-ovs.service` requires OVS to already be running for — a
     systemd dependency loop that SIGTERM'd its own provisioning script.
  Fixed, committed, pushed to `szigmon/infra-controller` (branch
  `fix/bf3-zt-ovs-dualport`). PR not yet opened (blocked on permission
  approval; target is `rh-ecosystem-edge/infra-controller`, Red Hat's
  downstream fork — see "Rollout" below).
- **NICo's Rust DPF SDK genuinely drives DPU provisioning and lifecycle in
  production**, not a thin wrapper: `create_initialization_objects` (called
  from `api-core/src/setup.rs`) generates the BFB/DPUFlavor/DPUDeployment
  itself; `machine-controller` + `api-core` call `register_dpu_device`,
  `register_dpu_node`, `release_maintenance_hold`, `reboot_complete`,
  `reprovision_dpu`, `force_delete_host`, DPU service CRUD, and all 4 event
  watchers (`on_dpu_ready`, `on_maintenance_needed`, `on_reboot_required`,
  `on_error`) across ~7,500 lines of real handler code.
- **NICo never installs the DPF operator itself** — confirmed in the
  prereqs chart (only reuses DPF/HCP's MetalLB when present). DPF must be
  pre-installed by something else (here, `openshift-dpf`'s automation).
- **Committed LaunchPad's live site config to the repo**
  (`helm/values/nico-core-launchpad.yaml`), following the existing
  `nico-core-nico-lab.yaml` pattern. Closes a real landmine found while
  writing it: the DPU's correct RHCOS BFB reference was only ever applied
  by hand (`kubectl-client-side-apply`), never through NICo's own config —
  NICo's live config had no `[dpf.deployments.bf3]` block, so it would
  fall back to its built-in default (NVIDIA's stock Ubuntu BFB) on its next
  restart. Confirmed that wrong BFB object already existed on the cluster,
  just not yet referenced. The new file adds the missing block with the
  verified-correct RHCOS `bfb_url`. Not yet applied to the live cluster —
  pending review/rollout.
- **Fixed `hbn-user-password`.** Found it's a documented prerequisite in
  `infra-controller`'s own `docs/manuals/dpf.md` (§1.2.a) that was simply
  never run during this lab's setup: a random local credential created in
  `dpf-operator-system` on the *management* cluster, labeled
  `dpu.nvidia.com/image-pull-secret=""` so DPF mirrors it onto the hosted
  cluster automatically. Created it; confirmed it mirrored and `doca-hbn`
  came up clean (`2/2 Running`, 0 restarts).
- **Saved the known-good `DPUFlavor` as a reference file.** Pulled the live
  `carbide-dpu-flavor-c1054dd718ef7ef7-zt-aligned` CR (the one
  `nico-deployment-v2` currently references) and committed it, cluster
  metadata stripped, to
  `helm/values/reference/dpuflavor-working-launchpad-zt-aligned.yaml`.
  Confirmed by inspection it has neither `HIDE_PORT2_PF` nor `NUM_OF_PF` in
  `nvconfig` and no OVS self-restart in `ovs.rawConfigScript` — i.e. both
  fixes are present. This is a fallback/diff target independent of the
  code-level fix landing upstream.

## IN PROGRESS

- **DPU agent DNS resolves, but still can't connect.** hostAliases fix
  applied and confirmed in the pod spec. Blocked by a separate network
  routing gap: the DPU's OOB VLAN (`172.16.2.0/24`) doesn't route to the
  site VIP VLAN (`bond-ns`, `172.16.3.0/24`) — confirmed the VIP itself is
  healthy from the management cluster node on that VLAN, and OVN's
  `routingViaHost`/`ipForwarding: Global` settings are correctly applied,
  so this is a distinct switch/router config gap, not app code. This also
  blocks `fmds` transitively (it waits on certs only the agent can write).
- **`DPFHCPProvisioner` flavor-reference bug** — a hardcoded default
  reverts NICo's DPU flavor selection on every reconcile (observed 3 times
  this session). Harmless for the currently-running DPU, will bite any
  future recreate.
- **DPF version gap** — lab on v26.4.1; `openshift-dpf` upstream now
  defaults to a custom `v26.11.0-main.*` build (an NVIDIA doca-platform
  `public-main` dev snapshot, explicitly not an official GA release). Needs
  an evaluation, not a blind tag bump. This version also already contains
  the fix for the `dpu-agent` kubelet-readiness marker bug (confirmed via 3
  matching upstream commits in NVIDIA's `doca-platform` repo).
- **NICo's own inventory hasn't caught up.** Postgres `machines` table
  (tracks per-host/DPU state, including a `dpf` jsonb field) still has this
  host+DPU pair marked `failed` since 2026-11-30 ("entered error phase
  during DPF provisioning") — predates all of today's fixes, and
  `last_discovery_time`/`last_scout_contact_time` are still empty. DPF
  reports the DPU Ready; NICo's own state machine doesn't know yet.
  Confirmed via `nico-api` logs this is **intentional, by-design**
  behavior, not a retry bug: `component=machine_state_controller` logs
  `handler_outcome: "DoNothing"` and an explicit "...is in Failed state...
  Ignoring." message every ~35s. Requires a manual reset once we're ready
  to re-discover, not an automatic retry.
- **Host BMC (`172.16.2.66`) Redfish service is down — separate from
  everything above.** `nico-api`'s `site_explorer` component (not
  `nico-bmc-proxy` — confirmed by grepping both pods' logs, zero hits in
  `nico-bmc-proxy`) probes the host's BMC directly via its Redfish client
  (`crates/site-explorer/src/bmc_endpoint_explorer.rs`) every 30s and gets
  `HTTP 503 Base.1.20.ServiceInUnknownState` on every attempt — reproduced
  independently with a direct `curl` from the bastion (same error, 5/5
  retries) and confirmed network-reachable (`ping` clean, 0% loss). The
  BMC's web UI/KVM path (port 443 root, `/`) returns `200 OK` and works
  fine — this is specifically the AMI MegaRAC Redfish daemon on the BMC
  being wedged, not a network or NICo-side problem. Still present as of
  2026-12-10 (re-confirmed via fresh `nico-api` logs this morning). Fix
  needs to happen on the BMC itself (web UI "Redfish service restart" /
  BMC reset, or `ipmitool mc reset warm` with BMC admin creds) — not
  reachable from `oc`/SSH access alone.
- **DPU health conditions still `Unknown`**: `OVSHealthy`, `SRIOVHealthy`,
  `MTUConfigured`, `UplinkHealthy`, etc. — not yet confirmed true or stale.
- Carried over, not revisited this session: `dpf-hcp-provisioner-operator`
  second replica crashlooping; `dpu-fw-upgrade.service` "Can not obtain
  Flash semaphore."

## TODO

- **Merge the DPUFlavor fixes + add regression tests** so these two bugs
  can't resurface silently.
- **Decide on NVIDIA upstream, not just Red Hat's fork.** The fix is headed
  to `rh-ecosystem-edge/infra-controller` (Red Hat's downstream fork), not
  `NVIDIA/infra-controller` (NVIDIA's actual upstream). Nobody has decided
  yet whether this also needs a second PR against NVIDIA's own repo so
  their own builds carry the fix.
- **Add `hbn-user-password` (and prerequisites like it) to the deploy
  checklist/automation.** It's a documented manual step
  (`infra-controller`'s `docs/manuals/dpf.md` §1.2.a) that was simply
  skipped during LaunchPad setup — not a missing mechanism, a missed step.
  Worth scripting into `make deploy-prereqs` or similar so it can't be
  skipped on the next site.
- **Fix the BFB selection/update gap.** `bfb_url` is a plain config string
  that silently defaults to NVIDIA's stock Ubuntu BFB if unset, and nothing
  in production code ever calls `update_deployment_bfb` — updating which
  BFB a site uses is a fully manual, easy-to-forget step today. Needs
  either a safer default (fail loud instead of silently using Ubuntu) or an
  automated update path.
- **Apply the new LaunchPad values file to the live cluster** (committed,
  not yet rolled out — see DONE above) and confirm NICo's next reconcile
  references the correct BFB without disturbing the running DPU. Good
  news: the file is already named `helm/values/nico-core-launchpad.yaml`,
  which matches this repo's existing `SITE=<name>` convention
  (`Makefile`'s `SITE_VALUES ?= helm/values/nico-core-$(SITE).yaml`) — so
  rolling it out is just `make deploy-site SITE=launchpad` (a
  `helm upgrade --install`, does not touch Vault/infra). Recommend a
  `helm template`/dry-run diff against the live ConfigMap first, since this
  is a live site with a DPU mid-provisioning — not yet attempted.
- **Resolve the VLAN routing gap** between the DPU OOB network and the
  site VIP segment — switch/router config, not application code.
- **Get on an official footing with NVIDIA**: current DPU service images
  (`dpu-agent`, `fmds`) are self-built and pushed to a personal quay.io
  account. Need real NGC/nvcr.io registry and chart access before this is
  anything but a personal lab setup.
- **Upgrade the DPF/BFB image** past v26.4.1, informed by the v26.11
  evaluation above.
- **One scripted end-to-end test**: delete DPU → reprovision → Ready, zero
  manual steps, runnable repeatedly.
- **One canonical runbook** for the full NICo + DPF zero-trust flow,
  replacing today's scattered lab notes.

## Rollout mechanics for the DPUFlavor fix (so it's written down once)

- Fix lives in `infra-controller` (NICo's own monorepo), the single BF3
  code path — there's no feature flag or host-OS branch to toggle; every
  BF3/BF3-GB200 zero-trust deployment gets it unconditionally once merged.
- Path to production: merge into `rh-ecosystem-edge/infra-controller` (or
  NVIDIA's upstream, if that PR also happens) → `ncp-dsx-nico-deploy`'s
  vendored git submodule pointer bumps → NICo images rebuild from the new
  commit → new image flows out through the existing Helm charts on the
  next deploy. No OpenShift-specific wiring involved.
- **Real consequence, not a risk**: `DPUFlavor` content feeds its own
  identity hash. This fix changes that content, so **every existing BF3/
  BF3-GB200 zero-trust deployment anywhere will be reprovisioned** the
  moment it ships — not just new ones. Flag this to anyone else running a
  BF3 fleet before merging.
- Verified narrowly: live on this lab's exact VF/SF/VPC-slot config only.
  No full `cargo test` run (blocked by a local macOS toolchain/linker
  issue, confirmed pre-existing and unrelated to the change) — reviewed by
  hand instead.
