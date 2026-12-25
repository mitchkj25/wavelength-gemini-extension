---
name: wavelength-import-diagram
description: Turn an existing diagram, automation, or data lineage into an editable Wavelength flow. Use when the user has a Mermaid, draw.io, or SVG diagram, an n8n workflow, a Zapier export, a dbt project, a Snowflake database, or a Google Drive file to map.
---

# Import a diagram, an automation, or data lineage

## From a file or from text

1. Read the file that the user names.
2. Check the file for secrets. An automation export can hold keys. Remove them before you send the file.
3. Call import_diagram with the content. It accepts Mermaid, draw.io XML, SVG, n8n workflow JSON, a Zapier export, and a dbt manifest.json. It uses no AI call.

## From a connected app

Call the list tool first. Then call the import tool.

- n8n: list_n8n_workflows, then import_from_n8n.
- dbt: list_dbt_jobs, then import_dbt_lineage. To map one model and its sources, pass the model name in select.
- Snowflake: list_snowflake_databases, then import_snowflake_lineage. To keep the flow small, pass a schema.
- Google Drive: import_from_google_drive with the file link.

If the app is not connected, tell the user to open Wavelength, then Settings, then Connected apps.

## After the import

1. Tell the user the node and edge counts, and give the link that the tool returns.
2. Tell the user that Wavelength makes a new layout. The positions and colors of the source do not stay the same.
3. Offer a gap check with review_flow.
