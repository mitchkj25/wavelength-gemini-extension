---
name: wavelength-review-a-flow
description: Find the gaps in a saved Wavelength flow, answer questions about it, and write recaps. Use when the user asks what is missing from a process map, or wants follow-up questions, a recap email, a statement of work outline, or a list of systems in scope.
---

# Review a Wavelength flow

## Find the gaps

1. Find the flow with search_flows or list_flows.
2. Call review_flow. It finds steps with no owner, dead ends, decisions with one branch, and links that AI guessed. It uses no AI call.
3. Show the findings as a short list. Give the step name and the question to ask for each one.
4. When the flow has a call transcript, call suggest_followups for more questions.
5. Fix a gap only when the user gives the missing fact. Use update_nodes for an owner or a label. Use edit_flow for a larger change.

## Answer and summarize

- A question about one flow: call ask_flow. It answers only from the facts in the flow.
- A recap email, a statement of work outline, or the systems in scope: call summarize_flow with `recap_email`, `sow_outline`, or `systems_in_scope`.
- A customer email, handoff notes, and a manager note together: call write_recaps.
- The changes between two versions: call list_versions, then compare_versions.
- Patterns across all the user's flows: call get_insights.

## Rules

- Do not invent owners, systems, or steps. If the flow does not say, tell the user what is missing.
