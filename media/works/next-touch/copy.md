# Sales Follow-up & Pipeline Recovery

Independent project using synthetic data.

## Portfolio card

Find neglected sales opportunities, draft a stage-specific next step for human review, and respect outreach restrictions before adding anything to the simulated outbox.

## Project summary

Next Touch scans an existing B2B pipeline for deals with overdue actions or an activity gap. It checks whether the contact is eligible for outreach, what the team agreed to do next and when the latest sales activity took place. Eligible deals receive a draft that draws on the company, service and discussion recorded on the opportunity. Sales staff can edit, approve or decline it. Approval records a local outbox item and gives the owner a dated next action. The baseline scan creates 32 drafts across 90 synthetic deals.

## Case study

Harbor & Finch asked a consulting team how to coordinate inbound work across two service groups. The seller held a discovery call and sent a USD 26,400 proposal. Five days later, the pipeline still said "Proposal sent," and the opportunity had no next action. A manager could find the gap by reading the activity history. Doing that for every deal before the sales meeting takes time, especially when some contacts have already agreed to a future date or asked the team to stop reaching out.

Next Touch checks each deal against its sales stage and activity dates. An uncontacted inbound request becomes due after one day. A proposal can wait five days, and a discovery meeting gets a shorter window so the scope stays fresh. An agreed future date takes precedence over the default cadence. If an expected close date is at least three weeks past, the owner gets an internal review item to check whether the opportunity still belongs in the pipeline.

When the demo scan reaches Harbor & Finch, it drafts a short follow-up about the proposal and includes the original discussion about intake. The sales owner sees the reason it appeared and can revise or decline the message. Approval creates an entry in the simulated outbox and gives the owner another date to check in. Morrow Supply has an older proposal and an unsubscribe on record. The scan records the restriction and leaves the draft queue empty for that deal.

On the reset scenario's reference date, the tool scanned 90 opportunities spread across seven stages. It queued 32 drafts, routed 11 opportunities for internal review and suppressed 32, including closed deals. The draft-eligible opportunities had USD 724,540 in estimated pipeline value. That figure describes the opportunities surfaced during the scan. The demonstration tracks drafts and activity changes in a local system with synthetic buyers. In targeted tests, a repeat scan produced no duplicate draft, an unsubscribe after drafting blocked approval and an approved proposal retained its follow-up date.

A possible pilot would measure the share of open deals with a current next action, the share of overdue actions addressed within the team's target and the time sales spends reading histories and drafting follow-ups. The middle workbook scenario estimates 13 hours of administrative capacity a month across 520 checks after routine reviews and exception work. Future revenue reporting would come from a CRM comparison of eventual outcomes for eligible deals with and without the intervention.

## Technical notes

The local engine uses a controlled UTC date and stage-specific intervals in calendar days. Each queued item is tied to an opportunity and to the revision present at scan time. A new interaction or permission change invalidates the older draft before approval. The owner can edit the subject and body before the simulated outbox write. Message content comes from templates with stored deal context. The project uses no email provider.

A production adapter could read activity and current permissions from a CRM, then record queue items through its task API. Delivering real messages would require a distinct approved sending integration, current recipient eligibility and delivery audit records.

## Alternative titles

- Next Touch for Stalled Sales Opportunities
- Follow-up Review for B2B Deal Pipelines
- Recovering Missed Actions in Sales Pipeline Operations

## Social copy

I built a pipeline prototype to catch open deals without a next step. It scans a seven-stage CRM, checks the last interaction and contact policy, and prepares a context-specific draft for a sales owner. In the demo, one neglected proposal reaches the approval queue while an opted-out contact stays suppressed. The workbook separates pipeline value from administrative capacity estimates.

## Gallery and accessibility

| Asset | Caption | Alt text |
| --- | --- | --- |
| Cover | See which opportunities are waiting and whether a rep can act on them. | Next Touch cover with stage and next-action columns, pipeline value and review counts. |
| Overview | Sales can review seven stages and see how many open deals have dated actions. | Sample opportunities with their stages, values, owners and next action dates. |
| Interaction | Five days of inactivity brings the Harbor & Finch proposal into review. | Follow-up queue with the Harbor & Finch proposal and a needs-approval status. |
| Detail | The reason and suggested next action sit next to the draft. | Draft inspector with the opportunity's timing rule, suggested action and email copy. |
| Workflow | Permission and timing checks precede draft creation. | Flow diagram from pipeline scan through suppression and owner review to a local outbox. |
| Exception | An unsubscribe keeps Morrow Supply out of the draft queue. | Suppressed-deals view with an unsubscribe reason on an overdue proposal. |
| Impact | The projection tracks review capacity separately from opportunity value. | Estimated monthly follow-up capacity with volume, manual handling time, review time and exception rate. |

## Video overlays

- One proposal has waited five days
- Read the draft beside its deal context
- An unsubscribe prevents a new draft
- Approval records the next action
