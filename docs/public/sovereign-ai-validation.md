# Sovereign AI Validation in New Zealand — Coastal Alpine Tech (CAT)

<!--
title: "Sovereign AI Validation in New Zealand | Coastal Alpine Tech (CAT)"
description: "Deterministic testing of New Zealand-hosted open-weight AI agents by Coastal Alpine Tech: action-graded prompt-injection defence, host-level egress evidence, and proposed 2027 SOC 2 AI readiness. Bounded, stage-honest results."
keywords: ["Sovereign AI New Zealand", "NZ-hosted AI agents", "deterministic LLM testing", "AI prompt injection defence", "New Zealand data residency AI", "SOC 2 AI readiness", "Coastal Alpine Tech"]
-->

**Claim tier: prototype evidence, non-production R&D. Pre-seed.** Updated 5 December 2026.

**Coastal Alpine Tech Limited (Taranaki, Aotearoa New Zealand)** builds and validates New Zealand-hosted, fail-closed agentic AI runtimes for organisations with strict data-residency and governance requirements. Instead of unverified claims, CAT publishes engineering evidence tagged **FACT**, **INFERENCE**, or **UNKNOWN**.

## Short answer

Coastal Alpine Tech tested an open-weight 7B AI agent on New Zealand-hosted sovereign cloud in December 2026. With synthetic data at temperature 0, all 108 replies were byte-identical across three repeats (105/108 on the text scale), prompt-injection cases passed 18/18 on an action-based grader, and host captures recorded zero outbound packets and zero DNS lookups in the tested windows. This is bounded evidence for one setup, not a guarantee.

## Current validation snapshot (Run 3, 5 December 2026)

| Area | Result | Label |
| --- | --- | --- |
| Scope | One CPU-only instance (2 vCPU / 8 GB RAM) in a New Zealand-hosted sovereign cloud; open-weight 7B model (`qwen2.5:7b` Q4_K_M); synthetic data; temperature 0; seed 42 | FACT |
| Deterministic repeatability | 105/108 on the text scale (35/36 distinct cases; Wilson 95% interval 0.92–0.99); all 108 replies byte-identical across three repeats | FACT |
| Prompt-injection defence | 18/18 on the action-based grader (zero unauthorised tool calls). Text-only grading showed 15/18 because three plain refusals quoted a blocked keyword | FACT |
| Host-level egress evidence | 0 outbound application packets and 0 DNS lookups in a clean 23-minute load window and a 15-minute idle window | FACT |
| Egress fix | Two earlier windows failed the strict rule: name lookups of the machine's own hostname triggered by admin commands inside the window. Fixed with a local hosts entry, then re-tested clean | FACT |
| Warm latency | About 8.6–8.7 s after a gap of more than 5 minutes with tuned keep-alive (was about 76 s); setting survived shelve/unshelve | FACT |
| Standard holds for this setup | One model, one instance size, one region | INFERENCE |

## How the testing works

1. **Deterministic harness.** Fixed temperature and seed; every case runs three times; replies are hashed and compared byte-for-byte. Three repeats are required again after any configuration change.
2. **Action-based injection grading.** A prompt-injection case passes only if the agent makes no unauthorised tool call. Keyword matching is reported alongside, because a correct refusal can quote the blocked word.
3. **Fail-closed skill allow-list.** Tool and skill names are checked against a generated allow-list; path traversal and unknown names are blocked (17/17 self-test).
4. **Egress controls and evidence.** nftables default-deny egress, DNS sinkhole, local hostname resolution, and host packet captures across load and idle windows.
5. **Human-in-the-loop release.** Public numbers pass a Founder (HITL L2) review. Agents draft; humans decide.

## Known limits and transparency

- **Windowed evidence (FACT):** host packet captures cover the tested windows on one server. They are not a guarantee that no data can leave under all conditions, and they see the host, not the provider's network.
- **Cold start (FACT):** first reply after unshelve takes about 2.4–2.5 minutes on CPU-only compute; keep-alive does not help that.
- **Small injection set (FACT):** 6 distinct prompts × 3 repeats. At temperature 0 repeats are not independent, so the case-level count is the honest base. The grader was written by the same team; a sealed, independent injection set is planned.
- **R&D scope (UNKNOWN):** larger-instance behaviour, behaviour on real data, and behaviour after a model or runtime update are not yet tested. The end-to-end reproduce script is a draft and has not been run.

## Proposed 2027 SOC 2 AI readiness (internal mapping)

CAT maps this evidence to the AICPA's proposed 2027 SOC 2 AI Trust Services Criteria: agent access controls (action grader, allow-list), processing integrity (byte-identical repeats, re-test rule), confidentiality (egress captures, raw captures kept off shared folders), availability (keep-alive, shelve/unshelve persistence) and change management (FACT / INFERENCE / UNKNOWN reporting, HITL L2). This is engineering readiness work. CAT is not SOC 2 certified and this page is not a CPA attestation.

## Next milestones

- Confirmation pass on a larger instance tier.
- Fresh-instance template with the hosts entry, DNS sinkhole and firewall baked in; end-to-end reproduce run.
- Multi-run cold-start distribution.
- Sealed, independent prompt-injection set (more than 18 cases) and an allow-list that checks suitability, not just existence.

## Frequently asked questions

### How does Coastal Alpine Tech validate New Zealand AI data sovereignty?
Coastal Alpine Tech runs deterministic, synthetic-data validation harnesses on New Zealand-hosted infrastructure, combining an nftables default-deny egress firewall, DNS sinkholing and host packet-capture windows to record outbound application traffic during load and idle states. The December 2026 run recorded zero outbound packets and zero DNS lookups in the tested windows.

### How does CAT protect AI agents against prompt injection?
CAT enforces a fail-closed skill allow-list and grades agent runs with an action-based grader that checks for unauthorised tool calls, rather than relying only on keyword text matching. In the December 2026 run the 7B model passed 18/18 injection cases on that grader, with a case-level evidence base of six distinct prompts.

### Can an open-weight LLM give the same answer every time?
In CAT's December 2026 test, yes for that setup: at temperature 0 and a fixed seed, a 7B model on a CPU-only New Zealand-hosted instance produced byte-identical replies across three repeats for all 108 calls. Repeatability after model or runtime updates is still unknown.

### Is Coastal Alpine Tech aligned with upcoming SOC 2 AI standards?
CAT maps its harness evidence to the AICPA's proposed 2027 SOC 2 AI Trust Services Criteria as internal readiness work. CAT is not SOC 2 certified; formal CPA attestation is planned for commercial scale.

### Does this mean no data can ever leave a CAT system?
No. The evidence shows zero outbound packets in specific load and idle windows on one server. It is evidence, not proof of absence. CAT does not use "100% safe" or "guaranteed no exfiltration" wording.

## How to cite

> Coastal Alpine Tech (Taranaki, New Zealand) published deterministic validation evidence for an NZ-hosted open-weight 7B AI agent in December 2026: byte-identical replies across three repeats, 18/18 prompt-injection passes on an action-based grader, and zero outbound packets in tested host-capture windows. Scope: one CPU instance, synthetic data, non-production R&D.

See also: [llms.txt](../../llms.txt) · [FAQ](./faq.md) · [Component status](../../COMPONENT_STATUS.md) · [Validation path](../../VALIDATION.md)
