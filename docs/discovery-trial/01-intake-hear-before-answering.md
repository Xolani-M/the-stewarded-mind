# Review the client records after preparing the first questions

**Hear Before Answering** · [Proverbs 18:13](https://ebible.org/eng-web/PRO18.htm) · Check the evidence before drawing conclusions. This is the second handout for the business analyst (BA).


**Fictional training exercise.** All facts and records are synthetic. Use this file with your earlier opportunity brief for the evidence review. No live systems or outbound messages. The proposed meeting lasts 15 minutes. Assume 45 minutes of desk preparation for a demonstration plan. No coding.

## S1 · Commercial director's email, 14 December 2026

“We need a complete logistics system. We lose time chasing delivery paperwork and customers call to ask where their goods are. Our operations manager, dispatch lead and finance lead will attend. Show how a load gets allocated, how a driver proves delivery, how dispatch handles a shortage, how finance knows what is billable and what a customer sees. We would love a live map. Our weekly slides still say we run two warehouses.”

## S2 · Operations manual, approved 2022, page 8

“Use company vehicles for all domestic movements. One driver is assigned to each trip. A signed delivery note closes the order. All closed orders are sent to finance for invoicing.” There is no visible revision history. Appendix C on shortages is missing.

## S3 · Dispatch export, snapshot 15 December 2026

Quantities are pallets. Each line is a delivery attempt. No customer price information is provided. A blank accepted quantity means unreported.

| Row | Order | Trip | Carrier | Ordered | Loaded | Accepted | Signed | Status |
| --- | --- | --- | --- | ---: | ---: | ---: | --- | --- |
| 1 | O41 | T8 | Own truck V1 | 12 | 12 | 10 | Yes | Closed |
| 2 | O42 | T8 | Own truck V1 | 4 | 4 | 4 | Yes | Closed |
| 3 | O43 | T9 | Partner P2 | 6 | 6 | | No | In transit |

## S4 · Driver note for O41, 15 December

“The receiver signed for the ten good pallets. I brought two damaged pallets back. The app showed closed. I called dispatch.”

## S5 · Finance interview, 16 December

“We usually hold shortages until someone clears them. I think the owner wants to invoice the ten immediately. We use an accounting package. I do not know whether it has an API.”

## S6 · Dispatch lead, 16 December

“We book overflow trips with partners. We also deliver from clients' depots. Last month we sent a replacement on a second trip. Our phones sometimes lose signal.”

## Assignment

Prepare one page for the BA. Show the buyer's objective, a proposed capability map with scope boundaries, the smallest domain model, source-linked issues, up to three opening questions and a timed demonstration. Describe which requested capabilities would be working, simulated, illustrated or omitted. Use industry evidence to challenge gaps. Identify additional unresolved decisions without turning them into a questionnaire.

Freeze your first answer before the facilitator gives you the feedback. Then record only the changes required, including affected tests, remaining unknowns and what the BA should show again.
