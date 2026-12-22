# Worked example — Loyalty Management Agent

The same agent instance appears in all three repos' `examples/loyalty-agent/` so the join keys can be
verified side by side.

- **Classification:** `autonomy_level: L3` (Consultant) with an `autonomy_assessment` block (aocl:
  vectors goal_decisioning L3 / data_veracity L3 / feedback_intelligence L2, interaction model HOTL),
  `agency_class: Agentic AI`, `intelligence_class: Utility-Based Learning`,
  `automation_role: Worker Agent`, `mobility: Cross-Environment`,
  `component_relationship: component-adjacent` + `executing_component_refs`
  (`dea:information-system-component-customer-relationship-management-crm-system`).
- **Identity (must match in all three artifacts):** `id: loyalty-management-agent-v1(-bootstrap|-card)`,
  `uuid: 9e3b2f5d-4a8c-4f6e-8b1d-7c9a2e5f3b6d`, `version: 1.0.0-stable`,
  `provider: <team>`, CID `sha256:...`, Sigstore `integrity_wrapper`.
- **Skills (7):** OpenDEA entity ids `dea:information-system-function-loyalty-lifecycle-enrolment`,
  `...-loyalty-lifecycle-tier-progression`, `...-loyalty-tier-grace-period`, `...-loyalty-tier-fast-track`,
  `...-loyalty-analytics-churn-scoring`, `...-loyalty-campaign-winback-offer-selection` (proposed,
  `lifecycle_status: planned` pending catalog admission CRs) plus the existing CRM function
  `dea:information-system-function-customer-relationship-management-crm-system-customer-service-marketing-execute-entitlement-validation-on-case`;
  each carries a `catalog_ref` block, is bound to exactly one core task (`processes:process-pr-improve-t6uvan`,
  `...-pr-operate-bbe384`, `...-pr-design-pxydu3`, `...-pr-build-nygvw7`), and is present in
  Spec-443 §4.2, Spec-444 `skill_bindings`, and Spec-445 `skills[]`.
- **Tools / integrations:** bound as Spec-444 `tool_bindings` (keys are IFI ids — e-commerce
  multi-channel order intake, email-delivery transactional email, CRM customer-profile consolidation)
  and advertised as Spec-445 `defaultDataContracts` (`integration_interface_ref` + `catalog_ref`,
  plus an `opendea-information-model` contract on `dea:information-model-customer`).
- **Coordination:** posture "Participates as a member of a multi-agent system", protocol
  `a2a_jsonrpc`, variables `DAILY_REDEMPTION_BUDGET`, `MEMBER_CONSENT_FLAG` (each with publisher +
  consumer), conditional sensitivity signals.
- **Security:** `oauth2_oidc` (Keycloak), scopes `agent:execute, pos:write, ads:write, crm:read`;
  guardrail-referenced embargoes (`dea:guardrail-ac-3-1-...`, `dea:guardrail-ac-6-...`,
  `dea:guardrail-ac-4-8-...`) and burdens (`dea:guardrail-au-3-1-...`, `dea:guardrail-au-2-...`,
  `dea:guardrail-ac-4-1-...`); `impactRadius: medium`.
- **Lifecycle:** `deploymentStatus: approved`, ISO-8601 `lastUpdated`, maintenance plan (monthly drift
  assessment, quarterly autonomy-certificate renewal), `autonomyCaseRef` (required at L3+).

Walkthrough: start at the profile (`agent-profile-management/examples/loyalty-agent/`), follow
`spec444_bootstrap_ref` to the bootstrap, then `spec445_agent_card_ref` to the card — and back. If any
join key differs, the conformance-kit validator fails. The I-1 gate (`check_cross_catalog_refs.py`)
additionally resolves every OpenDEA reference against the pinned catalog clones — the proposed loyalty
skill ids are intentionally flagged until the owning catalog admits them.
