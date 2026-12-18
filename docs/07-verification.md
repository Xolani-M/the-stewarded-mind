# 07 · Verification and economics

[Home](../README.md) · [Tickets](08-roadmap.md)

**No trial has run.** Define expected outcomes independently of generated code. Preserve failures and missing evidence. Do not turn this page into a new deployment gate.

For discovery, compare the [pre-meeting pack](09-opportunity.md) with ordinary preparation under equivalent conditions. Record questions repeated, irrelevant requests, critical omissions, unsupported claims, minutes and response to change. Keep the evaluator key out of the analyst context. A client policy is open until resolved by its owner. A successful desk exercise provides no proof of implementation.

## Engineering checks

| Case | Required observation |
| --- | --- |
| Valid independent approval | Exactly one decision and matching history survive reload |
| Wrong department, wrong tenant or self-approval | Direct API request fails and leaves the record unchanged |
| Conflicting concurrent decisions | At most one commits, the other sees a conflict |
| Response lost after commit | Retry reconciles the original result without duplicate effects |
| Older detail response arrives last | Current record remains visible and correctly labelled |
| User or tenant changes | Previous private state is inaccessible in the new scope |
| Upgrade populated database | Existing values and historical meaning survive |
| Generate unchanged input twice | No unexplained diff. Preserve a deliberate custom edit |
| Handover | Clean environment starts the client app with builder unavailable |
| User trial | Representative users can complete the journey without coaching, including correction of an error |

Use unit tests for rules, disposable PostgreSQL integration tests for persistence and concurrency, direct API checks for authorisation, and Playwright for complete browser journeys. Verify stored results separately. A mocked response cannot prove database behaviour. Evaluate keyboard access, mobile layouts, clear feedback and WCAG 2.2 AA criteria relevant to the interaction.

## Comparison

Compare A (current AI-assisted development), B (same plus reusable foundation) and C (B plus generator). Hold the skill, task difficulty, tool allowance and acceptance scenarios as constant as practical. Alternate comparable tasks to reduce order effects. Record unavoidable differences. Do not build three complete systems merely to run this pilot.

| Method | Accepted scope | Human hours including review and fixes | Elapsed | AI and hosting cost | Escaped errors | Evidence |
| --- | --- | --- | --- | --- | --- | --- |
| A | Unmeasured | — | — | — | — | — |
| B | Unmeasured | — | — | — | — | — |
| C | Unmeasured | — | — | — | — | — |

Compare C against B to isolate generator value. For positive net savings per repeat, break-even volume equals additional build and upkeep cost divided by net savings per repeat, rounded up. Use a common time horizon and unit, counting costs once. If savings are zero or negative there is no break-even under those assumptions.

Expand only if critical cases pass, data and custom work survive, and plausible reuse covers the incremental cost. Otherwise retain the simpler option and identify the specific unmet need. Record usability and client feedback separately from technical results.
