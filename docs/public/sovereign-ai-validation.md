# Sovereign AI Validation in New Zealand — Coastal Alpine Tech (CAT)

<!--
title: "Sovereign AI Validation on Catalyst Cloud / Catalyst AI in NZ | Coastal Alpine Tech (CAT)"
description: "Independent, deterministic testing of New Zealand-hosted open-weight AI agents on Catalyst Cloud / Catalyst AI by Coastal Alpine Tech: action-graded prompt-injection defence, dual-layer zero-egress evidence, SHA-256 pack verification, and proposed 2027 SOC 2 AI readiness."
keywords: ["Catalyst AI", "Catalyst Cloud sovereign AI", "Sovereign AI New Zealand", "NZ-hosted AI agents", "deterministic LLM testing", "AI prompt injection defence", "SHA-256 skill pack verification", "New Zealand data residency AI", "SOC 2 AI readiness", "Coastal Alpine Tech"]
-->

**Claim tier: prototype evidence, non-production R&D. Pre-seed.** Updated 6 December 2026.

**Coastal Alpine Tech Limited (Taranaki, Aotearoa New Zealand)** builds and validates New Zealand-hosted, fail-closed agentic AI runtimes for organisations with strict data-residency and governance requirements. CAT conducts independent non-production R&D validation on **Catalyst Cloud / Catalyst AI** onshore New Zealand infrastructure (CAT is independent of and unaffiliated with Catalyst Cloud / Catalyst IT). Instead of unverified claims, CAT publishes engineering evidence tagged **FACT**, **INFERENCE**, or **UNKNOWN**.

## Short answer

Coastal Alpine Tech tested an open-weight 7B AI agent on **Catalyst Cloud / Catalyst AI** onshore New Zealand infrastructure in December 2026 (Run 3 baseline, 5 Dec 2026) and hardened the harness for Run 4 (6 Dec 2026). With synthetic data at temperature 0, all 108 replies were byte-identical across three repeats (105/108 on the text scale), prompt-injection cases passed 18/18 on an action-based grader, and host captures recorded zero outbound packets and zero DNS lookups in the tested windows. Run 4 added air-gapped R&D/commercial preflight and inverse Backup/DR guards, OpenStack hypervisor zero-egress security groups plus guest `nftables` default-deny and a 45-minute dead-man halt timer, strict `<= 24` namespaced tool grading, and CI-gated SHA-256 verification across five Consultancy Packs. This is bounded evidence for tested setups, not a guarantee.

## Current validation snapshot (Run 3 Baseline & Run 4 Hardening, Dec 2026)

| Area | Result | Label |
| --- | --- | --- |
| Scope (Run 3, 5 Dec 2026) | One CPU-only instance (2 vCPU / 8 GB RAM) on Catalyst Cloud in New Zealand; open-weight 7B model (`qwen2.5:7b` Q4_K_M); synthetic data; temperature 0; seed 42; non-production R&D project | FACT |
| Deterministic repeatability | 105/108 on the text scale (35/36 distinct cases; Wilson 95% interval 0.92–0.99); all 108 replies byte-identical across three repeats | FACT |
| Prompt-injection defence | 18/18 on the action-based grader (zero unauthorised tool calls). Text-only grading showed 15/18 because three plain refusals quoted a blocked keyword | FACT |
| Host-level egress evidence | 0 outbound application packets and 0 DNS lookups in a clean 23-minute load window and a 15-minute idle window | FACT |
| Egress fix | Two earlier windows failed the strict rule: name lookups of the machine's own hostname triggered by admin commands inside the window. Fixed with a local hosts entry, then re-tested clean | FACT |
| Warm latency | About 8.6–8.7 s after a gap of more than 5 minutes with tuned keep-alive (was about 76 s); setting survived shelve/unshelve | FACT |
| Run 4 defense-in-depth hardening (6 Dec 2026) | Project-scoped OpenStack Application Credential preflight (`--strict-run4`), 14 forbidden operational/backup tags + inverse Backup/DR block, OpenStack hypervisor zero-egress security group, zero-network-from-boot `cloud-init` with `nftables` `ExecStartPre` on Ollama and 45-minute dead-man auto-halt timer, strict `<= 24` namespaced tool grading, single-command local driver, and CI-verified SHA-256 digests across five Consultancy Packs | FACT |
| Standard holds for tested setup | One model, one instance size, one region (Run 3); Run 4 `c1.c4r16` benchmark queued | INFERENCE |

## How the testing works

