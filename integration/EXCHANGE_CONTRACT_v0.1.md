# MINERVA Exchange Contract v0.1
Status: candidate for synthetic testing; not frozen.
Authorization: MIN-INT-G02, 2026-12-01, detailed schema development.
Authority: architecture/02-shared-architecture.md. Does not replace artifact 03 or specialist contracts.

## Common envelope
All records require schema_version ("0.1"), record_type, record_id, project_id, version (positive integer), actor_id, created_at (RFC3339), and payload. Unknown fields rejected. IDs are opaque stable strings. References bind record ID, version, and SHA-256 of exact stored UTF-8 bytes. Hashes are integrity evidence, not authentication. Git commit and authenticated writer evidence are separate.

## Payloads
PROJECT: name, intent (need, subject, audience, objective, outcome), requirements, sources, assets, deliverables, participants, active_lead, stage, next_action, decisions, issues, warnings, blockers, specialist_state_refs. MINERVA alone resolves shared truth changes; preserve history.
ASSIGNMENT: project_ref, deliverable_id, capability_id, assignee, instructions, allowed_operations, input_refs, expected_outputs, acceptance_criteria, authorization_ref, limits (timeout_seconds, max_attempts), dependencies. Synthetic scope only. Immutable once authorized.
RESULT: assignment_ref, attempt_id, outcome (succeeded, failed, partial), completed_work, artifact_refs, validation_evidence, warnings, blockers, proposed_changes. Success is not acceptance.
REVISION: assignment_ref, result_ref, target_artifact_ref, corrections, preserve_requirements, acceptance_criteria. New assignment required; prior result retained.
STATUS: assignment_ref, attempt_id (nullable before claim), state, previous_status_ref (nullable for first event), stage, progress, blockers, pending_decisions, next_action. Append-only events; no independent mutable status authority.
MANIFEST: assignment_ref, attempt_id, artifacts (artifact_id, version, relative_path, sha256, bytes, media_type, source_refs). Paths confined to approved synthetic workspace; reject absolute paths, traversal and symlink escape.

## Execution rules
Created -> authorized -> claimed -> running -> ready_for_review -> accepted or revision_required. Failed, waiting, paused and cancelled are explicit states. Retry uses new attempt ID; revision uses new assignment ID. A claim must use atomic expected-head update before execution; conflict stops execution. No automatic stale claim takeover. Authorization must be verified against trusted actor and scope, not merely asserted in JSON. Result and manifest must match exact assignment and attempt; reject stale project references unless explicitly reauthorized. Review independently checks artifacts and criteria. Final project acceptance belongs to AJ. Workers may propose but never directly change shared truth.
## Storage
Private exchange, synthetic data only. Record files immutable by ID/version; status append-only. No credentials, real district data, production assets or autonomous triggers. Public repository contains schemas and sanitized evidence only.
## Validation gates
Structural JSON Schema validation, referential integrity, actor/authorization checks, path confinement, checksum verification, lifecycle transition checks, duplicate claim rejection, independent acceptance review. Structural validation alone cannot certify execution or authorization.
## Open work
Machine-readable schemas, positive/negative fixtures and validator execution; reconcile latest formal handoff and specialist interfaces; approve test execution separately. No production changes.
