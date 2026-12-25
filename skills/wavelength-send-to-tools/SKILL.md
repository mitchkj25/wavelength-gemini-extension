---
name: wavelength-send-to-tools
description: Send a Wavelength flow to Jira, Confluence, Notion, Salesforce, ServiceNow, a HubSpot deal, Google Drive, Slack, Microsoft Teams, Google Chat, Discord, or a webhook, or share it by link. Use when the user wants a flow in another tool, a share link, or an approval.
---

# Send or share a Wavelength flow

## Send a flow to another tool

1. Find the flow with search_flows or list_flows.
2. Call list_connections to see the apps that the user connected. If the app is not connected, tell the user to open Wavelength, then Settings, then Connected apps. For a chat channel or a webhook, the place is Settings, then Channels and webhooks.
3. Find the target, then send:
   - Jira: find_jira_targets, then send_flow_to_jira.
   - Confluence: find_confluence_targets, then send_flow_to_confluence.
   - Notion: find_notion_pages, then send_flow_to_notion.
   - Salesforce: find_salesforce_records, then send_flow_to_salesforce.
   - ServiceNow: find_servicenow_records, then send_flow_to_servicenow.
   - HubSpot deal: search_crm_deals, then attach_flow_to_crm.
   - Google Drive: save_flow_to_drive.
   - Slack, Microsoft Teams, Google Chat, Discord, or a webhook: list_channels, then send_flow_to_channel.
4. If more than one target matches, show the options and let the user choose. Do not guess.
5. Tell the user where the flow went, and give the link that the tool returns.

## Share by link

1. Tell the user that anyone with the link can read the flow. Call share_flow only when the user agrees.
2. To protect the link, pass a password of 6 to 128 characters.
3. The tool also returns Markdown for a live image of the flow. A link with a password has no live image.
4. To stop the link, call unshare_flow.

## Ask for approval

Call request_approval with 1 to 5 approver emails, in order. Each approver must already have access to the flow.
