# Knowledge-Based Customer Support Assistant

Independent prototype using sample data.

## Card

A documentation-backed support desk for recurring SaaS questions, with visible article references and a human queue for account changes, ambiguous requests and conflicting policies.

## Overview

Fieldnote is a fictional SaaS for coordinating reviews and approvals. Its support desk answers repeat questions like where to find invoices or how to invite a reviewer by retrieving a passage from a published help article. Each reply carries a source ID the operator can inspect. If the user asks for an account action, if the knowledge base lacks the answer, or if two guides disagree, the desk records a handoff with the original question and the reason for review. The local prototype uses lexical search and article excerpts. Its test set measures citation selection and routing against preset expectations.

## Case study

On billing mornings, a small software support team might answer the same invoice question several times. The answer is usually brief. The work is finding the current guide, checking who can download an invoice, then adapting the wording to the conversation. A new teammate might pull an older policy from a search result. Guests can end up with different answers to the same question.

I built Fieldnote Desk around one question an operator should be able to answer quickly. Where did this reply come from? The fictional product lets teams share project reviews with outside contributors. Its 22 guides cover product setup, billing, workspace permissions, troubleshooting and account actions. An operator can inspect every published source in the Knowledge view or archive a source that should no longer be searched.

When someone asks how to invite a teammate, the desk returns the invitation steps from the approved guide and attaches its ID. The published article explains which roles can send an invitation and when its link expires. The system keeps the original question with the result so the operator can check how it interpreted the request.

Plenty of requests require a person. An unfamiliar product integration goes into the review queue. A refund request needs an account check. Two active guides offer different guest-link expiry periods, so the desk includes both passages in the handoff and leaves the decision to a support specialist. A reviewer can record the outcome in the thread. Article responses come directly from the help content through local text search. That makes the behavior easy to reproduce and puts a limit on which paraphrases it can understand.

In the local run, 60 questions with a documented answer returned the expected source. All 20 cases designed for handoff entered human review with the expected reason. Five additional actions checked input validation, repeated requests and operator controls. These results describe a curated test set for a fictional product.

A support team evaluating a similar system could measure how long agents spend answering repeat questions, then compare that baseline with time spent checking suggested replies and reviewing exceptions. The accompanying workbook estimates roughly 25 hours of monthly agent capacity at 750 questions under its middle assumptions. An actual trial would measure those inputs, audit answers for unsupported policy claims and track repeat contact alongside response time.

## Technical notes

- Ask and review actions use the same local conversation state. A source status change increments the knowledge revision, so a repeated question can be evaluated again when the source set changes.
- Search scores title and body overlap and weights complete phrases. A qualifying source must exceed the threshold or match a phrase. Same-topic conflicting records and multi-intent questions trigger review. Account actions are intercepted before any article can imply authority.
- A source ID identifies the article selected for a reply. Handoff records retain candidate passages, the named reason and the reviewer note when completed.
- Fieldnote uses no external model. A future language-model integration could rank authorized passages with hybrid retrieval, request structured responses with source IDs and retain the current handoff rules. It would require evaluation of faithful citations, missing facts and permission boundaries on live content.

## Alternative titles

- Fieldnote Desk | Cited Answers and Human Review
- Support Answers with a Source Trail

## Social summary

I built a local support desk for a fictional SaaS. Its 22 help articles answer recurring questions and give reviewers a source to open. When the docs disagree or an account action requires authorization, the request goes to a human queue with context. I evaluated the boundaries against 80 scripted questions and five operator and validation cases.

## On-screen copy

- A recurring question costs the team another search.
- Return the approved answer with its source ID.
- Open the original article before sharing the reply.
- A missing or conflicting answer goes to review.
- Track review effort with editable assumptions.

## Gallery captions and alt text

| Asset | Caption | Alt text |
| --- | --- | --- |
| Cover | Product support with a source trail | Fieldnote Desk composition showing an answered question, its source ID and a separate review path. |
| Overview | Conversation and decision in one view | List of customer questions with their outcomes and source IDs. |
| Interaction | Ask about inviting a teammate | Fieldnote answer with approved invitation steps from article KB-01. |
| Detail | Inspect the original guide | Published help article for invitations, including access roles and link expiry. |
| Flow | Find a source or route the question | Workflow connecting incoming questions to local search, evidence checks and human review. |
| Exception | Route conflicting guidance | Human review entry with two help articles about guest-link expiry. |
| Impact | Estimate review and lookup effort | Scenario model comparing manual lookup time, review time and exception rates. |
