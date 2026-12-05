# Development handoff

## Suggested architecture
Cloud providers (AWS IAM/CloudTrail, Azure Entra ID/RBAC, Google Cloud IAM/Audit Logs) → provider adapters → normalized identity and permission model → risk analysis and evidence service → review/approval service → AccessLens web app.

## Suggested normalized entities
- CloudAccount: provider, account/project/subscription ID, display name and environment.
- Identity: provider identity ID, name, type, owner, account ID and status.
- PermissionGrant: identity ID, role/policy, actions, resources, conditions and source.
- UsageEvent: identity ID, action, resource, timestamp and outcome.
- RiskFinding: identity ID, severity, reason, evidence references, first/last seen and status.
- ReviewRequest: finding ID, owner, reviewer, status, due date and decision.
- RemediationChange: before/after policy, approval record, execution status and rollback reference.
- AuditEvent: actor, action, target, timestamp, request ID and outcome.

## Risk engine requirements
A production score must be evidence-backed and explainable. Consider wildcard actions/resources, privilege level, last successful usage, trust relationships, resource sensitivity, environment criticality, policy conditions and telemetry coverage. Do not treat not-observed as proof of unused permission; record the observation window and confidence.

## Safe remediation requirements
1. Generate a recommendation from provider policy and usage evidence.
2. Resolve exact actions, resources and conditions.
3. Simulate the proposed policy where supported.
4. Identify dependent workloads and impact.
5. Obtain owner and security approval.
6. Apply through a controlled change pipeline.
7. Verify workload health and access outcomes.
8. Keep a tested rollback path.
9. Write immutable audit events.

## Security requirements
Authenticate users; enforce tenant and account authorization server-side; use least-privilege provider roles; keep secrets out of browser code and Git; validate every remediation request; protect against CSRF, XSS and insecure direct object references; encrypt data; and retain tamper-resistant audit records.

## Prototype limitations
Static front-end only: no backend, provider adapter, production risk engine, authentication, persistent review requests, policy simulation or policy mutation.
