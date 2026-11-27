# Signal Desk intake playbook

Synthetic operating policy for a small B2B automation studio.

## Route the request

Record the work address, company, team size and industry. Ask why the buyer contacted the studio, when the work needs to start and what annual budget is available. Budget can be zero if the buyer confirms it. A missing budget requires a follow-up question.

| Route | Condition | First action |
| --- | --- | --- |
| Priority | Fit of at least 75 and intent of at least 65 | Account executive opens the record and responds within one business hour. |
| Follow-up | Fit of at least 55 and one priority cutoff unmet | Sales Development reviews timing and proposes an appropriate next touch. |
| Needs information | Incomplete data, invalid work address or a company conflict | Sales Operations confirms the missing or conflicting value before resubmission. |
| Outside profile | Fit below 55 after validation | Inbound archive records the decision for future analysis. |
| Integration pending | Local CRM write interrupted | Retry the saved submission from the exception queue. |

## How fit is scored

Forty points for a B2B SaaS or IT-services company, 25 for professional services or logistics, 10 for retail, and zero for consumer services or nonprofit. Teams of 21 to 200 get 35 points. Teams of 6 to 20 get 25, teams of 201 to 500 get 20, and smaller or larger teams get five. A request for a service the study offers earns 25 points. General workflow advice earns 10. Consumer software earns zero.

## How intent is scored

A demo or quote request earns 35 points. A product question earns 20. Research earns five. Annual budgets of at least USD 12,000 earn 25 points, budgets from USD 5,000 to below USD 12,000 earn 15, and known smaller budgets earn five. Timeline of 30 days or less earns 25 points, 31 to 90 days earns 15, and longer earns five. Declared decision makers earn 15 points, evaluators earn eight, and undeclared buying roles earn zero.

## Example sales alert

Tandem Ledger requested a demo for Sales Operations automation. Review the current intake note, then offer an introductory call within one business hour. Fit 100 of 100. Intent 100 of 100. The local sales notification records the source form and target CRM contact.
