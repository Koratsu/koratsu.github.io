# Client Onboarding Automation

Independent project using sample data.

## Card

Turn a signed deal into an assigned client workspace, service-specific checklist and welcome draft, while keeping kickoff blocked until the team has the inputs it needs.

## Overview

A won deal often lands in the delivery team's inbox without the information they need to start. Fieldwork turns the CRM handoff into a client record, a folder structure, an internal briefing and seven checklist items with owners and deadlines. Consulting, marketing and software implementation each ask the client for different inputs. The operations lead can see what is missing, review the welcome draft and record evidence as it arrives. Replaying an event returns the existing project. The prototype uses 25 fictional accounts and local substitutes for the CRM, document workspace, project board and outbox.

## Case study

A consultancy closes a deal on Friday. The delivery team starts Monday by asking Sales who the client contact is, which scope was signed and whether anyone agreed to a kickoff date. A project manager sets up the folder and sends the welcome note. When a second person picks up the same email, the team can end up with two workspaces and a client who has already been asked for the same information twice.

Fieldwork starts with the closed-won event. It checks for the signed scope, client contact, service, delivery owner and kickoff date. The CRM deal key identifies replays. An account domain and service check also catches a second deal pointing to an active project. If the details are complete, the prototype writes a project, four workspace artifacts and seven checklist items. An interrupted workspace step leaves the event available for retry before those records are committed.

The checklist depends on the service sold. A consulting engagement needs a decision maker and baseline metrics. A marketing handoff asks for brand guidelines, analytics access and an approval contact. A software implementation needs an environment owner, an access inventory and a data export. A kickoff waits for internal preparation and review of the welcome draft. The project inspector shows the client input behind each dependency, so a delivery lead can see whom to follow up with.

The local tests covered 17 scenarios, including duplicate events, an unsigned agreement, missing evidence and an adapter interruption followed by replay. In the recorded walkthrough, a consulting deal created project ONB-026 with 12 records. The first kickoff attempt was blocked. Recording the missing baseline opened preparation while preserving the remaining review steps.

The comparison tracks nine manual actions across the handoff. The prototype automates five setup actions. A person still confirms the terms, approves the welcome draft, checks client evidence and handles preparation and kickoff. With illustrative inputs of 25 clients per month, 38 minutes of manual work, 16 minutes of routine review and 18 additional minutes on one in five exceptions, the workbook projects 7 hours and 40 minutes of staff capacity per month. A deployment could check that estimate against time from signed deal to ready kickoff, missing-input rates and staff time spent building each workspace.

## Technical note

The local workflow accepts a closed-won deal event and validates it against a service template. It checks the normalized deal key and, for unfinished projects, the account domain plus service. Seven work items store explicit prerequisite names and due dates relative to the kickoff date. The client input action updates the matching checklist and recalculates available work. The workspace, briefing, board and welcome draft are local records. Calendar deadlines use a controlled date and calendar-day offsets. A production rollout would map CRM account IDs to its workspace and task APIs, then reconcile partial downstream failures with durable idempotency and retries.

## Alternative titles

- From closed deal to delivery workspace
- A controlled handoff from sales to service delivery
- Client onboarding with checklist dependencies

## Professional profile

I built a working prototype for the handoff after a B2B deal closes. It takes a signed deal, creates a client workspace and service checklist, and protects kickoff from missing inputs. The demo includes a duplicate event, an incomplete client intake and a simulated workspace outage.

## Video captions

- Sales marks a signed consulting deal as won.
- The delivery workspace appears with seven assigned work items.
- Kickoff waits on the consulting baseline.
- Receipt of that baseline opens the preparation step.
- Replaying the deal preserves the original project.

## Image descriptions

| Asset | Caption | Alt text |
| --- | --- | --- |
| Cover | An assigned workspace for a new consulting client. | Fieldwork workspace composition with a signed deal, consulting checklist and missing baseline metrics. |
| Overview | Delivery leads can see who owns a project and which checklist items are complete. | Client projects with service, owner, checklist progress and onboarding status. |
| Main interaction | A closed-won deal creates the workspace and checklist. | New consulting record ONB-026 with details from the deal event. |
| Detail | The workspace includes the briefing and a welcome draft. | Onboarding documents listing workspace, delivery briefing, work items and welcome draft. |
| Workflow | A named dependency keeps kickoff behind internal preparation. | Checklist with assigned owners, due dates and blocked or completed tasks. |
| Exception | Replayed events return the existing project. | Intake log showing duplicate deal event and existing onboarding project. |
| Impact | Five actions move to automation while four stay with the team. | Manual and automated handoff models comparing nine operational actions. |
