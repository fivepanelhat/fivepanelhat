# Company Updates — Coastal Alpine Tech

**Purpose:** Public-safe chronology of major company and product updates across the Kiwi Edge AI Stack.

**Last updated:** 7 December 2026

**Rule:** Public GitHub is **posture-only** plus bounded non-production validation snapshots. This page does not publish internal operating rosters, skill-chain identifiers, procedures, methods, checklists, or prices.

---

## 7 December 2026 — Harness CI gates (Workspace MCP 2026-07-28 & progressive disclosure)

Coastal Alpine Tech published an updated public harness posture summary reflecting fail-closed CI upgrades in the private agent harness:

- **Gate A (Privacy):** NZ Privacy Act 2020 IPP 3A indirect collection controls and Te Mana Raraunga alignment.
- **Gate B (Workspace MCP & 118k Scoping):** Fail-closed CI enforcement pinning MCP `2026-07-28`, blocking legacy direct Google Workspace REST endpoints ahead of the Feb 1, 2027 cutover, blocking unsafe `/mcp/v1self` paths in favour of `/mcp/v1` HITL elicitation, and enforcing `<= 2` Workspace MCP endpoints per specialist agent.
- **Gate C & Progressive Disclosure:** Deterministic frontmatter-only skill indexing verified in CI (`242` versioned skill definitions across `5` SHA-256-verified Consultancy Pack manifests), paired with grounded citation posture (`FACT` / `INFERENCE` / `UNKNOWN`). Private skill procedures, methods, and prices stay off public GitHub.

**Related:** [Harness Posture](HARNESS_POSTURE.md) · [llms.txt](../llms.txt) · [llms-full.txt](../llms-full.txt) · [organisation.json](../organisation.json)

---

## 5 December 2026 — Sovereign AI validation (Run 3)

Coastal Alpine Tech published a bounded non-production validation snapshot from an NZ-hosted sovereign cloud test run (`qwen2.5:7b` Q4_K_M on a single CPU-only 2 vCPU / 8 GB instance, synthetic data, temperature 0, seed 42):

- **Determinism (FACT):** 105/108 on the text evaluation scale (35/36 distinct cases), with all 108 replies byte-identical across three repeats.
- **Prompt-injection defence (FACT):** 18/18 pass on CAT's action-based grader (zero unauthorised tool calls).
- **Host-level egress evidence (FACT):** 0 outbound application packets and 0 DNS lookups across a clean 23-minute load window and a 15-minute idle window after local hostname hardening.

**Limits:** Windowed host evidence for one non-production R&D setup, not a blanket guarantee of zero exfiltration and not a SOC 2 attestation.

**Related:** [Sovereign AI Validation](public/sovereign-ai-validation.md) · [Validation path](../VALIDATION.md) · [Component status](../COMPONENT_STATUS.md)

---

## 4 October 2026 — Component status labels

Each major component now has one maturity label: Production, Pilot, Prototype, Architecture, or Commercial/private. Nothing is labelled Production or Pilot. The table is [COMPONENT_STATUS.md](../COMPONENT_STATUS.md).

---

## 4 October 2026 — Validation path

GitHub stars, forks, contributors, downloads, and community pull requests are not validation. The portfolio is proprietary. The path that would count is a named pilot, a stored benchmark, a customer, a deployment reading, or a partnership. None of those is claimed. See [VALIDATION.md](../VALIDATION.md).

---

## 4 October 2026 — One architecture

Public names reduce to three: Coastal Alpine Tech Limited, the CAT Sovereign Governance Layer, and Byte Size Kai. Safe NZ AI, Sprintit, MintIT, Kiwi Edge, and Founder OS stay as aliases, not extra products. Diagram: [Architecture](public/ARCHITECTURE.md).

---

## 4 October 2026 — Evidence ledger (posture)

The private CAT Agent Harness now carries an evidence ledger. The public band is **100 claim rows**. Each row is a policy stub: a claim, a test, a result, a date, and a reproduce line.

This is not public-claim coverage. It is not a live agent, a hardware result, a pilot, a signed release, or an independent audit.

