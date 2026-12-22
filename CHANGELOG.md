# Changelog

## [Unreleased]

### Added

- README trust-model alignment section pointing the comms pack at the org-level Agentic Operations Trust Model definition (CR-AO-ORG-003).
- `README_ODA_application.md` — practitioner how-to for applying the specs and runtime system in an ODA environment: conventional-names (original assets) → OpenDEA mapping guide (ODA components, TMF Open APIs, eTOM, SID, GB1022/GB1033, OASF skills, IG1412, ODP-EL, metrics, data products, actors), step-by-step adoption (pin catalogs → define → onboard → publish/register → deploy → govern → validate), worked-example id table, and transition notes. AO-ATP-004 follow-up task (2026-12-21), ahead of the profile-spec PR; linked from `index.md` and `README.md`.

### Changed

- **AO-ATP-004 I-0 comms-pack re-base** (2026-12-21): the communication pack (`communication/00`–`10`) and `references/REFERENCES.md` now use OpenDEA semantics only — OpenDEA entity ids + `catalog_ref` blocks for skills/core tasks/capabilities, `component_relationship` + `executing_component_refs` (OP-5), `autonomy_assessment` via aocl (OP-3), guardrail-referenced deontic constraints (`dea:guardrail-*`), IFI/ISS `integration_interface_ref`s, `format: opendea-information-model` (OP-4), cross-checks C1–C24. Conventional names of the original assets remain only as provenance labels in `README_ODA_application.md` (the mapping guide, by design) and the REFERENCES provenance section. Spec-repo PRs: agent-profile-management#8, agent-bootstrap-management#7, agent-discovery-card#7.
- License unified to Apache-2.0 (CR-AO-ORG-002).

### Added (Phase 2 reshape)

- Canonical communication pack moved here from `agent-profile-management/docs/communication/`
  (00–09 one-pagers + overview, diagrams, references) plus `index.md` and `services/` runtime-service map.
