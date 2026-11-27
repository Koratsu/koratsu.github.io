# Support Inbox Triage & SLA Monitoring

Independent prototype using sample data.

## Card

A helpdesk prototype that routes incoming tickets, correlates outage reports and keeps first-response deadlines visible through a replayable clock and an auditable alert log.

## Overview

Switchyard receives support requests from email, chat, web forms and a status desk. It checks whether a report describes blocked work across multiple customers, sends it to the appropriate queue and calculates response and resolution deadlines. Critical incidents follow a 24-hour clock. Remaining priorities use weekday business hours. Ambiguous and sensitive tickets wait for a person to review them. An operator can move the demonstration clock forward to watch a warning or breach enter the alert log. The inbox retains ownership, policy and event history so the next operator can see how the ticket reached their queue.

## Case study

At 15:00 UTC, four customers report that an export has stopped. Their messages enter the same helpdesk as an invoice request and a question about dashboard settings. Someone must recognize the shared failure before the incident sits behind routine work. If the team treats every message marked urgent as an emergency, engineers spend more time checking escalations and may stop trusting the queue.

Switchyard starts with the information a duty lead would ask for. How widely does the problem affect customers? Is work blocked? Which service is involved? A report describing a confirmed production outage, a known component and blocked work across several customers receives priority P1 and goes to on-call engineering. A new report on the same active failure joins the existing incident while retaining its own ticket. Missing impact or an ambiguous description sends the case to the duty lead. Sensitive access reports have a restricted route.

First-reply and resolution clocks run independently. A P1 ticket has a 15-minute response target on an elapsed clock. A single customer's blocked sign-in opens a weekday timer. In the Friday test, a P2 report at 16:30 UTC had half an hour left in the business day. Its two-hour reply target landed on Monday at 10:30 UTC. The operator can reproduce that calculation in the test set and inspect the selected calendar on the ticket.

The demonstration starts with 100 synthetic requests. Advancing the clock five minutes puts a new P1 inside its warning window and records an alert. The alert log retains distinct notice and breach events once per ticket and timer. The operator can then record a simulated first reply, which stops that timer and leaves the resolution deadline in view. Local tests covered 23 expected outcomes, including repeated events, related incidents, missing intake fields and routing failure.

The business case depends on when the team needs a faster decision. With 1,200 monthly tickets, the workbook's middle assumptions produce an estimate of about 48 hours of triage capacity per month. A trial could review assignment errors and alert accuracy first, then measure minutes to ownership and the share of replies that meet target during regular shifts. Response times and labor costs would need measurement in that team's inbox.

## Technical notes

- A source event ID provides duplicate detection. The incoming channel and stable ticket ID stay with the subject, text and operational context.
- Priority uses explicit scope and urgency inputs with word matching for operational signals. Cross-customer blocked work and an outage signal are all required for the standard incident path.
- Two UTC calendars support round-the-clock P1 work and Monday through Friday hours from 09:00 to 17:00. The demo calendar excludes holidays and uses a fixed UTC schedule.
- Correlation uses an unresolved incident on the same component within four hours. A delivery failure routes to the local duty lead queue. An operator records replies, owner changes and resolution in the audit history.
- Alerts are local records. They use stable ticket, deadline type and state keys. Response and resolution timestamps remain independent and closed timers retain their measured status.

## Alternative titles

- Switchyard | Support Triage and SLA Control
- Route Support Tickets Before Deadlines Slip

## Social summary

I built Switchyard to demonstrate how a support team can route urgent incidents alongside ordinary requests. The local system assigns owners, tracks reply and resolution targets, logs warning and breach events and links related reports. A replayable clock makes the same scenario reproducible, from an outage report to an acknowledged ticket.

## On-screen copy

- Routine requests and outages land in the same queue.
- Confirmed impact routes the incident to on-call.
- Advance the clock into the warning window.
- Ask for context when urgency or scope is unclear.
- Record the reply and keep the resolution timer visible.

## Gallery captions and alt text

| Asset | Caption | Alt text |
| --- | --- | --- |
| Cover | One inbox for different levels of urgency | Switchyard layout combining a critical incident, first-reply deadline and owner queue. |
| Overview | Priorities, categories and owners in view | Support inbox with tickets, priority, assigned team and reply status. |
| Interaction | Route a verified incident | Critical queue entry for a confirmed outage assigned to on-call engineering. |
| Detail | Review deadline and decision history | Incident inspection panel showing the reason for P1 and both SLA targets. |
| Flow | Classify, route and watch deadlines | Workflow from ticket intake to priority, owner assignment, SLA alerts and resolution. |
| Exception | Inspect an uncertain report | Ticket in the duty lead queue with missing impact and urgency context. |
| Impact | Estimate time spent on triage | Model comparing manual handling with review and exception minutes. |
