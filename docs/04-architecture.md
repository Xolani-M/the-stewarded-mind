# 04 · Provisional architecture

[Home](../README.md) · [Application model](05-blueprint.md)

## Before engineering

Use one project record for the opportunity, sources, claims, decisions and demo coverage. Prepare, discover, demonstrate and revise are activities within the workspace. Use the manual trial to decide which repetitive steps deserve automation. No new service or framework is implied.

## Three boundaries

1. **Engineering workspace.** A human and AI interpret the brief, retrieve relevant decisions and examine changes. Keep one client context at a time. AI may propose operations within the authorised task.
2. **Isolated builder.** C# coordinates templates, contract generation and tests with synthetic data. Show file differences before applying changes. Run with no production authority.
3. **Client application.** Next.js and TypeScript present the user experience. C# enforces business behaviour. EF Core persists to PostgreSQL. A client application must run independently of the builder.

## Client request path

A Next.js screen sends a typed request to an explicit API operation. ASP.NET Core verifies identity, permission, client scope, resource and state. The operation applies domain rules. Persist the decision and mandatory history atomically. Acknowledge success only when confirmed. Reconcile uncertain writes by operation identity. For reliable external effects consider an outbox and duplicate handling if the actual integration requires them.

Keep related changes together by business feature. Isolate complex domain logic from infrastructure. Use established identity mechanisms. Avoid a generic repository per table, blanket microservices, additional state libraries and unrestricted dynamic endpoints.

## Generation boundaries

| Kind | Update rule |
| --- | --- |
| Project scaffold | Generate once and let the project own it |
| Generated API types | Rebuild from the reviewed OpenAPI contract and compare differences |
| Custom C# policies and Next.js experiences | Change deliberately. Never silently replace |
| Shared components | Version and upgrade applications explicitly |
| Database migrations | Preserve applied history. Review renames, backfills, constraints and old-client compatibility |

Use appropriate frontend state patterns from [AQUA](sources/aqua.md). Choose accessible controls, consistent spacing, responsive layouts and specific loading, empty, error and recovery states. Where a workflow needs human approval next week, persist state and deadlines. A browser session or sleeping host cannot guarantee delivery.

## Environments

Start locally. GitHub CI, Vercel and Render are the preferred native route if hosting is needed and plans permit it. Protect production configuration from previews, verify database privileges, cache personalised responses privately and test each recovery boundary. A frontend rollback does not restore the database. No new executor, hosting or provisioning is required to review this design.
