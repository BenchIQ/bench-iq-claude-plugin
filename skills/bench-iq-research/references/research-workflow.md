# Research Workflow

## Authentication

If Bench IQ tools are unavailable, help the attorney restore access. Tailor your instructions to the information available.

- If the connection has expired, ask the attorney to reconnect Bench IQ and complete sign-in.
- If Bench IQ indicates that their firm hasn't authorized the current AI application, explain that their firm's Bench IQ administrator must connect it first.
- If their AI workspace restricts access to Bench IQ, direct them to their workspace administrator.
- If the cause is unclear, guide them through checking whether Bench IQ is installed, enabled and connected in their current workspace.

Once access is restored, resume the original request. Do not repeatedly retry failed authentication, expose technical error details or substitute web research.

For help reconnecting, direct the attorney to [Claude Connectors](https://claude.ai/customize/connectors). Ask them to enable Bench IQ for the current chat or task when applicable.

If Bench IQ tools are available but Bench IQ says research can't start, for example because the user's monthly usage limit has been reached, research is turned off for the account, or the user needs to accept updated terms, do not treat that as a disconnected account. Tell the customer the reason and the next step Bench IQ gives, such as contacting their firm's Bench IQ admin. At the monthly limit, existing research can still be followed, answered, or stopped when the customer asks. Otherwise, explain that new research cannot currently start and stop.

When the user's firm has reached its research budget, Bench IQ's message says where the firm stands, such as when the budget resets and, under a hard limit, the percentage used, and links to the usage page in Bench IQ. Pass on the message and the link. On that page the user can request more budget. Under a soft limit, urgent work can continue once the user confirms it here, as described under `urgent_confirmation_required` below. Some connected apps instead get a message that research can't start, with a link to Bench IQ, where the user confirms the matter is urgent; if you get that message, pass it on with its link. Never add or estimate amounts: Bench IQ does not give firm dollar amounts.

## Start or continue one coherent objective

Use `ask_bench_iq` for a new research request or, when no run is active, a follow-up. Include the complete objective and any relevant `document_ids`. Preserve any source type or scope the user expressly requests. Otherwise, state the complete objective without inventing a source plan.

Follow the `ask_bench_iq` description on client matter numbers. When it says a new conversation requires the user's client matter number:

- If a client matter number is already applied to the chat, use it. Otherwise, ask for it before starting the research rather than guessing. Never invent a client matter number.
- If Bench IQ says the number isn't valid, pass on its guidance, which can give the firm's required format, and ask the user for a corrected number.
- A follow-up stays on the conversation's matter, so don't ask again: omit `client_matter_code` or repeat the conversation's existing locked value. Research under a different matter, or continuing a conversation that has no matter number, needs a new conversation.

When it says the account doesn't use client matter numbers, leave `client_matter_code` out and don't ask for one.

Omit `conversation_id` for new work. For a follow-up, continue the relevant conversation rather than fragmenting one issue into several conversations. Reuse the same `idempotency_key` for an identical retry.

When Bench IQ requests confirmation because a conversation has reached a research usage threshold, communicate the usage amount and associated client matter if provided. Ask the attorney whether to continue and wait for explicit confirmation.

If Bench IQ requires confirmation that the matter is urgent because the firm has reached its research budget, obtain that confirmation separately.

Never authorize additional usage or declare a matter urgent on the attorney’s behalf. Only communicate usage figures provided by Bench IQ.

When `ask_bench_iq` returns `usage_confirmation_required`, research has not started. Wait for the attorney’s response.

- If the user approves, call `ask_bench_iq` again with the same arguments, including the same `idempotency_key`, plus `usage_confirmation` set to the error's `confirmation_token`.
- If the user declines, do not call again.

When the user's firm has reached its research budget under a soft limit and the user hasn't yet confirmed the matter as urgent, `ask_bench_iq` returns the error `urgent_confirmation_required` and the research has not started. Explain it to the user in plain words, with the details the error's message gives and without tool or argument names, and ask whether this is urgent work that should continue:

- If the user says it is, call `ask_bench_iq` again with the same arguments, including the same `idempotency_key`, plus `urgent_confirmation` set to the error's `confirmation_token`.
- If the user declines, do not call again.

One request can need both confirmations, one after the other: the call repeated with `urgent_confirmation` can return `usage_confirmation_required`. Ask the user that question too, then repeat the call with both `urgent_confirmation` and `usage_confirmation`. Whenever you repeat a call, keep every argument already sent, including an earlier confirmation, and add the new one.

Never confirm or approve on the user's behalf, and never set `usage_confirmation` or `urgent_confirmation` without the user's explicit answer.

When the user asks to revisit older work in a new conversation, use `list_conversations` and read the correct durable conversation with `get_conversation`. After `get_conversation`, inspect `active_run` before deciding what to do next. If `active_run` is present, call `get_run` with `active_run.run_id` and `after_sequence: 0`, follow the returned `next_action`, and do not call `ask_bench_iq`. If `active_run` is `null` and the user wants a follow-up, call `ask_bench_iq` with the conversation's `conversation_id`. If `active_run` is `null` and the user only wants to review, use the durable messages without starting a run. Research started in the Bench IQ web app or another connected app can be followed here, but only research started through this connection can be answered or stopped here. `get_conversation` can show Bench IQ's clarification questions from any research; answer a question only when `get_run` returns it with `next_action` `answer`. If `get_run` returns `status` `waiting_for_input` without an `input_request`, research started elsewhere has a question that can only be answered where the research was started: unless the user has already answered it there, tell them they can, and keep following `next_action`, because the research continues once it's answered or on its own. If answering or stopping such research returns `resource_not_found`, tell the user they can answer or stop it where the research was started.

## Upload documents

When the attorney provides documents relevant to the research, use the most appropriate upload method available in the current AI workspace.


Confirm that all documents necessary to fulfil the research objective have been successfully uploaded before initiating research. If a necessary document cannot be uploaded, explain the issue to the attorney before proceeding.

Include the relevant documents in a single research request. Subsequent questions in the same Bench IQ conversation retain access to those documents.

In Claude, use the inline or staged workflow below, depending on which transfer the current chat or Cowork task supports. If neither works, explain which document is missing and pause before research.

Document tools require `documents:write`. If it is missing, explain why Bench IQ needs document access and let Claude request expanded consent where supported. Resume the same upload only once authorized.

Supported uploads are PDF (`.pdf`, `application/pdf`), RTF (`.rtf`, `application/rtf`), DOCX (`.docx`, `application/vnd.openxmlformats-officedocument.wordprocessingml.document`), Markdown (`.md` or `.markdown`, `text/markdown`), and plain text (`.txt`, `text/plain`), up to 10 MiB. Send a basename whose extension matches the declared MIME type. `sha256_base64` is standard padded Base64 of the raw 32-byte SHA-256 digest.

Before uploading, get the client matter number when one is required, and anything else the question needs, so the document can be attached within 15 minutes of starting the upload. After those 15 minutes, `ask_bench_iq` refuses the document with `invalid_document`: upload it again with a new `idempotency_key` and ask again, rather than telling the user the file is unsupported.

- Use `upload_document_inline` when Claude can send the supported document bytes directly.
- Use `create_document_upload` when inline transfer is unsuitable. Branch on the returned `status` and `next_action` before transferring or completing anything:

| Upload state | Action |
| --- | --- |
| `awaiting_upload` + `upload_then_complete` | Use the returned method, URL, and headers unchanged, send the exact bytes once (if sending fails, send them again with the same headers before `expires_at`; if the response says `retryable: false`, instead call `create_document_upload` again with the same arguments and `idempotency_key` and follow what it returns), then pass the upload response's `receipt` to `complete_document_upload`. |
| `uploaded` + `complete` | Skip the byte transfer and call `complete_document_upload` with the returned `receipt`. |
| `ready` + `none` | Use the returned `document_id` directly in the research request. |
| `consumed` + `none` | Continue only if the related run or conversation is already known; otherwise stop and do not reuse the document or create a duplicate upload. |

- Pass the ready `document_id` to `ask_bench_iq` within 15 minutes of starting the upload. Each document can be attached once; later questions in that conversation keep it, so don't pass it again on a follow-up.

Use the staged path only if the current Claude surface can send the returned HTTP request. If the workspace cannot send it, stop and explain that this surface cannot upload the document; do not create another upload. Do not describe a missing scope as an unsupported file, and do not create duplicate staged uploads while waiting for authorization or retrying. Otherwise, start a new upload, with a new `idempotency_key`, only when the upload expired (`upload_expired`, or `invalid_document` from `ask_bench_iq` after the 15 minutes) or Bench IQ says to, such as when it couldn't check the file for malware; repeating that call with the same key returns the same error. While Bench IQ is still checking a file, wait `retry_after_seconds` and repeat the same call with the same arguments. If uploads are turned off for the account, tell the customer; that is not a missing permission.

## Handle each response safely

First branch on the response. If `error` is present without a run `status`, the tool call itself failed: do not read run lifecycle fields. Follow `retryable` and `retry_after_seconds` when provided, and do what the error's `message` says. A run whose `status` is `failed` also carries `error`; handle it as a finished run (see Retry, cancel, and fail safely). Otherwise inspect `run_id`, `next_action`, `next_sequence`, and `poll_after_seconds`.

## Follow the durable run

For run snapshots, inspect `next_action` immediately after `ask_bench_iq`, `get_run`, or `answer_run`:

| `next_action` | Action |
| --- | --- |
| `poll` | Wait at least `poll_after_seconds`, then call `get_run` with the latest returned `run_id` and `after_sequence` equal to `next_sequence`. Do not poll sooner and do not add an arbitrary delay. |
| `answer` | Present the clarification to the user promptly and wait for the user's reply; Bench IQ waits only about two minutes before continuing without it. Send exactly one advertised `choice_id`, or send free-text `answer` only when `allow_free_text` is true. Use the supplied `run_id`, `input_request_id`, and a stable `idempotency_key`. If the reply comes back `already_answered` because Bench IQ stopped waiting, keep following the run until `next_action` is `complete` or `none`, then send the reply as a follow-up in the same conversation. |
| `complete` | Stop polling and present the authoritative completed result. |
| `none` | Stop polling and report the cancellation or safe terminal failure concisely. |

Use `next_action`, not `status`, to choose the next step. After `answer_run`, continue with the `run_id` it returns even if it differs from the earlier run.

Bench IQ may automatically retrieve court records as part of its research. These retrievals count toward the user’s monthly court-record limit.

If Bench IQ indicates that additional approval is required, preserve its message and link, and direct the attorney to Bench IQ to approve the retrieval.

If court records are unavailable for other reasons, explain the limitation and its implications for the research.

Never approve additional usage, increase usage limits or offer to do so on the attorney’s behalf.

Only a `court_records_need_approval` notice confirms that a retrieval is awaiting approval. Use its `message` and `url`.

## Retry, cancel, and fail safely

- Follow `retry_after_seconds` when a retryable response supplies it.
- Reuse the same idempotency key for an identical retry; do not start an unannounced replacement conversation or run.
- Use `cancel_run` only when the user explicitly asks to stop that run. Otherwise, stop polling or ask the user.
- When a run fails (`status` `failed`), stop and present the safe next step from its `error`. If `retryable` is true and the user wants to try again, ask again in the same `conversation_id` with a new `idempotency_key` and without `document_ids`; the conversation keeps its documents. Do not manufacture a partial answer from progress text.

## Present the completed result

When presenting Bench IQ's answer, preserve the completed Markdown without editing its substantive text. Preserve citation destinations, protected downloads, generated artifacts, and limitations. Use the exact completed `web_url` for a **View in Bench IQ** link. Use supplied protected links directly. Use `get_artifact` only when an artifact identifier is present without a usable protected link. Court-record downloads are direct protected links without an artifact identifier. Do not claim that a file was read merely because a download link exists. Court-record PDFs the research retrieved may also be attached as readable resources; read one when its contents are needed, and say a file was read only after reading it.

A completed result can also carry a notice about the firm's research budget: that the firm is close to its budget, or that the budget has been reached and this research continued as urgent work. Pass on the notice's message and its link to the usage page in Bench IQ. Never add or estimate amounts: Bench IQ does not give firm dollar amounts.

In that answer, do not reconstruct, renumber, rewrite, or classify citations. Never replace protected links with provider or storage URLs.

Do not tell the customer about tool names, run IDs, input-request IDs, polling, internal agents, provider mechanics, or other implementation details. Progress should describe the research naturally rather than narrating calls. When presenting Bench IQ's answer, put any case-law research or general legal context after Bench IQ's cited findings and label the distinction plainly. In a draft or other work product, combine them as the document needs, but keep Bench IQ's citations and stated limitations with the statements they support, and don't attribute case-law points to Bench IQ. Don't present case citations from memory as verified research.
