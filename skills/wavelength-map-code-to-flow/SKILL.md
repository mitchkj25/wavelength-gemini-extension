---
name: wavelength-map-code-to-flow
description: Map a file, a function, a service, or a pipeline in this repo as a Wavelength process flow. Use when the user asks to diagram, map, chart, or document how code works.
---

# Map code to a Wavelength flow

## Steps

1. Read the code that the user names. Follow calls into other files only as far as the user asks.
2. Build the graph yourself. Use one node for each step. Use one decision node for each branch, such as an if, a switch, a try/catch, or an early return.
3. Use these node types:
   - `start` for the entry point
   - `step` for an action
   - `decision` for a branch
   - `system` for an external service or API
   - `data` for a database, a queue, or a file
   - `actor` for a person or a team
   - `end` for each distinct return or outcome
4. Give each decision two or more labeled edges, for example Yes and No.
5. Put the function name, or the file and line, in the note of each node. Readers can then find the code.
6. Call create_flow_from_graph with the nodes and edges. It saves that graph with no AI rewrite.
7. Tell the user the node and edge counts, and give the link that the tool returns.
8. If the user wants the diagram in the repo, call export_flow with format `mermaid`. Write the result in a mermaid code block. Do not commit unless the user asks.

## Rules

- Do not invent steps that are not in the code. If a branch is unclear, say so in the note of the node.
- Send only the flow to Wavelength. Do not send source code, secrets, keys, or customer data.
