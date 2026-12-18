# 06 · First delivery experiment

[Home](../README.md) · [Verification](07-verification.md)

**Question** — How much effort does generation save beyond the same engineer using AI, a good template and shared components?

## First journey

A requester registers a fictional supplier. A separate authorised approver finds the request, reviews it, records a decision and sees a persisted outcome after reopening the application. A person outside the department cannot decide it through either the screen or API. Use the [proposed business examples](05-blueprint.md).

Include a polished responsive list, clear detail screen, accessible form, C# business operation, PostgreSQL persistence, history and independent checks. Exclude real bank details, payments, infrastructure provisioning and a visual designer.

## Evolution sequence

1. Register a supplier.
2. Add contact and address data.
3. Introduce independent approval.
4. Restrict decisions by department.
5. Add supporting documents with access controls.
6. Allow multiple departments after resolving ownership.
7. Add a threshold for purchase requests involving the supplier. Clarify currency, exact boundary and pending cases.
8. Add reporting. Test against known totals.
9. Change classifications while preserving historical records.
10. Add an unanticipated client-specific behaviour and verify that regeneration preserves it.

Start with steps 1–4 as one complete trial. Keep later steps as change requests, outside the initial implementation brief. Recheck affected prior outcomes after each change.

## Transfer check

Generate a fleet allocation feature with a different invariant. Two concurrent requests cannot both receive the same vehicle for the same exclusive period. Measure reusable mechanisms and project-specific work separately. This checks transfer to one more domain, with no general claim of universal competence.
