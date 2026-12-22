# Tool Interface

This reference is operational guidance for Claude. Do not repeat its tool names, identifiers, state fields, or transport details to the customer.

## Start and continue research

### `ask_bench_iq`

Send:

- `question`: one complete research objective, with the relevant facts and the decision or work product the user needs, and the court, judge, case, parties, and dates when relevant. Bench IQ plans the research. Up to 20,000 characters;
- `idempotency_key`: a stable key for this logical request;
- `conversation_id`: omit for new work; include for a follow-up in the selected conversation only after confirming it has no active run;
- `document_ids`: up to five ready uploaded documents when relevant, each attached within 15 minutes of starting its upload. Each document can be attached once; later questions in that conversation keep it, so don't attach it again. A document attached again, or after its 15 minutes, returns `invalid_document`. Attaching documents also requires `documents:write`;
- `client_matter_code`: the user's client matter number. The tool's description says whether this account uses client matter numbers. When it does, a new conversation requires the user's client matter number: if one is already applied to the chat, use it; otherwise ask for it before starting the research rather than guessing, and never invent one. If `invalid_client_matter_code` comes back, pass on its message, which can give the firm's required format, and ask the user to check the number. For those accounts, on a follow-up, don't ask again: omit it or repeat the conversation's existing locked value; a different number is refused, so research under another matter needs a new conversation, and a conversation without a matter number can't be continued here. When the description says the account doesn't use client matter numbers, leave `client_matter_code` out;
- `reasoning_effort`: optional, and limited to the levels the tool lists for this connection. Choose one by how hard the question looks: lower for a quick lookup, such as one ruling or docket entry; higher for analysis across many hearings, filings, or judges. Higher levels take longer. If omitted, Bench IQ retains the conversation's prior setting or uses the exposed default for new work;
- `usage_confirmation`: optional. Send it only after `usage_confirmation_required` and only once the user has approved continuing, set to that error's `confirmation_token`. Never set it without asking the user; and
- `urgent_confirmation`: optional. Send it only after `urgent_confirmation_required` and only once the user has confirmed this is urgent work that should continue, set to that error's `confirmation_token`. Never set it without asking the user.

First branch on the response. If `error` is present and there is no `run_id` (the result has only `schema_version` and `error`), the tool call itself failed: do not read run lifecycle fields. Do what `error.message` says; when `retryable` is true, wait `retry_after_seconds` when supplied, then repeat the same call with the same `idempotency_key`. If `error` comes with `status: failed` and `next_action: none`, the research itself failed: stop polling and tell the user what went wrong. When `retryable` is true and the user wants to try again, call `ask_bench_iq` with a new `idempotency_key`, in the same `conversation_id` and without `document_ids`, because the conversation keeps them. Otherwise inspect the returned run snapshot's `next_action`, `run_id`, `next_sequence`, and `poll_after_seconds`.

Three tool errors need the user:

- `usage_confirmation_required` means research has not started. Communicate the usage amount and client matter if provided in the message. Ask whether to continue. If the attorney explicitly approves here, repeat the request with the same arguments and `idempotency_key`, adding the returned `confirmation_token` as `usage_confirmation`. If they decline, stop. Obtain any urgency confirmation separately.
- `urgent_confirmation_required`: the firm has reached its research budget under a soft limit, the user hasn't yet confirmed the matter as urgent, and the research has not started. The error carries a `confirmation_token`. Explain it to the user in plain words, with the details the `message` gives and without tool or argument names, and ask whether this is urgent work that should continue. If the user says it is, call `ask_bench_iq` again with the same arguments, including the same `idempotency_key`, plus `urgent_confirmation` set to the `confirmation_token`. If the user declines, do not call again. Never confirm on the user's behalf. That repeated call can return `usage_confirmation_required`: ask the user that question too, then repeat the call with both `urgent_confirmation` and `usage_confirmation`. Whenever you repeat a call, keep every argument already sent, including an earlier confirmation, and add the new one.
- `limit_reached`: research can't start. When the firm has reached its research budget, the `message` says where the firm stands (when the budget resets and, under a hard limit, the percentage used) and includes a link to the usage page in Bench IQ, where the user can request more budget. Some connected apps get this error under a soft limit too, in place of `urgent_confirmation_required`: its `message` then links to Bench IQ, where the user confirms the matter is urgent. Pass on the message and the link. Never add or estimate amounts: Bench IQ does not give firm dollar amounts.

