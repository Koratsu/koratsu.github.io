# Desk operator guide

Fieldnote Desk answers questions about a fictional SaaS product using its local help articles.

## Submit and inspect a question

1. Open **Conversation** and activate **Ask a question**.
2. Enter “How do I invite a teammate?”
3. Open the reply to see the answer and source details. In **Knowledge**, open KB-01 to see its publication status and full text.

## Work a handoff

1. Submit “How long does guest link access last?”
2. Open **Human review** and inspect the handoff. The thread retains the two conflicting sources, KB-21 and KB-22.
3. Add a reviewer note with the **Complete review** action. The thread preserves that note after completion.

For account operations such as changing owners or issuing refunds, the external authentication and account systems would remain the authority in a real deployment.

## Manage an article

Use **Manage source status** with the source ID. An archived article no longer qualifies in retrieval. Publish an article again to return it to search. Existing reply records preserve their original text for review. Reset restores the original catalog and sample conversation history.

## Performance measures

- Coverage is the share of current conversation records that received an article-backed answer.
- Source accuracy checks whether the local test returned the article specified in its expected outcome.
- Handoff routing checks both the decision to request review and the named reason.
- The workbook uses editable assumptions for review time and the share of exceptions. Use production time samples to estimate staffing effects.
