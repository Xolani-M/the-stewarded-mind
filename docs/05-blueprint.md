# 05 · Application blueprint draft

[Home](../README.md) · [Trial](06-mvp.md)

## Discovery inputs

Start with [the opportunity](09-opportunity.md). Track each consequential claim by source locator, version, date, business scope, evidence status, decision owner and effective date if known. Link it to affected examples and screens. A source can be authentic and its policy superseded. Record a proposal separately from its acceptance.

Keep client requests, dependencies, industry suggestions and exclusions distinct. Give demo scenarios a coverage status and the revision shown. A BA can take the differences to the client without regenerating every artefact.

## Supplier engineering example

A concise model for discussion before implementation. All rules below are synthetic examples pending acceptance. Use a stable internal identifier for each concept so a display-label change cannot silently become a destructive schema change.

| Concept | Supplier example |
| --- | --- |
| Actor | Requester and designated department approver |
| Entity | Supplier application with tenant, department, requester, name, status and revision |
| Action | Register, submit, approve, reject, view permitted history |
| Rule | An authorised approver in scope may decide a pending request they did not submit |
| Event | Decision committed with actor, timestamp, outcome, request identity and policy revision |
| Outcome | Only an approved supplier is eligible for ordering under this trial rule |

## Proposed behaviour

| Current state | Action | Result |
| --- | --- | --- |
| Draft | Submit complete application | Pending |
| Pending | Approve with current authority and matching revision | Approved |
| Pending | Reject with reason and current authority | Rejected |
| Any | Wrong scope, own submission or missing required authority for decision | No decision committed |
| Already decided | Conflicting second decision | Preserve first decision and report conflict |

A retry of the same authorised operation with identical input should return the established result. Reusing its identifier with different input must not create a second effect. Keep the scope of the identifier explicit.

## Questions the model cannot answer alone

Who can edit or resubmit after rejection? Which department is authoritative after transfer? If a new policy affects pending applications, which date or event determines applicability? Who can view documents? Resolve applicable cases before implementing those behaviours. Do not infer policy from a generated screen.

For each new requirement, record the source, example, counterexample, affected roles and any consequential unknown. Prefer an explicit C# policy when configuration becomes harder to understand than the code.