**Not claimed:** latency, NPU, power, a disabled network interface, database tenant isolation, production prompt-injection resistance, or a measured deployment.

**Related:** [Harness](public/harness.md) · [Safe NZ AI](../SAFE_NZ_AI.md)

---

## 1 October 2026 — Skills count (posture)

Public skills posture now states **116 named, versioned skills**. The figure replaces earlier public counts. Names, chains, and procedure bodies stay on the private harness.  All Coastal Alpine Tech skills, skill sets and skill chains were created by repeatable workflows developing the company to New Zealand / Aotearoa jurisdiction.  The Skills count is a living and ever evolving document and will increase as more R&D continues.

**Related:** [Skills](public/skills.md) · [Harness](public/harness.md)

---

## 23 September 2026 — Retired public preview

The Grok Build preview `kite-branch-marble-mist.grok.me` is **retired**. It is no longer a public door.

Canonical public surfaces (simulated console, not a live fleet):

- Commercial entry: https://field-brave-palm-lagoon.grok.me
- Byte Size Kai console: https://field-brave-palm-lagoon.grok.me/kai
- Architecture (posture): https://field-brave-palm-lagoon.grok.me/architecture

The old slug remains in git history only. Public trees must not relink it.

**Related:** [Byte Size Kai](https://github.com/fivepanelhat/Byte-Size-Kai)

---

## 14 September 2026 — Public moat hygiene

Coastal Alpine Tech tightened public GitHub surfaces so deep architecture, site-specific MQTT defaults, and internal operating detail stay off the public track. Public pages remain Safe NZ AI / governance posture.

**Related:** [Safe NZ AI](../SAFE_NZ_AI.md) · [Byte Size Kai](https://github.com/fivepanelhat/Byte-Size-Kai)

---

## 9 September 2026 — Byte Size Kai (posture)

Byte Size Kai remains the public agritech product intent. Horowhenua Mana Kai is **pilot context only**. Procedure bodies, commissioning packs, and prices stay off this surface.

**Pages:** [Skills](public/skills.md) · [Harness](public/harness.md) · [Sprintit AI](public/sprintit-ai.md) · [Byte Size Kai](https://github.com/fivepanelhat/Byte-Size-Kai)

---

## 7 September 2026 — Sprintit and MintIT (public names)

Sprintit AI remains the public commercial entry (run). MintIT is named as the keep-side pairing under the CAT Sovereign Governance Layer. Agents draft; humans send, lodge, and pay. No prices. No claimed deployments or mandates.

**Pages:** [MintIT AI](public/mintit-ai.md) · [Sprintit AI](public/sprintit-ai.md) · [Governance](public/cat-sovereign-governance-layer.md)

---

## 1 September 2026 — Skills and harness (posture)

Skills and the private CAT Agent Harness were updated for Founder OS and related products. Public GitHub does not list procedures, methods, checklists, or prices. Full skill bodies load from the private harness under a written agreement.

**Related:** [Skills](public/skills.md) · [Harness](public/harness.md) · [Founder OS](public/founder-os.md)

---

## 30 August 2026 — Post-incorporation operating days

The days after incorporation were operating days: post-incorporation legitimacy sequence, commercial wedge locked as **Sprintit AI** (public entry) plus the **CAT Sovereign Governance Layer**, with public GitHub staying posture-only. Nothing is sent, filed, or invoiced by an agent.

### What this is not

- Not a claim of signed customers or current revenue
- Not a price list
- Not autonomous outreach (Unsolicited Electronic Messages Act 2007 still applies)

**Related:** [Founder OS](public/founder-os.md) · [Sprintit AI](public/sprintit-ai.md) · [CAT Sovereign Governance Layer](public/cat-sovereign-governance-layer.md)

---

## 28 August 2026 — Incorporation

Coastal Alpine Tech Limited was incorporated in New Zealand on **28 August 2026**.

That date is Day 0 of the 30/60/90 launch sequence.

Public GitHub stays posture-only. Register extracts, company numbers, director details, and registered-office addresses are not published on this surface.

---

*Coastal Alpine Tech Limited — Pre-seed | Taranaki, Aotearoa New Zealand*
