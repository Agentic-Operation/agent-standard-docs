# Glossary

| Term | Meaning | Source |
|---|---|---|
| AI Agent | A system that accepts/adopts a goal and autonomously performs tasks, makes decisions, and interacts with its environment. | Spec-443 / aocl |
| Agentic / Non-Agentic AI | Agentic: proactive, adaptive, self-directed, intentional. Non-Agentic: scripted/static; cannot exceed autonomy L2. | Spec-443 classification |
| Autonomy level L1–L5 | L1 Operator, L2 Collaborator, L3 Consultant, L4 Approver, L5 Observer — extent of operation without user involvement; assessed via the `autonomy_assessment` block. | aocl (authoritative, OP-3) |
| Autonomy assessment | `aocl_level`, vectors (goal_decisioning / data_veracity / feedback_intelligence), interaction model, assessment ref + `catalog_ref`. | aocl / Spec-443 classification |
| Interaction model | HITL / HOTL / HOOTL — the human-involvement pattern declared in `autonomy_assessment.interaction_model`. | aocl (OP-3) |
| Agency class / intelligence class / automation role / mobility / component relationship | The classification axes carried on all three artifacts (with `executing_component_refs`). | Spec-443 Front Matter |
| OpenDEA entity id | Canonical identifier shape `dea:*` / `processes:*` / `isf:*` / `capabilities:*` used for every business/system reference in the triad. | AO-ATP-004 I-0 / opendea_refs.py |
| catalog_ref | Reference block `{catalog, pinned_version, entity_id, lifecycle_status, role}` carried by every OpenDEA reference; resolution and lifecycle enforced by the I-1 gate. | AO-ATP-004 I-2 |
| Skill | Granular, machine-discoverable capability bound to the agent; identified by an OpenDEA entity id (e.g. `dea:information-system-function-*`) + `catalog_ref`. | Spec-443 §4.2 |
| Core task | Business process the agent supports, referenced as a `processes:*` id from the business-processes catalog. | Spec-443 §4.1 |
| Tool | Stateless external function/resource an agent invokes via MCP or equivalent. Contrast: skills are bound to the agent. | Spec-444 §3 |
| Integration interface ref | IFI/ISS entity id (+ `catalog_ref`) naming the interaction boundary a tool binding or data contract uses. | dea-catalog-integration-interfaces / ISS |
| MCP server | Hosts tools/resources for an agent; configured in Spec-444 `mcp_servers` (transports: stdio, sse, websocket, http). | MCP spec |
| CID (`content_identifier_cid`) | Content-addressable `sha256:...` identifier for artifact integrity. Required for production-bound instances. | Triad |
| Integrity wrapper | Keyless signing provenance (`signature_type`, `issuer`, `transparency_log`); verified at runtime (stage 3). | Triad / Sigstore |
| Deontic constraint | Machine-checkable obligation (**burden**) or prohibition (**embargo**) referenced as a `dea:guardrail-*` id from the guardrails catalog. ≥1 of each required at L3+. | Spec-443 §8.1 / dea-catalog-guardrails |
| Impact radius | Low / Medium / High. High = irreversible effects on customers, finances, or regulated disclosures. Constrains autonomy level. | Spec-443 §8.4 |
| Coordination posture | Solo / Participates as member / Orchestrates other agents. | Spec-443 §6.1 |
| Coordination variable | Shared state variable with explicit publisher and consumer (e.g. `DAILY_REDEMPTION_BUDGET`). | Spec-443 §6.2 |
| Sensitivity signal | Conditional behavioral gradient: "If [condition], I will [action]". | Spec-443 §6.3 |
| A2A | Agent-to-agent protocol, commonly JSON-RPC 2.0. Spec-445 is additive over the A2A Agent Card. | A2A |
| Web of Agents (WoA) | Discovery pattern: agents advertise at `/.well-known/woa.json` (media type `application/woa+json`). | IETF WoA draft |
| Discovery primitive / invocation interface | `well_known_path` + `base_url`/`invoke_path` + `handshake_protocol` (A2A JSON-RPC 2.0, MCP, custom). | Spec-443 §7.2 |
| Cross-check | Mechanical join between triad artifacts (identity fields, skill IDs, tools, auth, lifecycle) — C1–C20; plus C21–C24 catalog-reference resolution via the I-1 gate. Enforced by CI validators. | Cross-check manifest / agent-conformance |
| Conformance classes | [M] mandatory, [R] recommended, [O] optional, [M-conditional] mandatory-when-condition. | Spec-44X conformance clause |
| Lifecycle hooks | Executable scripts at `pre_bootstrap` / `post_bootstrap` / `pre_deploy` (signing, autonomy-case generation). | Spec-444 §8 |
| Model Management Authority | Governed registry of models (identity, provenance, eval evidence, license, risk class, policy) that skill `model_ref`s resolve through. | Spec-444 annex |