## Read and control durable runs

### `get_run`

Use the latest returned `run_id`. When polling, set `after_sequence` to the last returned `next_sequence`. Wait at least `poll_after_seconds` first. `get_run` can follow research started in Bench IQ or another app, but it returns Bench IQ's clarification questions only for research started through this connection. A result with `status` `waiting_for_input` and no `input_request` means research started elsewhere has a question that can only be answered where the research was started: unless the user has already answered it there, tell them they can, and keep following `next_action`, because the research continues once it's answered or on its own.

### `answer_run`

Send the returned `run_id`, `input_request_id`, and a stable `idempotency_key`. Send exactly one advertised `choice_id`, or send free-text `answer` only when `allow_free_text` is true. Present the question promptly, wait for the user, and send the exact selected choice; never choose an answer on the user's behalf. Follow the response's `run_id`, because a run can continue as a new run. Only research started through this connection can be answered. Bench IQ waits about two minutes for an answer, then continues without it. If a late answer returns `already_answered` because the research stopped waiting, call `get_run` until `next_action` is `complete` or `none`, then send the user's answer as a follow-up with `ask_bench_iq`. For any other `already_answered`, call `get_run` for the latest state.

### `cancel_run`

Send the active `run_id` and a stable `idempotency_key` only when the user explicitly asks to stop that run. Otherwise, stop polling or ask the user. Only research started through this connection can be stopped. For research started elsewhere, answering or stopping returns `resource_not_found`: tell the user they can answer or stop it where the research was started, rather than saying it wasn't found. The conversation and its earlier messages stay, and a stopped run can't be restarted: the user asks again instead. Use the returned `status` and `next_action` to describe the result.

## Find prior research

### `list_conversations`

Use bounded pagination to locate an existing conversation. Do not expose cursors to the customer.

### `get_conversation`

Read the selected conversation as durable whole messages. The first page holds the latest messages, oldest first; pass `next_cursor` as `cursor` for earlier ones, and a null `next_cursor` means there are none. Its messages can include Bench IQ's clarification questions from research started elsewhere; answer a question only when `get_run` returns it with `next_action` `answer`. After `get_conversation`, inspect `active_run` before deciding what to do next. If `active_run` is present, call `get_run` with `active_run.run_id` and `after_sequence: 0`, follow the returned `next_action`, and do not call `ask_bench_iq`. If `active_run` is `null` and the user wants a follow-up, call `ask_bench_iq` with the conversation's `conversation_id`. If `active_run` is `null` and the user only wants to review, use the durable messages without starting a run.

## Upload documents

Confirm all necessary documents are ready before starting research. Attach up to five ready IDs together in one request within 15 minutes of starting each upload. Follow-ups in the same conversation retain them. If a necessary document cannot be uploaded, explain the issue before proceeding.

In Claude, use the inline or staged workflow below, depending on which transfer the current chat or Cowork task supports. If neither works, explain which document is missing and pause before research.

All three document tools require the `documents:write` scope. Supported files are limited to 10 MiB:

- `.pdf`: `application/pdf`
- `.rtf`: `application/rtf`
- `.docx`: `application/vnd.openxmlformats-officedocument.wordprocessingml.document`
- `.md` or `.markdown`: `text/markdown`
- `.txt`: `text/plain`

