---
name: wavelength-update-flow-from-code
description: Update a saved Wavelength flow after the code changes. Use when the user asks to sync, refresh, or update a diagram so that it matches the current code.
---

# Update a Wavelength flow from code

## When to use

- The code changed and the user wants the saved flow to match it.
- A README has a Mermaid diagram from Wavelength that is out of date.

## Steps

1. Find the flow with search_flows or list_flows. Read it with get_flow.
2. Read the current code and compare it with the flow.
3. Make exact changes with add_nodes, update_nodes, remove_nodes, add_edges, update_edges, and remove_edges. Do not rebuild the full flow.
4. Tell the user what changed: nodes added, nodes removed, and nodes renamed.
5. If the repo has a Mermaid copy of the flow, export the flow again with export_flow and replace the old block. Do not commit unless the user asks.

## Rules

- Send only the flow to Wavelength. Do not send source code, secrets, keys, or customer data.
