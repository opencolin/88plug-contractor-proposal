# Engagement Proposal: 88plug — Bare-Metal & AI-Agent Infrastructure Contractor

**Prepared for:** the product team of a bare-metal CI & sandbox-compute platform *(client name withheld)*
**Candidate:** [88plug](https://github.com/88plug) (GitHub) · [88plug.com](https://88plug.com) · currently building at [FarmGPU](https://farmgpu.com)
**Prepared by:** Colin Lowenburg
**Date:** August 2026

---

## Executive summary

The client operates managed bare-metal CI runners, disposable Linux VM sandboxes for AI agents and untrusted code, and an AI-powered pull-request reviewer. This proposal recommends engaging **88plug** as a contractor because their public GitHub record maps almost one-to-one onto that product line:

- **A decade of bare-metal and fleet-operations tooling**, including out-of-band management (Intel AMT/vPro, DMTF DASH) built natively for Linux.
- **Years of production experience on the *supply side* of a compute marketplace** (Akash Network provider operations), including GPU inventory configs merged upstream.
- **113 merged pull requests in external ecosystem repos** — this is a contributor who ships into other people's codebases, not just their own.
- **A current, active portfolio of AI-agent infrastructure** (MCP servers, agent memory, coding-agent plugins) that aligns directly with "sandboxes for AI agents."

The recommendation: a short paid pilot on one internal-ops workstream, followed by a retainer across the workstreams below.

---

## Who is 88plug (public record)

174 public repositories since 2016. The history falls into distinct eras, each relevant here:

| Era | Focus | Representative work |
|---|---|---|
| 2016–2021 | Linux/server automation | [manjaro-headless](https://github.com/88plug/manjaro-headless) (19★), Ansible playbooks for VPS provisioning (Vultr, OVH), Docker packaging |
| 2021–2024 | Compute-marketplace provider ops | [akash-provider-tools](https://github.com/88plug/akash-provider-tools) — Kubernetes cluster setup/management for sell-side compute providers |
| 2024–2026 | Bare-metal & GPU fleet ops | [nvidia-driver-reload](https://github.com/88plug/nvidia-driver-reload), [intel-amt-linux](https://github.com/88plug/intel-amt-linux), [amt-activate-linux](https://github.com/88plug/amt-activate-linux), [realtek-realmanage](https://github.com/88plug/realtek-realmanage), [proxmox-dc-manager-dockerized](https://github.com/88plug/proxmox-dc-manager-dockerized) |
| 2025–2026 | AI-agent tooling | [claude-code-plugins](https://github.com/88plug/claude-code-plugins), [screen-mcp](https://github.com/88plug/screen-mcp), [os-control-mcp](https://github.com/88plug/os-control-mcp), [use-latest-version-mcp](https://github.com/88plug/use-latest-version-mcp), [total-recall](https://github.com/88plug/total-recall), [license-watch](https://github.com/88plug/license-watch) |

### External contributions (merged)

- **72 merged PRs** into `akash-network/awesome-akash` — effectively co-maintained the official deployment-template catalog of a decentralized compute network (2021–2024).
- **8 merged PRs** into `akash-network/helm-charts` — production node-startup, snapshot, and peer-handling fixes.
- **6 merged PRs** into `akash-network/provider-configs` — built out the NVIDIA GPU device database (GeForce 900 series through RTX ADA generation) used by compute providers to advertise GPU inventory.
- **CI engineering merged upstream into `goose`** (block/aaif fork): fixed Linux x86_64 release builds by moving them inside `manylinux_2_28` for glibc compatibility — directly relevant CI-runner work.
- Additional merged contributions: `cosmos/chain-registry`, `eco-stake/validator-registry`, `maxmaxlabs/cloudmos-deploy`, and others.

*A note on signal quality: star counts across the portfolio are modest. The case for this contractor is not popularity — it is breadth of production bare-metal/GPU operations experience plus a long record of merged upstream contributions, which better predicts usefulness to an infrastructure company than stars.*

---

## Why this profile fits the client

1. **Fleet recovery is their home turf.** Anyone operating bare-metal runners eventually needs lights-out recovery of wedged machines. 88plug built Linux-native tooling for Intel AMT/vPro activation and control ([amt-activate-linux](https://github.com/88plug/amt-activate-linux): activation in ~40s with no reboot or BIOS entry) and Realtek DASH management — because the vendor tooling is Windows-only. That is exactly the gap an SRE team at a bare-metal provider lives with.
2. **They have run the supply side of a compute platform before.** Akash provider operations — Kubernetes clusters, GPU inventory, pricing/bidding, benchmarking — is the same business shape as selling runner minutes.
3. **They build for AI agents today.** The MCP-server portfolio (OS control, screen/computer use, search, package-registry lookups, transcript memory) is a ready-made toolkit for making agent sandboxes genuinely agent-ready.
4. **Supply-chain discipline.** Their recent images ship with cosign signatures, SLSA provenance, and SBOMs — a credibility marker for a product that executes other people's untrusted code.

---

## Proposed workstreams

### 1. Out-of-band fleet recovery (pilot candidate)
Deploy AMT/vPro + DASH tooling across the runner fleet so hung bare-metal machines are power-cycled by automation instead of datacenter tickets. Deliverable: a recovery service + runbook, measured as reduction in mean-time-to-recover a wedged runner.

### 2. Agent-ready sandbox images
A sandbox image variant with MCP servers pre-baked (OS control, screen/computer use, search), so coding agents dropped into a VM are productive immediately. Deliverable: a maintained image + docs; a differentiator competitors do not ship.

### 3. PR-review pipeline add-ons
Integrate outdated-dependency detection ([use-latest-version-mcp](https://github.com/88plug/use-latest-version-mcp), 39 registries) and multi-LLM license-compliance scanning ([license-watch](https://github.com/88plug/license-watch) — FSL-licensed, so this piece is a licensing conversation) as optional checks alongside the existing AI reviewer. Deliverable: two upsell-ready checks in the same pipeline.

### 4. Signed-image supply chain
Apply the cosign + SLSA provenance + SBOM pattern to the platform's own runner and sandbox images. Deliverable: signed publishing pipeline + a public trust page.

### 5. GPU runners (if on the roadmap)
Zero-downtime NVIDIA driver rollouts ([nvidia-driver-reload](https://github.com/88plug/nvidia-driver-reload)), CUDA-enabled k3s/k3d cluster patterns, and a GPU inventory schema modeled on the provider-configs database they already built upstream.

---

## Suggested engagement structure

| Phase | Duration | Scope |
|---|---|---|
| Pilot | 2–4 weeks | Workstream 1 (OOB fleet recovery) on a subset of the fleet, fixed fee |
| Integration | 1–2 months | Workstreams 2 + 4 |
| Retainer | ongoing | Workstreams 3 + 5, maintenance of shipped components |

Success criteria for the pilot should be quantitative: MTTR for wedged runners before vs. after, and zero-touch recovery rate.

---

## Appendix: key links

- Profile: <https://github.com/88plug>
- Fleet ops: [intel-amt-linux](https://github.com/88plug/intel-amt-linux) · [amt-activate-linux](https://github.com/88plug/amt-activate-linux) · [realtek-realmanage](https://github.com/88plug/realtek-realmanage) · [nvidia-driver-reload](https://github.com/88plug/nvidia-driver-reload) · [proxmox-dc-manager-dockerized](https://github.com/88plug/proxmox-dc-manager-dockerized)
- Agent tooling: [claude-code-plugins](https://github.com/88plug/claude-code-plugins) · [os-control-mcp](https://github.com/88plug/os-control-mcp) · [screen-mcp](https://github.com/88plug/screen-mcp) · [searxng-mcp](https://github.com/88plug/searxng-mcp) · [total-recall](https://github.com/88plug/total-recall) · [use-latest-version-mcp](https://github.com/88plug/use-latest-version-mcp) · [license-watch](https://github.com/88plug/license-watch)
- Marketplace/provider history: [akash-provider-tools](https://github.com/88plug/akash-provider-tools) · [awesome-akash PRs](https://github.com/akash-network/awesome-akash/pulls?q=is%3Apr+author%3A88plug+is%3Amerged)

---

*This proposal was compiled entirely from public GitHub data. The client's name is intentionally withheld.*
