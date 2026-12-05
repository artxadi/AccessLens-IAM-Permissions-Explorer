# AccessLens — product design write-up

## Problem and user
Cloud security engineers responsible for multiple cloud accounts must identify excessive, unused and risky IAM permissions. Provider-specific policy formats and incomplete usage context make it hard to decide which identities need attention and how access can be reduced safely.

The primary persona is a cloud security engineer who monitors AWS, Azure and Google Cloud identities, investigates risky grants, coordinates with application owners and must avoid disrupting production services.

## Proposed solution
1. **IAM Overview:** risk summary, illustrative signal mix and priority findings table help the engineer decide where to start.
2. **Permissions Explorer:** search and filters by provider, account, risk and last-used activity. The inventory keeps identity type, assigned access, last-used evidence and severity visible together.
3. **Identity Details & Remediation:** explains risk, compares current access with a least-privilege draft, identifies resource scope, and presents owner approval, security approval, audit history and rollback considerations.

## Prioritization
P0 includes the three-screen investigation journey, search and filters, identity evidence, policy comparison, approval request and sample CSV export. P1 adds persistent reviews, policy simulation and resource-level diffs. P2 adds provider integrations, a normalized permission model and controlled remediation execution.

## Design decisions and safeguards
The interface moves from portfolio-level signals to an individual identity without hiding account context. Severity is paired with a reason and usage evidence. A proposed policy is explicitly a draft: the interface does not imply access can be removed automatically. Owner review, security approval, resource scope, change history and rollback are shown before a production change.

## Success measures
Median time to identify a high-risk identity, findings assigned to an owner, review completion, recommendation acceptance, confirmed reduction in unused permissions, false-positive rate and remediation rollback rate.

## Prototype scope
The implementation uses eight fictional identity records. Risk labels and policy proposals are illustrative; it does not connect to cloud providers, calculate production risk, persist approvals or change permissions.
