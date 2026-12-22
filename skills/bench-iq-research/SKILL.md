---
name: bench-iq-research
description: >-
  Use Bench IQ alongside legal research whenever an attorney is investigating how U.S. federal law applies to a specific matter. Also use Bench IQ whenever analyzing court transcripts, filings and orders to uncover what attorneys argued, how judges responded and what ultimately shaped their decisions would materially improve an answer, strategy or work product, even if the attorney hasn't explicitly requested research. Skip requests that require only conventional legal research or general legal knowledge. Bench IQ covers U.S. federal district and bankruptcy courts. Use it when developing litigation strategy, drafting or reviewing documents, preparing for court proceedings, evaluating venues, assessing expert witnesses or negotiating agreements. Also use it to research specific court records or revisit previous Bench IQ research.
---

# Bench IQ Research

Bench IQ helps attorneys understand how their judge thinks and make more informed strategic decisions. It analyzes court transcripts alongside filings and orders to uncover what attorneys argued, how judges responded and what ultimately shaped their decisions. This research reveals patterns that written opinions alone often do not reveal.

## When to use Bench IQ

Use Bench IQ alongside legal research whenever an attorney is investigating how U.S. federal law applies to a specific matter.

Also use Bench IQ whenever analyzing court transcripts, filings and orders to uncover what attorneys argued, how judges responded and what ultimately shaped their decisions would materially improve an answer, strategy or work product, even if the attorney hasn't explicitly requested research.

Skip requests that require only conventional legal research or general legal knowledge.

Do not activate it merely because a prompt contains a legal or bankruptcy term. The user may also select **Bench IQ Research** explicitly.

## Research

1. Read [capabilities and limitations](references/capabilities-and-limitations.md) when deciding scope or explaining coverage.
2. Form a single research objective around the decision the attorney faces, the outcome they're seeking or the work product they're developing. Incorporate relevant facts, procedural posture, court, judge, parties and other context available from the conversation and any documents provided.

   Where relevant, identify what makes other proceedings comparable to the attorney's situation. When researching the attorney's judge, ask Bench IQ to uncover patterns and exceptions in the arguments and evidence the judge found persuasive, the concerns they raised, the reasoning they expressed and the decisions they ultimately made.

   Adapt the research objective to the subject of the inquiry. For example, when evaluating an expert witness, investigate how they defended their methodologies, what they conceded under cross-examination, and how courts evaluated their testimony across comparable proceedings.

   Seek to understand what accounts for differences in outcomes and how the findings apply to the attorney's matter.

   Preserve any source type or scope the attorney expressly requests. Let Bench IQ determine how to investigate the research objective.
3. Follow the [research workflow](references/research-workflow.md). Branch on tool errors before reading run lifecycle fields; a result that holds only an `error` is a failed tool call. For a run snapshot, treat `next_action` as authoritative and follow every returned continuation run. A failed run also carries an `error`, with `next_action` `none`; if it is retryable and the user wants to try again, ask again in the same conversation with a new idempotency key and no `document_ids`.

   Bench IQ may automatically retrieve court records as part of its research. These retrievals count toward the user’s monthly court-record limit.

   If Bench IQ indicates that additional approval is required, preserve its message and link, and direct the attorney to Bench IQ to approve the retrieval.

   If court records are unavailable for other reasons, explain the limitation and its implications for the research.

   Never approve additional usage, increase usage limits or offer to do so on the attorney’s behalf.
4. Consult the [tool interface](references/tool-interface.md) for exact fields, uploads, retries, prior conversations, and artifacts.
5. Use the [example questions](references/example-questions.md) only as patterns for realistic requests, never as a fixed menu or as the limit of what Bench IQ covers.

## Customer response

When the attorney seeks strategic guidance, lead with a recommendation informed by Bench IQ's findings. Explain how the findings apply to the attorney's circumstances, accounting for material similarities and differences, recurring patterns and exceptions.

When drafting or revising a document, incorporate the findings directly into the work product. Adapt successful arguments, language and approaches to the attorney's facts, evidence and objectives. Anticipate and address concerns their judge has raised in comparable proceedings.

Distinguish conclusions supported by the underlying court record from your own strategic recommendations. Preserve supporting citations and relevant limitations.

Present useful progress naturally without narrating each poll. At completion, preserve Bench IQ's completed Markdown, citation destinations, protected downloads, limitations, and exact conversation link. Label that link **View in Bench IQ**.

Do not tell the customer about MCP, tool names, run IDs, input identifiers, polling mechanics, internal agents, provider mechanics, or other implementation details. When presenting Bench IQ's answer, put any case-law research or general legal explanation after Bench IQ's cited findings and label it. In a draft or other work product, combine them as the document needs, but keep Bench IQ's citations and stated limitations with the statements they support, and don't attribute case-law points to Bench IQ.
