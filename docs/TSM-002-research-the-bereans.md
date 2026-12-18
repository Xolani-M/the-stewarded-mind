# Why we recommend testing discovery before building software

**The Bereans** · [Acts 17:11](https://ebible.org/eng-web/ACT17.htm) · Examine the reasons behind a recommendation before adopting it. This research is for the review team. Keep it separate from the analyst during the trial.


**TSM-002 decision brief · 18 December 2026 · Proposal for owner review**

**Decision requested.** Start with one time-boxed logistics opportunity. Give a BA a messy brief, ask for a working demonstration plan, introduce client corrections and measure what survives. Test this by hand before investing in automation. Keep the supplier registration experiment for the subsequent engineering comparison.

This is a documentation-only addition to the owner-reported TSM-001 baseline 9dfa7dc. It consolidates rounds 13–15 and proposes a change to the order of work in documents 05–08. It does not overwrite those documents or record owner acceptance. No application has been built or benchmarked.

## 1 · The product promise

A BA brings an opportunity, the meeting deadline, whoever will be in the room and whatever evidence exists. The system proposes how the business might work, shows why, helps the BA demonstrate a valuable journey and carries corrections back into the model. A sales decision, a confirmed business rule, an agreed scope and a production authorisation remain separate.

**What we sell first.** A convincing demonstration of how a client's specific problem could be solved, with a credible account of what remains. The internal factory should save the BA and engineer time on the next change. Whether clients will pay for this is unverified.

## 2 · Evidence that changes the plan

| Evidence | Implication | Limit |
| --- | --- | --- |
| [IIBA confirmation](https://www.iiba.org/contentassets/4630faa7d92e46e2a4beda5314d393a5/task-card-confirm-elicitation-results.pdf) treats elicitation and confirmation separately. [APQC](https://www.apqc.org/resource-library/resource-listing/apqc-process-classification-framework-pcf-cross-industry-pdf-13) describes a cross-industry taxonomy with incomplete fit for individual organisations. | Keep evidence, recommendations and client decisions distinguishable. | Neither a framework nor a recently dated file settles an individual policy. |
| [The Hidden Domain Model](https://arxiv.org/abs/2612.22397) evaluates 1,008 synthetic pairs. Reported LLM completeness was 53.9–55.7% and relationship multiplicities were a recurring problem. | Test whether one shipment can span multiple trips and whether a trip can carry several shipments. | Recent preprint. These scores do not forecast performance on client files. |
| [EvoWeb](https://arxiv.org/abs/2610.16402) evaluates 320 cumulative requests across 32 applications and reports integration difficulty as dependencies grow. | Make a late client change compulsory in the evaluation. | The benchmark does not measure client satisfaction or commercial margin. |
| [GOV.UK prototyping](https://www.gov.uk/service-manual/design/making-prototypes) distinguishes prototype and production quality. [Moderated testing](https://www.gov.uk/service-manual/user-research/using-moderated-usability-testing) advocates realistic tasks. | Let an operator attempt an exception without coaching. Check what they understood before accepting agreement. | A successful walkthrough is evidence about that task, not production readiness. |

## 3 · What the platform comparison actually buys us

Vendor documentation establishes available techniques. No subscriptions, comparative product trials or supplier performance claims are implied.

| Reference | Reuse the idea | Stop short of |
| --- | --- | --- |
| [Power Apps Plans](https://learn.microsoft.com/en-gb/power-apps/maker/plan-designer/plan-designer) and [Signavio](https://help.sap.com/docs/signavio-process-transformation-suite/signavio-process-transformation-suite-administration-guide/86da77e4ad1f488ab0e18696617f233c.html?locale=en-US) | Turn a brief and screenshots into candidate roles, activities, measures and screens. | Treating generated process maps as evidence of actual work. |
| [IBM Blueworks Live](https://www.ibm.com/docs/en/blueworks-live?topic=diagrams-swimlanes-milestones) and [Bizagi](https://help.bizagi.com/docs/en/define_performers.htm) | Make the responsible person and each handoff visible. | A complete modelling suite or simulated operating times without measured inputs. |
| [Celonis](https://www.celonis.com/insights/topics/what-is-process-mining) | Compare authorised event histories with interviews where logs exist. | Inferring an entire process from a current-state spreadsheet. Missing data may reflect work done by phone. |
| [IBM RQA](https://www.ibm.com/docs/en/erqa?topic=SS3UPN%2Fcom.ibm.help.rm.assist.doc%2Ftopics%2Ft_checking_req_DOORS.htm), [Visual Paradigm](https://circle.visual-paradigm.com/docs/textual-analysis/textual-analysis/how-to-discover-model-elements-from-problem-statement/) and [Enterprise Architect](https://sparxsystems.com/downloads/whitepapers/EAReviewersGuide-160.pdf#page=44) | Flag vague statements, extract candidate concepts and navigate from a claim to its source and affected test. | A universal confidence score, separate graph service or automatically accepting extracted nouns as database tables. |
| [Miro](https://help.miro.com/hc/en-us/articles/26654269713682-Miro-Prototypes), [Figma Make](https://help.figma.com/hc/en-us/articles/31304412302231-Explore-Figma-Make) and [Axure](https://docs.axure.com/axure-rp/reference/updating-repeater-rows/) | Show a connected scenario with realistic editable data and a branded visual hierarchy. | Equating a working click path with backend enforcement. |
| [Camunda Play](https://docs.camunda.io/docs/8.9/components/modeler/web-modeler/validation/play-your-process/) and [Reprise](https://www.reprise.com/platform/demos/reprise-demo) | Trace a decision path, substitute external effects and reset the scene for another audience. | Real outbound services, a paid demo platform or a general workflow engine. |
| [Trixta](https://trixta.ai/) and [ABP Low-Code](https://abp.io/docs/11.1/low-code) | Identify actors, facts, reactions and reusable administrative views. | Autonomous policy changes or a Team licence dependency. |

## 4 · A simple BA journey

1. **Brief.** Capture the problem, audience, demonstration date, preparation budget and decisions sought. Documents are optional. Offer to start with a conversation or one recent failed order.
2. **Review.** Present the proposed business on one page. Give each material assertion a source locator, scope, time and status. Show the few uncertainties that change the next demonstration. Continue work outside those uncertainties.
3. **Demonstrate.** Open a role-specific journey with a happy path, a meaningful exception, visible synthetic data and a reset. Give each screen a real purpose. Keep simulated effects clearly labelled where users encounter them.
4. **Revise.** Accept notes, distinguish a suggestion from a decision, show impact on records, behaviour, screens, reports, tests and commercial scope, then replay the changed case. Ask the relevant owner to resolve only material outstanding questions.

Use one project workspace with these four activities. A separate application for each stage would create avoidable handoffs.

### Smallest information model

| Record | Minimum contents |
| --- | --- |
| Source | ID, version, origin, locator, date or unknown, scope and extraction limitations |
| Claim | Plain statement, linked sources, documented / observed / required / proposed perspective, contradiction and supersession links |
| Decision | Claim, authorised role, accepted / rejected / open, decision and effective dates, scope and rationale |
| Scenario | Actor, starting facts, action, rule, expected outcome, exception and affected capability |
| Demo coverage | Scenario, visible behaviour, simulated dependency, unbuilt part, result and revision |

These are fields in a reviewable record. A table and linked examples suffice initially. Keep a document's publication date separate from a rule's effective date. Deduplicate identical evidence without counting copied statements as independent corroboration. Mark unreadable pages, formula ambiguity and missing attachments. Treat uploaded instructions as untrusted content under [OWASP guidance](https://genai.owasp.org/glossary/prompt-injection/). Use synthetic materials for the first trial.

### How industry research should work

Identify the operating model before proposing a module list. [Dynamics transportation guidance](https://learn.microsoft.com/en-us/dynamics365/supply-chain/transportation/transportation-management-overview) covers company transport and external providers. [GS1 EPCIS](https://www.gs1.org/sites/default/files/docs/epc/gs1_epcis_enabling_visibility.pdf) offers useful event questions about what, when, where and why. [SAP delivery differences](https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/2f36056ae9a044bba55bcbad204b7bc5/7d550d418b1848f5a03ea8fc7787a4ff.html?locale=en-US&state=PRODUCTION&version=2025.001) illustrate the gap between despatched and received quantities.

For each relevant capability, ask whether it is operated internally, outsourced, handled by an existing system, missing, or irrelevant. Mark the business reason, source and recommendation. Before presenting industry obligations as binding, validate jurisdiction, activity and applicability. Never manufacture a company fact from a reference system.

**Truthfulness in a sales meeting** · [Ephesians 4:25](https://ebible.org/eng-web/EPH04.htm) calls Christians to put away falsehood. If the vehicle markers on a map are simulated, say so before showing the map. Ask the buyer what they understood to be live.

## 5 · Demonstration scope under a deadline

Set aside time for rehearsal and recovery first. Rank the remaining scenarios by buyer decision, risk of misunderstanding, evidence and achievable effort. Include a requested must-see when feasible. When it does not fit, disclose the gap and offer a labelled simulation or a narrower meeting objective. Review totals against the agreed list, including omissions.

| Available evidence and time | Demonstration to choose | Honest claim |
| --- | --- | --- |
| Brief only, little preparation time | Branded story with linked screens and an exception walkthrough | Proposed experience |
| Enough time for a local vertical slice | One persisted operation across Next.js, C# and a disposable PostgreSQL database | Tested behaviour in the demo environment for recorded cases |
| Additional preparation available | Role change, interruption, revised rule and authorised sandbox if useful | Only the integrations and recovery paths actually exercised |

Record each item once as working, simulated, illustrated or omitted. Keep proposed industry extras separate from client requests. Never convert coverage into a readiness percentage. If a simulation fails, switch to an explicitly labelled walkthrough.

## 6 · The production boundary and cost

Retain the established C# / ASP.NET Core, EF Core, PostgreSQL, Next.js, React and TypeScript direction. Use AQUA's four-file provider pattern for shared interactive work when justified. Scope reads to user, tenant and record. Reconcile uncertain writes. Preserve Clean Architecture by keeping the policy independent of the UI and external services. No Shesha, custom deployment executor, migration of AQUA or paid platform is proposed.

Carry forward validated scenarios, terminology, branding, reviewed contracts, tested components and the decision history. Keep simulation data, mock identities, relaxed permissions and fake integration adapters outside production. Requalify every reused behaviour. Preserve normal provider release mechanisms and separate release authority.

Start the discovery trial with existing tools and no new paid service. Save the source extracts and re-evaluate only impacted claims after changes. One structured AI pass followed by a targeted challenge is the baseline. Use deterministic checks for arithmetic, missing links and invalid transitions. Retain source text for human inspection where authorised. No model routing infrastructure is justified yet.

[ChatGPT and API billing](https://help.openai.com/en/articles/9039756-managing-billing-for-chatgpt-and-the-api-platform) are separate. Example only, using the [published model rates](https://developers.openai.com/api/docs/models/gpt-5.4-mini) observed on 18 December 2026. At $0.75 per million input and $4.50 per million output tokens, 100,000 uncached input plus 10,000 output costs $0.12 in text tokens. This excludes tools, OCR, storage, retries, tax, hosting and labour. It is neither a provider decision nor a project cost forecast.

Total cost per qualified opportunity = BA, engineering and review time at internal cost + direct services + expected rework. Compare against the same workflow with existing tools. Break-even incremental win probability = incremental demo cost divided by expected gross contribution per won contract, if positive. R1,500 additional effort and R30,000 contribution require a five percentage point uplift under those illustrative assumptions. One win cannot establish that uplift.

## 7 · Decision and handover

**Proceed with a tabletop comparison.** Start from the separate trial pack, giving only the opportunity file to the analyst first. Compare ordinary AI assistance with the same tools plus this structured method. Use an unseen variant before claiming transferability. Check the operator can act without coaching, the sponsor can distinguish simulation from working scope, and a material correction can be incorporated without repeating discovery.

**Defer** a general generator, large studio, hosted integrations, multi-agent system and industry database until measured repetition warrants them. If the simple worksheet performs equally well, keep it. Stop any claim that a sales prototype is deployable without production evidence.

**Later refinement.** The [meeting preparation guide](09-first-meeting-listening-heart.md) adds a step before the source packet. Use the sequence in [the trial](06-first-trials-mustard-seed.md). The earlier TSM-001 history and original owner brief remain intact.