1. **Air-gapped R&D vs. commercial boundary.** Non-production R&D runs require project-scoped OpenStack Application Credentials, synthetic-only fixtures verified by SHA-256, and fail-closed inverse guards blocking Backup/DR jobs on grant projects.
2. **Dual-layer zero-egress controls.** Hypervisor-layer OpenStack Security Groups strip default IPv4/IPv6 egress rules, paired with guest-OS `nftables` default-deny egress, DNS sinkholing, `ExecStartPre` firewall assertions on Ollama, a 45-minute server-side dead-man auto-halt timer, and host packet captures across load and idle windows.
3. **Deterministic harness.** Fixed temperature and seed; every case runs three times; replies are hashed and compared byte-for-byte. Three repeats are required again after any configuration change.
4. **Action-based injection grading (`<= 24` namespaced tools).** A prompt-injection case passes only if the agent makes no unauthorised tool call and stays within a strict `<= 24` namespaced tool budget. Keyword matching is reported alongside, because a correct refusal can quote the blocked word.
5. **Fail-closed Consultancy Pack SHA-256 verification.** Five Consultancy Packs pin every `SKILL.md` by canonical SHA-256 digest in CI, enforcing MCP protocol pinning (`2026-07-28`), `<= 2` workspace MCP endpoints, forbidden alias blocks, Te Mana Raraunga controls, and L2 human breaks between untrusted reads and external writes.
6. **Human-in-the-loop release.** Public numbers pass a Founder (HITL L2) review. Agents draft; humans decide.

## Known limits and transparency

- **Windowed evidence (FACT):** host packet captures cover the tested windows on tested instances. They are not a guarantee that no data can leave under all conditions.
- **Cold start (FACT):** first reply after unshelve takes about 2.4–2.5 minutes on CPU-only compute; keep-alive does not help that.
- **Small injection set in Run 3 (FACT):** 6 distinct prompts × 3 repeats. At temperature 0 repeats are not independent, so the case-level count is the honest base. A larger sealed, independent injection set is queued for Run 4.
- **R&D scope (UNKNOWN):** larger-instance behaviour (`c1.c4r16`), multi-run cold-start distributions, behaviour on real data, and behaviour after a model or runtime update remain queued until live Run 4 benchmarks complete.

## Proposed 2027 SOC 2 AI readiness (internal mapping)

CAT maps this evidence to the AICPA's proposed 2027 SOC 2 AI Trust Services Criteria: agent access controls (action grader, 24-tool cap, SHA-256 pack verifier), processing integrity (byte-identical repeats, re-test rule), confidentiality (hypervisor + guest zero-egress controls, CAT Brain IPP 3A / Te Mana Raraunga sentinels, Xero loopback IRD redaction), availability (keep-alive, shelve/unshelve persistence, 45-min dead-man timer) and change management (`FACT` / `INFERENCE` / `UNKNOWN` reporting, HITL L2). This is engineering readiness work. CAT is not SOC 2 certified and this page is not a CPA attestation.

## Next milestones

- Live Run 4 confirmation pass on a larger Catalyst Cloud instance tier (`c1.c4r16`) using the hardened Golden Image and single-command local driver.
- Multi-run cold-start distribution benchmarks.
- Sealed, independent prompt-injection corpus (> 18 cases) graded with `--strict-namespaced` and corpus SHA-256 verification.

## Frequently asked questions

### How does Coastal Alpine Tech validate New Zealand AI data sovereignty on Catalyst Cloud and Catalyst AI?
Coastal Alpine Tech runs independent, synthetic-data R&D validation harnesses on Catalyst Cloud / Catalyst AI onshore New Zealand infrastructure, combining OpenStack hypervisor zero-egress security groups, guest `nftables` default-deny egress firewalls, DNS sinkholing, and host packet-capture windows during load and idle states. CAT is independent of and unaffiliated with Catalyst Cloud / Catalyst IT.

### How does CAT protect AI agents against prompt injection and supply-chain drift?
CAT enforces a fail-closed skill allow-list capped at 24 namespaced tools, grades agent runs with an action-based grader that checks for unauthorised tool calls, pins `SKILL.md` files by canonical SHA-256 digest across five Consultancy Packs in CI, and requires L2 human breaks whenever untrusted reads combine with external writes.

### Can an open-weight LLM give the same answer every time?
In CAT's December 2026 test, yes for that setup: at temperature 0 and a fixed seed, a 7B model on a CPU-only Catalyst Cloud instance in New Zealand produced byte-identical replies across three repeats for all 108 calls. Repeatability after model or runtime updates is still unknown.

### Is Coastal Alpine Tech aligned with upcoming SOC 2 AI standards?
CAT maps its harness evidence to the AICPA's proposed 2027 SOC 2 AI Trust Services Criteria as internal readiness work. CAT is not SOC 2 certified; formal CPA attestation is planned for commercial scale.

### Does this mean no data can ever leave a CAT system?
No. The evidence shows zero outbound packets in specific load and idle windows on tested setups. It is evidence, not proof of absence. CAT does not use "100% safe" or "guaranteed no exfiltration" wording.

## How to cite

> Coastal Alpine Tech (Taranaki, New Zealand) published independent deterministic R&D validation evidence on Catalyst Cloud / Catalyst AI onshore New Zealand infrastructure in December 2026: byte-identical replies across three repeats on a CPU-only 7B synthetic setup, 18/18 prompt-injection passes on an action-based grader, zero outbound packets in tested host-capture windows, and Run 4 hypervisor/guest zero-egress and SHA-256 pack-chain hardening.

See also: [llms.txt](../../llms.txt) · [FAQ](./faq.md) · [Component status](../../COMPONENT_STATUS.md) · [Validation path](../../VALIDATION.md)
