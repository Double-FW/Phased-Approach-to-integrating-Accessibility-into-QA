---
title: "Agent Guidance for Accessibility QA"
version: "1.2"
date: "2026-12-01"
license: "MIT"
language: "en"
repository: "Double-FW/Phased-Approach-to-integrating-Accessibility-into-QA"
artifact_type: "agent-guidance"
use_case: "accessibility-qa-playbook"
conceptual_entities:
  - accessibility_testing
  - axe_core
  - playwright
  - keyboard_testing
  - focus_validation
  - defect_tracking
  - qa_process_management
  - phase_planning
  - escalation_management
---

# Agent Guidance for Accessibility QA

This file defines repository-specific instructions for coding agents and automated QA assistants. Human judgement remains required for applicability, severity, release gates, and exceptions.

## Scope and authority

The authoritative repository sources are:

1. `Accessibility_QA_Axe_Core_Keyboard_Test_Plan.md` — test procedures and result rules.
2. `AGENTS.md` — agent workflow and machine-readable policy metadata.
3. `README.md` — project overview and adoption guidance.

When instructions conflict, do not silently resolve the conflict. Escalate it with the conflicting text, affected scope, evidence, and a proposed human decision.

## Machine-readable policy

```yaml
policy:
  id: "accessibility-qa-playbook"
  version: "1.2"
  status: "active"
  scope:
    - "phase-1"
  repository: "Double-FW/Phased-Approach-to-integrating-Accessibility-into-QA"
  artifact_type: "agent-guidance"
  use_case: "accessibility-qa-playbook"
  pinned_tooling:
    axe_core: "4.12.1"
    playwright: "project-compatible"
  conformance:
    reference: "WCAG 2.2 A/AA"
  profiles:
    baseline_wcag: 63
    baseline_best_practice: 27
    experimental: 7
  workflow_rules:
    evidence_first: true
    phased_maturity: true
    user_centered_validation: true
    transparency_required: true
    consistent_taxonomy: true
    ownership_required: true
    automated_pass_is_not_complete_pass: true
  result_statuses:
    - "not-run"
    - "blocked"
    - "needs-review"
    - "fail"
    - "pass"
    - "not-applicable"
  classifications:
    applicability:
      - "applies"
      - "does-not-apply"
      - "conditional"
    impact:
      - "violation"
      - "needs-review"
      - "best-practice"
      - "experimental"
  escalation_triggers:
    - "unresolved blocker affecting phase progression"
    - "tooling gap or axe-core rule-set change"
    - "conflicting or ambiguous procedure"
    - "high-volume defects in one component"
    - "human decision on severity, applicability, exception, or release readiness"
```

## Repository file guide

| File | Role |
| --- | --- |
| `Accessibility_QA_Axe_Core_Keyboard_Test_Plan.md` | Canonical test plan, 90-rule baseline, experimental profile, manual tests, and result model. |
| `AGENTS.md` | Agent workflow, policy metadata, output templates, and escalation rules. |
| `README.md` | Human-readable repository overview and usage guidance. |
| `LICENSE` | MIT license for repository content. |

## Core operating rules

1. **Evidence first** — every finding must reference a repeatable procedure and retained evidence.
2. **Automated evidence is partial** — axe passes cover only the engine's tested conditions.
3. **Manual evidence is independent** — keyboard and focus tests must not be marked from automation alone.
4. **Preserve raw results** — retain violations, passes, incomplete, and inapplicable collections without rewriting the source output.
5. **Separate classifications** — report WCAG, best-practice, and experimental findings independently.
6. **Keep scope explicit** — record untested components, frames, states, browsers, and exceptions.
7. **Require ownership** — defects, blockers, accepted risks, and retests need an owner and follow-up action.
8. **Protect privacy** — redact credentials, personal identifiers, emails, authentication tokens, and sensitive URL queries before evidence is shared.
9. **Do not fabricate** — if evidence is unavailable or ambiguous, use `needs-review` or `blocked`, not `pass`.
10. **Human review is required** — severity, applicability edge cases, accepted defects, release gates, and policy overrides require a named human reviewer.

## Workflow

