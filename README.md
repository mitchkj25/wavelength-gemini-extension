# Wavelength

Turn calls, notes, and code into editable process flow diagrams with [Wavelength](https://wavelengthflow.com). This plugin works in Antigravity (app and CLI) and in the Gemini CLI.

## What you can do

- Paste call notes or a transcript. Get an editable process flow and the questions to ask on the next call.
- Map a file, a request flow, or a pipeline in your repo. Export it as Mermaid for your README.
- Import a Mermaid, draw.io, or SVG diagram, an n8n workflow, a Zapier export, dbt or Snowflake lineage, or a Google Drive file.
- Find the gaps in a flow: steps with no owner, dead ends, and links that AI guessed.
- Send a flow to Jira, Confluence, Notion, Salesforce, ServiceNow, HubSpot, Google Drive, Slack, Microsoft Teams, Google Chat, Discord, or a webhook.

Apps that support MCP Apps show the flow as an interactive diagram in the chat.

## Install

### Antigravity

```bash
agy plugin install https://github.com/mitchkj25/wavelength-gemini-extension
```

### Gemini CLI

```bash
gemini extensions install https://github.com/mitchkj25/wavelength-gemini-extension
```

## Sign in

The first Wavelength tool call opens a sign-in page in your browser. Sign in with your Wavelength account and approve the access. A free account works and needs no card. You do not need an API key.

To sign in before the first call:

- Antigravity app: open **Plugins**, then **Installed**, then **Wavelength**.
- Antigravity CLI: type `/plugin`, open **wavelength** in the **Installed** tab, then select **Sign in**.
- Gemini CLI: type `/mcp auth wavelength`.

## Try it

- "Turn these call notes into a process flow and list the questions to ask next: ..."
- "Map src/checkout.js as a Wavelength flow."
- "Find the gaps in my newest Wavelength flow."
- "Import this n8n workflow file as a Wavelength flow."
- "Export my Order checkout flow as Mermaid and add it to README.md."

## Skills

| Skill | What it does |
| --- | --- |
| `wavelength-get-started` | Helps you sign in and make a first flow. |
| `wavelength-call-to-flow` | Turns call notes, a transcript, or sticky notes into a flow. Lists follow-up questions. |
| `wavelength-map-a-process` | Maps, changes, shows, or exports a business process. |
| `wavelength-map-code-to-flow` | Maps a function, a service, or a pipeline in your repo. |
| `wavelength-update-flow-from-code` | Updates a saved flow after the code changes. |
| `wavelength-import-diagram` | Turns a diagram, an automation, or data lineage into an editable flow. |
| `wavelength-review-a-flow` | Finds the gaps in a flow, answers questions, and writes recaps. |
| `wavelength-send-to-tools` | Sends a flow to another tool, shares it by link, or asks for approval. |

In Antigravity, type `/` and the skill name to run a skill. The Gemini CLI also has two commands: `/wavelength:map <file or process>` and `/wavelength:export <flow name>`.

## Tools

The plugin connects to the hosted Wavelength MCP server at `https://wavelengthflow.com/api/mcp`. The server has more than 100 tools. These are the main ones:

| Area | Tools |
| --- | --- |
| Create | `create_flow_from_text`, `create_flow_from_graph`, `notes_to_flow`, `add_to_flow` |
| Import | `import_diagram`, `import_from_n8n`, `import_dbt_lineage`, `import_snowflake_lineage`, `import_from_google_drive` |
| Find and read | `list_flows`, `search_flows`, `query_flows`, `get_flow`, `show_flow` |
| Change | `edit_flow`, `add_nodes`, `update_nodes`, `remove_nodes`, `add_edges`, `update_edges`, `remove_edges`, `format_flow` |
| Review | `review_flow`, `suggest_followups`, `ask_flow`, `summarize_flow`, `write_recaps`, `compare_versions`, `get_insights` |
| Export and share | `export_flow`, `share_flow`, `request_approval`, `save_portal` |
| Send | `list_connections`, `send_flow_to_jira`, `send_flow_to_confluence`, `send_flow_to_notion`, `send_flow_to_salesforce`, `send_flow_to_servicenow`, `attach_flow_to_crm`, `save_flow_to_drive`, `send_flow_to_channel` |

The full tool list is at https://wavelengthflow.com/mcp.html. Your Wavelength plan limits apply. See https://wavelengthflow.com/pricing.html.

## Privacy and control

- When you map code, your AI tool reads the code. The skills tell it to send only the flow to Wavelength: the steps, the links, and the notes.
- Each tool acts only as the signed-in user.
- To stop all writes from AI tools, open Wavelength, then **Settings**, then **AI connector**, and turn on **Read-only mode**.
- Wavelength does not train AI models on your audio, transcripts, or diagrams.
- Privacy policy: https://wavelengthflow.com/privacy.html
- Security: https://wavelengthflow.com/security.html
- Support: support@wavelengthflow.com

## License

The files in this repository have the MIT license. The [Wavelength terms](https://wavelengthflow.com/terms.html) apply to the Wavelength service.
