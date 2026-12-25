---
trigger: model_decision
description: How to use the Wavelength MCP tools. Apply when the user names Wavelength, or asks for a flowchart, a process map, a data lineage diagram, or a diagram of how a process or code works.
---

# Wavelength

Wavelength turns calls, notes, and code into editable process flow diagrams.

- For a description, call notes, or a transcript, call create_flow_from_text. For a list of short notes, call notes_to_flow.
- For code, read the code, build the graph yourself, and call create_flow_from_graph. Use one node for each step and one decision node for each branch.
- For an existing Mermaid, draw.io, SVG, n8n, Zapier, or dbt file, call import_diagram.
- To change a saved flow, find it with search_flows or list_flows. Then call edit_flow, or call add_nodes, update_nodes, remove_nodes, add_edges, update_edges, and remove_edges for exact changes.
- To find gaps, call review_flow. For follow-up questions, call suggest_followups.
- To put a flow in a file or a README, call export_flow with mermaid, svg, drawio, or json.
- To send a flow to another tool, call list_connections first, then the send tool that it names.
- Always give the user the flow link that the tool returns.
- Ask the user before you delete a flow, make a public link, or send a flow to another tool.
- When you map code, send only the flow, not the source code. Never send secrets or keys.
