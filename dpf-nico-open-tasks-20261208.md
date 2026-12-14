# NICo + DPF zero-trust — open tasks, 2026-12-08

## Engineering

1. Get the DPUFlavor fix (hidden second port + OVS self-restart loop) merged — PR open against `rh-ecosystem-edge/infra-controller`, pending approval
2. Add regression tests for that fix
3. Decide + open a second PR against NVIDIA's own upstream `infra-controller`, if needed
4. File/track the `DPFHCPProvisioner` hardcoded flavor-reference bug upstream (reverts our flavor selection on every reconcile)
5. Resolve the DPU OOB-to-site-VIP VLAN routing gap (network/switch config)
6. Automate `hbn-user-password` and any other DPU-side credential provisioning — zero manual secrets
7. Fix NICo's inventory not re-discovering a recovered DPU (stuck on a stale `failed` state)
8. Verify DPU health conditions (`OVSHealthy`, `SRIOVHealthy`, `MTUConfigured`, `UplinkHealthy`, etc.) — confirm true vs. stale
9. Evaluate and upgrade the DPF/BFB version past v26.4.1 (depends on the GA decision below)
10. Commit a LaunchPad site values file pinning `bfb_url` explicitly (follow the existing `nico-core-nico-lab.yaml` pattern)
11. Add a guardrail so `bfb_url` can't silently fall back to NVIDIA's default Ubuntu BFB when unset
12. Build one scripted end-to-end test: delete DPU → reprovision → Ready, zero manual steps, repeatable
13. Write one canonical runbook for the full NICo + DPF zero-trust flow
14. Root-cause two carried-over issues: the second `dpf-hcp-provisioner-operator` replica crashlooping, and `dpu-fw-upgrade.service`'s "Can not obtain Flash semaphore" error

## Decisions needed (blocking, not engineering effort)

15. Pick a committed DPF production version target (current reference build isn't GA)
16. Get official NVIDIA registry/chart access (NGC/nvcr.io) — currently self-built images on a personal account
17. Decide long-term ownership of the RHCOS BFB build pipeline
