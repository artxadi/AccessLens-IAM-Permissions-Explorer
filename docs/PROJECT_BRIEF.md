# Product brief — AccessLens

## Problem statement
Security engineers managing multiple cloud accounts need a clear way to identify excessive, unused or risky IAM permissions. Provider-specific policy formats and incomplete usage context make prioritization difficult.

## Primary persona
Cloud security engineer monitoring AWS, Azure and Google Cloud identities; investigating risky grants; coordinating access reviews with service owners; and avoiding production disruption.

## Product goal
Move from portfolio-level risk signals to evidence-backed identity review and safe least-privilege remediation proposals.

## Prioritization
**P0:** Cross-account overview, search and filters, identity inventory, detail evidence, current-versus-proposed policy comparison, approval request and CSV export.

**P1:** Persistent review campaigns, policy simulation, resource-level policy diff, remediation status and detailed audit events.

**P2:** Provider integrations, normalized permission model, identity graph, telemetry-backed unused permission detection and controlled remediation execution.

## Success metrics
Median time to identify a high-risk identity; percentage of findings assigned to an owner; review completion rate; recommendation acceptance rate; confirmed reduction in unused permissions; false-positive rate; and remediation rollback rate.

## Assumptions
The current UI uses fictional sample data. Risk labels and policy proposals are illustrative, not production analysis. No cloud APIs, authentication, persistence or permission changes are implemented.
