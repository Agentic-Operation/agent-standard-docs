# The Agent Triad — Spec-443 / Spec-444 / Spec-445

One AI agent, three contracts. This organization hosts three specifications that together let an
organization **define, source, onboard, and administer** AI agents:

| Spec | Repository | Lifecycle verb | Medium | Question it answers |
|---|---|---|---|---|
| **Spec-443 — AI Agent Profile** | [`agent-profile-management`](https://github.com/Agentic-Operation/agent-profile-management) | **Define** | Human-readable narrative (Markdown/Word) | What is this agent, what may it do, under what constraints? |
| **Spec-444 — AI Agent Bootstrap** | [`agent-bootstrap-management`](https://github.com/Agentic-Operation/agent-bootstrap-management) | **Onboard** | Declarative YAML under a `bootstrap_profile` root key | How is it built, tooled, secured, and run? |
| **Spec-445 — AI Agent Card** | [`agent-discovery-card`](https://github.com/Agentic-Operation/agent-discovery-card) | **Source** | JSON, additive extension of the A2A Agent Card | How do machines discover, verify, and call it? |

**Fourth pillar — the Model Management Authority** (see [05-model-management-authority.md](05-model-management-authority.md))
governs which models an agent may use. Assignment chain: **model → skill binding → agent → environment instance**.

## Semantic reference and authority precedence

Since the AO-ATP-004 I-0 re-base (owner decision 2026-12-21), the triad references the **OpenDEA
cardinal catalogs** ([technehub-labs](https://github.com/technehub-labs)) for all business and system
semantics — every reference is an OpenDEA entity id carrying a `catalog_ref` block
(`{catalog, pinned_version, entity_id, lifecycle_status, role}`). Authority precedence:
**aocl** prevails for autonomy assessment (the `autonomy_assessment` block; the L1–L5 label is
retained); the **OpenDEA catalogs** prevail for referenced business/system semantics; **A2A** prevails
for base Agent Card fields; each `Spec-44X` prevails for its own extensions. Readers arriving from the
conventional names of the original assets will find the conventional→OpenDEA mapping in
[README_ODA_application.md](../README_ODA_application.md); per-repo provenance lives in each spec
repo's `spec/annexes/MIGRATION-NOTE.md`.

## The join keys that hold the triad together

- **Identity fields** identical across all three artifacts: `id`, `uuid`, `version`, `provider`,
  plus production-bound `content_identifier_cid` (`sha256:...`) and `integrity_wrapper`
  (keyless signing: `signature_type`, `issuer`, `transparency_log`, e.g. Sigstore/Rekor).
- **Skill IDs** are OpenDEA entity ids (e.g. `dea:information-system-function-*`) with `catalog_ref`
  blocks — string-equality join keys across the triad. New skills are proposed through the owning
  catalog's CR process.
- **Companion pointers are bidirectional** (profile ↔ bootstrap ↔ card). A one-way pointer is non-conformant.
- The **cross-check validators** in each repo's `conformance-kit/` enforce these joins in CI
  (C1–C20 triad joins; C21–C24 catalog-reference resolution via the I-1 gate).

## Classification snapshot (carried on all three artifacts)

`autonomy_level` L1–L5 (L1 Operator, L2 Collaborator, L3 Consultant, L4 Approver, L5 Observer) with an
`autonomy_assessment` block assessed with **aocl** (vectors + HITL/HOTL/HOOTL interaction model);
`agency_class` Agentic AI / Non-Agentic AI (Non-Agentic cannot exceed L2); `intelligence_class`
(Simple Reflex … Utility-Based Learning); `automation_role` Worker / Planner / Orchestrator Agent;
`mobility` Static / Single-Environment / Cross-Environment; `component_relationship` standalone /
component-hosted / component-adjacent + `executing_component_refs` (drives the conditional data
contracts on the card).

## Three-stage validation (every production-bound artifact)

1. **Pre-commit** — schema validator + secret-leak detector; failure aborts the commit.
2. **CI gate** — schema validator + cross-check validator + test suites; failure blocks merge.
3. **Runtime** — verify the `integrity_wrapper` signature against the declared transparency log at agent startup; failure aborts startup.

## Lifecycle verbs → repositories

- **Define → Spec-443 (profile):** classification, scope & assumptions, operational architecture
  (agent-foundry patterns + ISF decomposition, 4-layer memory hierarchy, control flow, interface table),
  core tasks ↔ skills (OpenDEA entity ids + `catalog_ref`), data ecosystem (data products, information
  models, IFI/ISS integration interface refs), coordination & multi-agent behavior, UX &
  discovery/invocation, security & governance (guardrail-referenced deontic constraints
  (`dea:guardrail-*`), NIST AI RMF risk mapping, impact radius), performance metrics, deployment.
- **Source → Spec-445 (card) + registry:** discovery at `/.well-known/woa.json`, skill search by
  OpenDEA entity id / owning catalog, Sigstore integrity verification, sourcing checklist.
- **Onboard → Spec-444 (bootstrap):** runtime targeting, skill bindings to code/models, tool & MCP
  bindings (keys are IFI/ISS interface refs), protocol handlers, security/secrets injection, deployment
  & observability, validation, lifecycle hooks. Spec-444 extensions add per-environment `environments[]`
  overrides, `model_bindings`, and the per-environment deployment/inventory record.
- **Administer → all three:** status lifecycle (draft / in_review / approved / deprecated), maintenance
  plan, model-drift cadence, autonomy-certificate renewal (required at L3+), re-validation on any change,
  per-environment rollout state.

## Multi-agent systems

Coordination posture is one of **Solo / Participates / Orchestrates** ("Orchestrates" requires
`automation_role = Orchestrator Agent`). Coordination protocols: A2A JSON-RPC 2.0, REP, WoA, MCP.
Coordination variables have an explicit publisher and consumer; sensitivity signals are conditional
("If X, then I will Y"). Spec-443 adds a machine-readable **topology block** for swarms/hierarchies;
Spec-445 carries it in the `coordination` object. Note: a mesh has no single autonomy level — each
agent in it keeps its own L1–L5.
