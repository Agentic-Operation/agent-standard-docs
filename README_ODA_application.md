# README_ODA_application — Applying Agentic Operations in an ODA environment

| Field | Value |
|---|---|
| Document | README_ODA_application |
| Version | 0.1.0 |
| Status | Draft for review |
| Audience | Practitioners working in an ODA (Open Digital Architecture) environment who know the **conventional names from the original assets** and need to apply the Agentic-Operation specs and runtime system |
| Date | 2026-12-21 |
| Governing mappings | [AO-ATP-004 plan](https://github.com/Agentic-Operation/agent-conformance/blob/main/docs/AO-ATP-004-opendea-referenced-agent-operations-implementation-plan.md) · [I-0 re-base mapping (decided)](https://github.com/Agentic-Operation/agent-conformance/blob/main/docs/AO-ATP-004-I0-rebase-mapping.md) · [Phase 1 pilot report](https://github.com/Agentic-Operation/agent-conformance/blob/main/docs/XREF-PILOT-2026-12-21.md) |

> **How to read the conventional names in this guide.** The left-hand columns use the
> conventional names found in the original assets (ODA components, TMF Open APIs, eTOM
> processes, SID entities, GB1022/GB1033, IG1412, ODP-EL) **only as entry-point labels**
> so you can find your way from what you already know. They are migration documentation,
> not normative references: every normative asset in this system references **OpenDEA
> catalog entity ids** only. This is the "what maps to what in OpenDEA land" guide.

## 1. What you are applying

The system has two halves that meet at the **catalog reference block**
(`{catalog, pinned_version, entity_id, lifecycle_status, role}`):

- **Agentic-Operation (this org)** — the agent contracts and the runtime system:
  [agent-profile-management](https://github.com/Agentic-Operation/agent-profile-management) (define),
  [agent-bootstrap-management](https://github.com/Agentic-Operation/agent-bootstrap-management) (onboard),
  [agent-discovery-card](https://github.com/Agentic-Operation/agent-discovery-card) (source/discover),
  plus [agent-registry](https://github.com/Agentic-Operation/agent-registry),
  [agent-rollout-controller](https://github.com/Agentic-Operation/agent-rollout-controller),
  [agent-orchestrator](https://github.com/Agentic-Operation/agent-orchestrator),
  [tool-mcp-manager](https://github.com/Agentic-Operation/tool-mcp-manager),
  [model-authority](https://github.com/Agentic-Operation/model-authority) and the
  [agent-conformance](https://github.com/Agentic-Operation/agent-conformance) kit.
- **OpenDEA (technehub-labs)** — the cardinal catalogs that own every piece of business
  and system semantics. Your artifacts **reference** these; they never redefine them.

Non-TMF external standards are unchanged and still apply: A2A (card base), MCP, WoA,
Sigstore/Rekor, NIST AI RMF.

## 2. The mapping guide — conventional names → OpenDEA land

| Conventional name (original assets) | OpenDEA counterpart | id shape / worked example | Where it appears in the specs |
|---|---|---|---|
| **ODA Component** | `dea:InformationSystemComponent` (ISC; APC/IGC specialisations) in [dea-catalog-application-components](https://github.com/technehub-labs/dea-catalog-application-components) | `dea:information-system-component-*` | `component_relationship` + `executing_component_refs` (was `oda_relationship`; rename decided OP-5) |
| **TMF Open API** (e.g. TMF629 Customer Management v4, TMF637, TMF678) | `dea:IntegrationInterface` (IFI) in [dea-catalog-integration-interfaces](https://github.com/technehub-labs/dea-catalog-integration-interfaces), or Information System Service in [dea-catalog-information-system-services](https://github.com/technehub-labs/dea-catalog-information-system-services) | `dea:integration-interface-*` / service ids + `catalog_ref` | `integration_interface_ref` (was `tmForumApiRef`); profile §5.2 touchpoints; card `defaultDataContracts` |
| **eTOM process** (GB921, e.g. "1.1.1.2 Become Customer") | `dea:BusinessProcess` in [dea-catalog-business-processes](https://github.com/technehub-labs/dea-catalog-business-processes) (145 canonical L2 processes) | `processes:process-pr-build-nygvw7` (*Build Customer Acquisition Channels*) | `business_process_ref` (was `etom_process_ref`); `bound_core_task` values |
| **SID entity** (GB922) | `dea:InformationModel` in [dea-catalog-information-models](https://github.com/technehub-labs/dea-catalog-information-models); consumable forms are `dea:InformationAsset` in [dea-catalog-information-assets](https://github.com/technehub-labs/dea-catalog-information-assets) | `dea:information-model-*` / `dea:information-asset-*` | `defaultDataContracts[].format: opendea-information-model` (was `tmforum-sid`; OP-4) + `entities` refs |
| **GB1022 business capability** (e.g. "Customer Data Management") | `CAP` in [dea-catalog-business-capabilities](https://github.com/technehub-labs/dea-catalog-business-capabilities) | `capabilities:capability-customer-management-f3n8wb` (active/canonical) | `bound_business_capability` values + `catalog_ref` |
| **GB1033 function** (`F-xxxx`) | `dea:InformationSystemFunction` (ISF) in [dea-catalog-system-functions](https://github.com/technehub-labs/dea-catalog-system-functions), or a CAP record per semantic fit | `dea:information-system-function-*` | `skills[].id` / `skill_bindings[].skill_id` + `catalog_ref` |
| **OASF skill** (`TMF-OASF 3015` style) | ISF record (granular function); F2→F4 `parent_function` decomposition gives the many-skills-one-capability hierarchy natively | `dea:information-system-function-insight-generation` (existing record) | `skills[].id` / `skill_bindings[].skill_id` + `catalog_ref` |
| **IG1412 autonomy L1–L5 + MUI** | [aocl](https://github.com/technehub-labs/aocl) closed-loop maturity assessment (L1–L5 retained as the label) | `autonomy_assessment {aocl_level, vectors, interaction_model, assessment_ref}` | `classification.autonomy_level` (label kept) + new `autonomy_assessment` block (OP-3) |
| **IG1412 8-component agent model** | [dea-catalog-agent-foundry](https://github.com/technehub-labs/dea-catalog-agent-foundry) pattern library (ReAct, Plan-and-Execute, Supervisor-Worker…) + ISF `parent_function` decomposition | pattern refs + `dea:information-system-function-*` | profile §3.1 operational architecture (OP-3) |
| **ODP-EL embargo / burden tokens** | `dea:Guardrail` (GRD) in [dea-catalog-guardrails](https://github.com/technehub-labs/dea-catalog-guardrails) with enforcement maturity `advisory \| automated-warn \| automated-block \| platform-enforced` | `dea:guardrail-*` + `catalog_ref` | `security.deontic_embargoes` / `deontic_burdens`; card `deonticConstraints` (L3+ ≥1 each retained) |
| **GB988 metrics** | [dea-catalog-metrics](https://github.com/technehub-labs/dea-catalog-metrics) | `dea:metric-*` | profile §9 metrics + `catalog_ref` |
| **ODA runtime / canvas deployment** | ISC/APC executing components + [dea-catalog-infrastructure-components](https://github.com/technehub-labs/dea-catalog-infrastructure-components) + [dea-catalog-platform-services](https://github.com/technehub-labs/dea-catalog-platform-services) | component ids + per-environment inventory records | bootstrap `deployment`, `environments[]`, §6.3 inventory; rollout-controller |
| **TMF443 / TMF444 / TMF445 specs** | This org's Spec-443 / Spec-444 / Spec-445 repos (names kept per OP-2; provenance note only) | — | the three contract repos listed in `index.md` |
| **Data product / dataset with SLA** (data-mesh) | `dea:DataProduct` (DP) in [dea-catalog-data-products](https://github.com/technehub-labs/dea-catalog-data-products) — domain-owned, SLA-backed, owner/steward | `dea:data-product-*` + `catalog_ref` | profile §5.1 critical data inputs (the DP's SLA *is* the quality SLA); bootstrap dependency refs |
| **Actor / performer (incl. AI agents)** | `dea:Actor` (AC) in [dea-catalog-actors](https://github.com/technehub-labs/dea-catalog-actors) | `dea:actor-*` | agent identity join (D1: instance records live in agent-registry) |

## 3. How to apply it — step by step

### Step 0 — Pin the OpenDEA catalogs and find your counterparts

Clone the catalogs you will reference and locate your conventional asset's counterpart
in its `CATALOG.yaml` index (or `entities/**/index.yaml` for ISF). Every reference you
make must carry a `catalog_ref` block pinning that catalog version:

```yaml
catalog_ref:
  catalog: dea-catalog-system-functions
  pinned_version: "1.3"            # declared version of the target catalog
  entity_id: dea:information-system-function-insight-generation
  lifecycle_status: planned        # planned/candidate targets are flagged by the I-1 gate
  role: skill                      # skill|capability|process|data|information|interface|component|guardrail|model|assessment
```

### Step 1 — Define the agent (profile)

Author the profile with OpenDEA references: core tasks become `processes:*` ids,
skills become ISF/CAP ids with `catalog_ref` blocks, data inputs become DP refs,
deontic tokens become `dea:guardrail-*` refs, and autonomy carries an
`autonomy_assessment` block (aocl). Snippet:

```json
"skills": [{
  "id": "dea:information-system-function-insight-generation",
  "name": "loyalty.insight.generation",
  "bound_core_task": "processes:process-pr-improve-t6uvan",
  "catalog_ref": { "catalog": "dea-catalog-system-functions", "pinned_version": "1.3",
                   "entity_id": "dea:information-system-function-insight-generation",
                   "lifecycle_status": "planned", "role": "skill" }
}]
```

### Step 2 — Onboard the agent (bootstrap)

`skill_bindings[].skill_id` uses the same OpenDEA id + `catalog_ref`; `tool_bindings`
and `mcp_servers` wire tools; `model_bindings` resolve through the Model Management
Authority (pinned id+version+CID); `environments[]` carries per-environment overrides;
`component_relationship` + `executing_component_refs` place the agent on its ISC/APC
components; `integration_interface_ref` values declare the exposed/consumed interfaces.

### Step 3 — Publish and register (card + registry)

The card carries the same OpenDEA ids, `catalog_ref` blocks, and extensions under the
ratified namespace `https://github.com/Agentic-Operation/.github/extensions/`
(OP-1) — e.g. `.../environment-instances/v1` for per-environment instances. Register in
[agent-registry](https://github.com/Agentic-Operation/agent-registry); discovery is at
`/.well-known/woa.json`. Search by `skill_id` now takes an OpenDEA entity id.

### Step 4 — Deploy into the ODA environment

Map your ODA components to ISC/APC records and reference them in
`executing_component_refs`; map exposed Open APIs to IFI records and dependent ODA
services to ISS/DP refs (with the DP's SLA attached). Deploy per environment with
[agent-rollout-controller](https://github.com/Agentic-Operation/agent-rollout-controller)
(`POST /v1/bootstraps/{id}/deploy`, `.../rollback`); the §6.3 inventory record tracks
what runs where, and syncs to the registry's `environment-instances`.

### Step 5 — Govern

Constraints are [guardrails](https://github.com/technehub-labs/dea-catalog-guardrails)
with enforcement maturity — reference them from `deontic_embargoes`/`deontic_burdens`
and `deonticConstraints`; maturity minimums apply at higher autonomy (I-7). Autonomy is
assessed with [aocl](https://github.com/technehub-labs/aocl) (L1–L5 loops, HITL/HOTL/HOOTL);
approval flows, intervention, rollback and emergency termination are runtime controls in
the rollout controller / orchestrator (I-7/I-8), anchored to the
[Agentic Operations Trust Model](https://github.com/Agentic-Operation/.github/blob/main/docs/assurance/AO-TM-001-agentic-operations-trust-model.md)
(Intervention and Containment; Fail Closed Under Uncertainty).

### Step 6 — Validate everything

```bash
# Per-artifact gates (OpenDEA-only identifiers, catalog_ref required)
python3 validators/profile_lint.py   profile.json
python3 validators/bootstrap_validate.py bootstrap.yaml
python3 validators/card_validate.py  card.json

# Cross-artifact joins (C1–C20) and catalog-reference resolution (C21–C24 / XREF-001..005)
python3 validators/crosscheck.py --profile profile.json --bootstrap bootstrap.yaml --card card.json
python3 validators/check_cross_catalog_refs.py \
  --catalog dea-catalog-business-processes=/path/to/dea-catalog-business-processes \
  --catalog dea-catalog-system-functions=/path/to/dea-catalog-system-functions \
  --catalog dea-catalog-information-assets=/path/to/dea-catalog-information-assets \
  --strict --json

# Full suite (clones the spec repos; transition guard active until the spec PRs land)
bash run-all.sh
```

The I-1 gate fails on dangling references, retired targets and pin drift; `--strict`
escalates references to `planned`/`candidate` entities (production-bound assets must not
reference them); `--require-all` escalates references to catalogs you did not provide.

## 4. Worked example — loyalty agent, conventional name → OpenDEA id

| Conventional item (original asset) | OpenDEA target (decided mapping §4) |
|---|---|
| `TMF-OASF 3015` loyalty.lifecycle.enrolment | `dea:information-system-function-loyalty-lifecycle-enrolment` (new ISF record — catalog CR required) |
| `TMF-GB1033 F-1842` redemption.multi_currency.validate | `dea:information-system-function-customer-relationship-management-crm-system-customer-service-marketing-execute-entitlement-validation-on-case` (existing, planned — fit to be confirmed) |
| `bound_business_capability: "Customer Data Management"` | `capabilities:capability-customer-management-f3n8wb` (active/canonical) |
| core task "Member lifecycle orchestration" | `processes:process-pr-improve-t6uvan` (*Operate Customer Retention Programs*) — OP-6 proposal |
| core task "Real-time redemption validation" | `processes:process-pr-operate-bbe384` (*Manage Customer Relationship*) — OP-6 proposal |
| `etom_process_ref: "1.1.1.2 Become Customer"` | `processes:process-pr-build-nygvw7` (*Build Customer Acquisition Channels*; alt `processes:process-pr-activate-6qzuve`) — OP-6 proposal |
| extension URIs (`tmforum-agents/extensions/*`) | `https://github.com/Agentic-Operation/.github/extensions/*` (OP-1, ratified) |

## 5. When no OpenDEA counterpart exists

Do not invent a free-text substitute. File an evidence-gated CR in the owning catalog
(the catalogs' own admission pipelines); interim ids use the OpenDEA shape with
`lifecycle_status: planned|candidate`, which the I-1 gate flags as non-active
(XREF-003) until admission completes. The Phase 1 pilot found exactly this class of gap
in the wild: 17 distinct dangling ids in `dea-catalog-system-functions` (13 legacy
process ids, 4 functions without records) — see the
[pilot report](https://github.com/Agentic-Operation/agent-conformance/blob/main/docs/XREF-PILOT-2026-12-21.md).

## 6. Current state and transition notes

- Merged: AO-ATP-004 plan (agent-conformance#4), Phase 1 I-1 validator (#5), Phase 2a
  mapping + tooling re-base (#6), registry OpenDEA fixture (agent-registry#5).
- The spec-repo re-base PRs (profile → bootstrap → card) implement the decided mapping
  next; until they land, `run-all.sh` carries a transition guard that skips the
  per-artifact gates for not-yet-rebased examples.
- Owner-side filings (OP-7): the CR-012 amendment (CR-025 proposal) and CR-024 adoption
  package are in `agent-conformance/docs/handover/` for filing in
  `technehub-labs/dea-governance`.
- Decisions OP-1..OP-7 are recorded in the mapping's §6 decision record; this guide
  reflects them (namespace host, kept spec names, aocl autonomy model,
  `opendea-information-model` label, `component_relationship` rename, proposed BP ids).

## 7. References

- [AO-ATP-004 plan](https://github.com/Agentic-Operation/agent-conformance/blob/main/docs/AO-ATP-004-opendea-referenced-agent-operations-implementation-plan.md) · [I-0 mapping (decided)](https://github.com/Agentic-Operation/agent-conformance/blob/main/docs/AO-ATP-004-I0-rebase-mapping.md) · [Phase 1 pilot](https://github.com/Agentic-Operation/agent-conformance/blob/main/docs/XREF-PILOT-2026-12-21.md)
- [agent-conformance](https://github.com/Agentic-Operation/agent-conformance) — validators, I-1 gate, reusable CI workflow
- OpenDEA: [dea-metamodel](https://github.com/technehub-labs/dea-metamodel) · [dea-architecture-framework (OpenDEAM)](https://github.com/technehub-labs/dea-architecture-framework) · [dea-governance](https://github.com/technehub-labs/dea-governance) · catalogs linked in §2
- [Agentic Operations Trust Model (AO-TM-001)](https://github.com/Agentic-Operation/.github/blob/main/docs/assurance/AO-TM-001-agentic-operations-trust-model.md)