Send a basename with a matching extension and MIME type. `sha256_base64` is standard padded Base64 of the raw 32-byte SHA-256 digest.

### `upload_document_inline`

Send `filename`, `media_type`, `content_base64`, `sha256_base64`, and `idempotency_key`. Use the returned ready `document_id` in `ask_bench_iq`. If the response is `temporarily_unavailable`, wait `retry_after_seconds` and do what its message says.

### `create_document_upload`

Send `filename`, `media_type`, `byte_size`, `sha256_base64`, and `idempotency_key`. The response always has `upload_id`, `status`, and `next_action`. While the file is awaited it also has `upload`: the `method`, `url`, and `headers` to send it with, and `expires_at`. Once the file has arrived it has a `receipt`, and once the document is ready or consumed it has a `document_id`. Sending, validation, and attaching the document to a question must all finish before `expires_at`, 15 minutes after the upload started. If sending fails, send it again with the same headers before `expires_at` (each upload link allows a limited number of attempts) rather than creating another upload. If sending the file returns `retryable: false`, call `create_document_upload` again with the same arguments and `idempotency_key` instead, and follow what it returns. Follow the complete staged-upload transition table in [the research workflow](research-workflow.md); do not infer or replace missing transfer fields.

### `complete_document_upload`

After transfer, send the returned `upload_id`, `receipt`, and a stable `idempotency_key`. Use the ready `document_id` in `ask_bench_iq` before the upload expires, 15 minutes after it started. If the response is `temporarily_unavailable`, wait `retry_after_seconds` and do what its message says. If it returns `upload_expired`, start a new upload.

## Resolve a generated file

### `get_artifact`

Use supplied protected links directly. Send `artifact_id` only when an artifact identifier is present without a usable protected link, then preserve the returned filename and `web_url`. Court-record downloads are direct protected links without an artifact identifier. Do not claim that a file was read merely because a download link exists.

## Completed result details

- `notices`: a `court_records_need_approval` notice gives how many court records weren't retrieved, a `message`, and a `url` where the user can approve them in Bench IQ. Pass on the message and the link. Two notices concern the firm's research budget, each with a `message` and a `url` for the usage page in Bench IQ: `firm_budget_near` means the firm is close to its budget, and `firm_budget_reached` means the budget has been reached and this research continued as urgent work. Pass on the message and the link, and never add or estimate amounts.
- `citation_state`: `partial` means some citations couldn't be checked and were left out, or can't be opened. `none` means `citations` is empty, either because the answer cites nothing or because none of its citations could be checked. A citation with `availability: unavailable` has no `web_url`. Keep any real gap visible, and don't describe an answer that cites nothing as having unchecked citations.
- A completed result can also link court-record PDFs the run retrieved as resources, named like "Court record 01.pdf". Use a PDF's contents only if you actually read it.

## State and retry rules

- For run snapshots, `next_action` is one of `poll`, `answer`, `complete`, or `none` and controls the next step. `create_document_upload` has its own values: `upload_then_complete` (send the file, then complete the upload), `complete` (call `complete_document_upload` with the returned `receipt`), and `none` (the document is `ready` or already `consumed`).
- Always continue with the `run_id` from the latest result, including a `get_run` result: research can continue as a new run, and the result then gives that run's `run_id` and `next_sequence`.
- Follow `retry_after_seconds` when present.
- Reuse an identical operation's `idempotency_key` when retrying it, including after a tool error such as `temporarily_unavailable`, unless the error's message says to upload again with a new key or start a new upload. When Bench IQ couldn't check a file for malware, repeating the call returns the same error, so start a new upload with a new `idempotency_key`. Create a new key only for a new logical operation. Asking again after a failed run is a new operation and needs a new key. `idempotency_conflict` means the key was already used for a different request: use a new key.
- Do not surface opaque identifiers or this interface to the customer. The one exception is an error's `trace_id`: give it when the customer needs to contact Bench IQ support about that error.
