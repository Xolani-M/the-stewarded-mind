# What we learned from the AQUA application

**Stones of Remembrance** · [Joshua 4:6–7](https://ebible.org/eng-web/JOS04.htm) · Remember what earlier work taught us. Developers can use these examples when deciding how screens should behave.


[Decisions](../03-decisions-wise-counsel.md) · [Source revision](https://github.com/aqua-lifestyle/aqua-lifestyle/tree/8412397615baa9b4f85b64460db47c333c695dcf)

Read-only inspection recorded during round 10. The revision may now require access. No source is vendored. No current runtime or complete repository audit is claimed.

| Frontend file | Responsibility |
| --- | --- |
| actions.tsx | Typed operations and payloads |
| context.tsx | State, initial values and available operations |
| reducer.tsx | Predictable state transitions |
| index.tsx | API calls, dispatch, provider composition and hooks |

[Products](https://github.com/aqua-lifestyle/aqua-lifestyle/tree/8412397615baa9b4f85b64460db47c333c695dcf/AqualLifeStyle/9.4.2/aqua-frontend/src/providers/Products) separates state and actions. Screen filters and layout preferences can remain local. Scope shared providers to their users and reset private state when tenant or user changes.

[Order Intents](https://github.com/aqua-lifestyle/aqua-lifestyle/blob/8412397615baa9b4f85b64460db47c333c695dcf/AqualLifeStyle/9.4.2/aqua-frontend/src/providers/OrderIntents/index.tsx#L47-L57) guards against stale list responses. [Scoped loader tests](https://github.com/aqua-lifestyle/aqua-lifestyle/blob/8412397615baa9b4f85b64460db47c333c695dcf/AqualLifeStyle/9.4.2/aqua-frontend/src/providers/scoped-loaders.test.tsx#L93-L130) describe this case. The inspected Products detail loader lacked an equivalent guard. A stale display is a hypothesis requiring reproduction. Tests were read, not executed.

For generated features use a typed status per operation and keep read identity separate from write identity. A lost write response requires reconciliation. Client state is never proof of entitlement.

## Lessons reported from delivery

Separate account, membership, payment evidence and placement. A sponsor and a placement parent may differ. Preserve historic evidence without fabricating a new transaction. Carry forward these distinctions as questions, not generic business rules.

AQUA retired the custom deployment route after repeated witness, configuration and authorisation friction. Prefer normal provider deployment, scoped changes, relevant recovery and a verified user journey. No AQUA production changes are part of this project.
