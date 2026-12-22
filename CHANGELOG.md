# Changelog

## 1.3.0 - 2026-12-22

- Claude now also uses Bench IQ when its research would clearly improve an answer, strategy or draft, even if you didn't ask for research. It still skips questions that only need conventional legal research.
- New example questions show how attorneys use Bench IQ: jury instructions, opposing experts, financing terms, choosing an expert and preparing for argument.
- When Bench IQ isn't available, Claude explains why: the connection has expired, your firm hasn't enabled Claude, or your workspace restricts Bench IQ. It then tells you how to restore access.
- Before research starts, Claude checks that every document it needs has been added, and tells you if one couldn't be.

## 1.2.0 - 2026-11-27

- Bench IQ now checks in each time a conversation's research passes a set amount, $5,000 by default. Claude tells you how much the conversation has used and asks whether to continue; it never continues without your answer.
- When your firm is close to or has reached its research budget, Claude passes on what Bench IQ says about where the firm stands, with a link to the usage page in Bench IQ, where you can request more budget.
- When your firm has reached a budget that still allows urgent work, Claude asks whether your research is urgent and continues only if you say it is.
- For new research, Claude uses the client matter number already applied to the chat and asks you for one only when there is none. Follow-ups stay on the conversation's matter.

## 1.1.0 - 2026-11-02

- Uses the wording of Bench IQ's live connector: Bench IQ covers all U.S. federal district and bankruptcy courts and helps with litigation strategy, briefs, hearings, venues, expert witnesses, agreements, and negotiations, alongside case-law research. Claude asks for a client matter number only when Bench IQ requires one for a new conversation.
- Follows Bench IQ's current handling of failed research, late clarification answers, document upload deadlines, court records it couldn't retrieve, and reasons research can't start. Puts case-law research after Bench IQ's cited findings when presenting an answer; in drafts, combines them while keeping Bench IQ's citations with the statements they support. Research started in Bench IQ or another app can be followed here; to answer or stop it, Claude sends the user to where it was started.

## 1.0.3 - 2026-10-20

- Bench IQ no longer asks connected apps to approve court-filing retrievals: it retrieves filings within the user's court-record limit and, for any filing it can't retrieve automatically, links to Bench IQ, where the user can approve it.

## 1.0.2 - 2026-08-09

- Clarifies Bench IQ's research sources, matter-code requirement, run controls, document uploads, and protected-result handling.

## 1.0.1 - 2026-08-09

- Directs disconnected customers to Claude's Bench IQ connector without exposing implementation details or substituting web research.

## 1.0.0 - 2026-08-09

- Initial private-pilot release of the Bench IQ bankruptcy-research plugin for Claude Cowork.