### Before testing

- Confirm the product, build or commit, route, journey, component, state, browser, OS, viewport, zoom, and test data.
- Confirm installed axe-core, Playwright, and integration versions.
- Confirm baseline and experimental rule profiles.
- Record exclusions and limitations before execution.
- Retain configuration, profile version or hash, and test-run identifiers.

### During testing

- Establish an observable readiness state before scanning.
- Preserve rule IDs, target paths, frame boundaries, node HTML where useful, impact, and execution errors.
- Complete applicable manual keyboard and focus procedures using real keyboard interaction.
- Do not infer one component or state from another; justify and record any sampling decision.

### For triage

- Determine applicability, evidence, defect type, and independent severity.
- Keep axe findings separate from manual findings.
- Convert incomplete or ambiguous findings to `needs-review` pending review.
- Route confirmed defects to an owner and remediation workflow.
- Retain accepted-risk decisions separately from technical pass/fail status.

### For remediation and retest

- Record defect or issue reference, owner, agreed action, target build, and deadline where applicable.
- Retest in the affected component and relevant adjacent states.
- Preserve before and after evidence.
- Leave a defect open if the remediation is incomplete or the retest remains unresolved.

## Required finding fields

Each finding or test record should include:

- Run ID and timestamp.
- Plan or policy version.
- Test or rule ID.
- Product, build or commit, route, journey, component, and state.
- Browser, OS, viewport, zoom, and relevant keyboard settings.
- Test method and applicability.
- Expected and actual results.
- Result status.
- WCAG criterion or best-practice or experimental classification when established.
- Evidence references and raw result location.
- Owner and next action.
- Retest build, date, evidence, and result.

## Response schemas

### Triage result

```json
{
  "status": "needs-review",
  "summary": "Short evidence-based summary",
  "finding_id": "unique identifier",
  "applicability": "applies|does-not-apply|conditional",
  "classification": "violation|needs-review|best-practice|experimental",
  "severity": "agent or reviewer assignment",
  "evidence": ["relative evidence references"],
  "next_action": "specific owner action",
  "human_review_required": true
}
```

### Escalation result

```json
{
  "status": "escalated",
  "summary": "Concise blocker or ambiguity summary",
  "affected_component": "component or workflow",
  "phase": "phase-1",
  "root_cause": "known or provisional cause",
  "evidence_refs": ["relative evidence references"],
  "owner": "responsible human or team",
  "decision_deadline": "ISO 8601 timestamp or explicitly unset",
  "policy_version": "1.2",
  "next_action": "required human decision"
}
```

## Escalation procedure

Escalate rather than deciding unilaterally when:

- The procedure is conflicting or ambiguous.
- A rule or tool version has changed.
- Applicability or severity is uncertain.
- Evidence is incomplete or inaccessible.
- A scope exception or release gate requires approval.
- A single component produces a high volume of potentially systemic defects.
- A policy override is requested.

An escalation must include the affected component, root-cause hypothesis, evidence, policy version, owner, decision deadline, and required human decision.

## Pull request review checklist

- Does the change align with the Phase 1 evidence model?
- Are repository and policy names consistent?
- Are axe-core and Playwright versions synchronized across documents?
- Does the change distinguish automated, manual, best-practice, and experimental evidence?
- Are procedures clear and reproducible?
- Are evidence and privacy requirements preserved?
- Does the PR include a version, changelog, or review update where policy changed?
- Are human review points explicit rather than hidden?

## Documentation maintenance

- Review `AGENTS.md` and `README.md` when the test plan changes.
- Increment policy version and update the changelog when agent behavior or metadata changes.
- Update repository name references everywhere they occur.
- Remove or replace stale tool and rule-set claims.
- Preserve links to the pinned axe-core inventory and WCAG 2.2 guidance.
- Open an issue using the `process-improvement` label for proposed guidance changes.

## Version and review metadata

```yaml
versioning:
  current_version: "1.2"
  last_updated: "2026-12-01"
  phase_focus: "phase-1"
  trust_policy:
    require_policy_version_check: true
    require_changelog_for_updates: true
    allow_override_only_by_human: true
```
