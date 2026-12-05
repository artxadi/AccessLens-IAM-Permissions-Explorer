# Manual acceptance checklist

Run locally with `python -m http.server 8000` and open http://localhost:8000.

## Navigation
- [ ] Overview, Permissions, Identities, Access Reviews and Audit Log open.
- [ ] Back to explorer returns to the inventory.
- [ ] Mobile menu opens and closes the sidebar.

## Overview
- [ ] Eight sample identities are shown.
- [ ] Priority findings open the correct identity.
- [ ] CSV export downloads a file.

## Permissions Explorer
- [ ] Search matches identity, provider, account, type, access, reason and owner.
- [ ] Provider, risk and last-used filters narrow the inventory.
- [ ] Clear filters restores the full inventory.
- [ ] Identity details open for the selected record.

## Remediation
- [ ] Current and proposed access are distinguished.
- [ ] Policy preview opens.
- [ ] Approval request creates a session-local review request.
- [ ] UI clearly states that no permission is changed.
- [ ] Rollback guidance is visible.

## Governance and responsive behavior
- [ ] Access review campaign can be created.
- [ ] New events appear in Audit Log.
- [ ] Refresh resets session-only requests as documented.
- [ ] Mobile layout, visible keyboard focus and modal Escape behavior are usable.
