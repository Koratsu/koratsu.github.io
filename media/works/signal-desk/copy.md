# Lead Routing & Qualification System

Independent project using synthetic data.

## Portfolio card

Route inbound leads by fit and buying intent, update the CRM, and alert sales when a qualified prospect is ready for a conversation.

## Project summary

A B2B automation studio receives demo requests, quotes and general inquiries through one form. Sales needs to know which prospects are ready for a call and which need more information. Signal Desk gives each usable submission separate scores for customer fit and buying intent. It then creates or updates a local CRM contact and alerts the account team when the contact enters the priority queue. Repeated addresses match the existing contact, and inconsistent submissions go to Sales Operations. The reset scenario contains 78 synthetic submissions and 67 distinct CRM contacts.

## Case study

On a busy day at a B2B automation studio, a demo request arrives in the same inbox as a pricing question and a message from someone researching vendors. A salesperson opens each message, checks the company, searches for a matching CRM contact and decides whether to make a call. If the prospect submits the form again, a second rep may do the same work. The team needs a way to assign the inquiry while the buyer is still expecting a response.

Signal Desk starts with a form that captures the work address, company size, industry, buying role and annual budget. It also asks what process the buyer wants to improve and when they expect to act. The workflow scores alignment with the studio's services separately from evidence of readiness. A high-fit research inquiry can wait in follow-up. A company with fit of at least 75 and intent of at least 65 goes to the account team. Sales Operations gets submissions with missing or inconsistent data, along with a note about what to confirm.

The demo follows Tandem Ledger, a software company whose reps copy website forms into the CRM by hand. Its manager requests a demo, provides a budget and plans to start within 30 days. The workflow records the contact, routes it to the priority queue and writes a local alert. When the same address comes back in uppercase with surrounding spaces, it resolves to the existing contact. A budget revision updates the CRM record, and the original alert remains the only notification for that priority assignment.

The reset run processed 78 sample submissions. It produced 67 CRM contacts, held eight submissions for more information and left one interrupted CRM write available for retry. Three submissions matched an existing address. The expected result matched the observed route on all six qualification fixtures, including both sides of the minimum budget for reaching the priority cutoff. The other cases cover validation, duplicate prevention and retry behavior.

The workbook's middle scenario assumes 360 forms a month, five minutes of manual triage, 1.1 minutes of routine review and four additional minutes for the 16% that need exception handling. That works out to about 19.6 hours of monthly capacity. The workbook values that time at the loaded labor rate and lists the operating and maintenance costs separately. A pilot could log time from form receipt to first seller action, compare median and 90th percentile response times against a baseline, and track follow-up coverage and exception volumes by route.

## Technical notes

The JavaScript rules engine normalizes work email addresses, validates form properties and computes two independent scorecards. The local CRM keys contacts on normalized work email and tracks the latest committed submission. A conflicting company on an existing address stays on hold. A simulated write failure preserves the scored event for retry. If the contact changes before retry, the engine asks Sales Operations to review the latest CRM version. The interface and workflow adapter use the same local actions and stored state.

The workflow uses deterministic scores. A production team could validate thresholds with sales, sync to its CRM API and add an owner-specific response timer. Any proposed language model would assist with free-text summarization. It would leave the qualification rules and missing-value handling visible to the operator.

## Alternative titles

- Inbound Lead Qualification and Routing
- Signal Desk for B2B Sales Operations
- From Demo Request to Qualified CRM Contact

## Social copy

I built a local B2B sales operations prototype that follows inbound leads from form to CRM. It records customer fit and buying intent separately, routes qualified contacts to a sales queue and flags incomplete submissions for review. The demo includes two contacts that straddle a budget cutoff and a repeated request that updates the existing CRM contact. The workbook uses editable assumptions to estimate triage capacity.

## Gallery and accessibility

| Asset | Caption | Alt text |
| --- | --- | --- |
| Cover | Sales can see which buyers need a call and why they reached the queue. | Signal Desk with a priority sales card, two qualification scores and a CRM routing summary. |
| Overview | See submitted forms, unique CRM contacts and duplicate matches together. | Lead intake dashboard with four metrics and a table of recent form submissions. |
| Interaction | Tandem Ledger crosses both priority thresholds after a demo request. | Tandem Ledger among priority leads with its fit and intent values shown separately. |
| Detail | The inspector connects each score to the buyer's form answers. | Contact inspector with the seven scoring contributions for one qualified opportunity. |
| Workflow | Form validation and CRM routing share one audit trail. | Workflow showing validation followed by scoring, CRM upsert and a sales alert or exception. |
| Exception | The repeated work address matches the existing CRM contact. | Intake record showing a normalized address and one unchanged CRM contact. |
| Impact | Model triage capacity using volume, review time and exception effort. | Impact visualization with estimated monthly triage capacity and the assumptions used to calculate it. |

## Video overlays

- A demo request enters the intake log
- The scorecard sends Tandem Ledger to sales
- A repeated form finds the existing contact
- An incomplete request stays in review
