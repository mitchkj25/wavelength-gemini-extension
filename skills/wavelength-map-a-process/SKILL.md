---
name: wavelength-map-a-process
description: Map, change, show, or export a business process as a Wavelength flow. Use when the user asks for a flowchart, a process map, or a change to a saved Wavelength flow.
---

# Map a process in Wavelength

## Make a new flow

1. Call create_flow_from_text with the user's description.
2. If you already have the exact steps and links, call create_flow_from_graph. It saves that graph with no AI rewrite.

## Change a saved flow

1. Find the flow with search_flows or list_flows. To find flows by system, data store, or owner, call query_flows.
2. For a change in plain words, call edit_flow.
3. For an exact change, read the flow with get_flow. Then call add_nodes, update_nodes, remove_nodes, add_edges, update_edges, or remove_edges.
4. To mark steps yellow or red from a rule, call format_flow. Example rule: "mark steps with no owner red".
5. To undo a change, call list_versions, then restore_version. Version history needs the Pro plan.

## Show and export

1. Call show_flow to show the diagram in the chat. Apps that support MCP Apps show it as an interactive diagram.
2. When the user wants a file or a docs block, call export_flow with `mermaid`, `svg`, `drawio`, or `json`.
3. Give the flow link.

## Rules

- Change only what the user asks.
- Use one decision for each branch. Label each branch, for example Yes and No.
- Ask the user before you call delete_flow. Wavelength cannot restore a deleted flow.
