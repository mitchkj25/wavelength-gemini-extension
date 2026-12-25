---
name: wavelength-call-to-flow
description: Turn call notes, a meeting transcript, or workshop sticky notes into a Wavelength process flow, then list follow-up questions. Use when the user pastes notes or a transcript and wants a process map, or has notes from a new call to add to a saved flow.
---

# Turn a call into a process flow

## Steps

1. Read the notes or the transcript that the user gives.
2. Select the tool:
   - Call notes or a transcript in one text: call create_flow_from_text with the full text and a clear title. For a short overview, set detail to `high`. For every exception path, set detail to `detailed`.
   - A list of short notes, such as sticky notes: call notes_to_flow with a title and one note in each item. Each note has a limit of 300 characters.
   - Notes from a new call about a saved flow: find the flow with search_flows, then call add_to_flow.
3. Give the link that the tool returns.
4. Call suggest_followups and list the questions for the next call.
5. When the user wants recaps, call write_recaps. It writes a customer email, handoff notes, and a short note for a manager.

## Rules

- Keep the speaker's own terms for steps and systems.
- Do not invent steps, owners, or systems that are not in the notes.
- If a tool reports a plan limit, tell the user what the tool said.
