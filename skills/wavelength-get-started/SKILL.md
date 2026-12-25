---
name: wavelength-get-started
description: Introduce Wavelength, help the user sign in, and make a first process flow. Use when the user first connects Wavelength, asks what Wavelength can do, or has no saved flows.
---

# Get started with Wavelength

## Sign in

The plugin adds the hosted Wavelength MCP server (`https://wavelengthflow.com/api/mcp`). The first Wavelength tool call opens a sign-in page in the browser. A free account works and needs no card.

If the Wavelength tools are not available, tell the user where to sign in:

- Antigravity app: open Plugins, then Installed, then Wavelength.
- Antigravity CLI: type `/plugin`, open wavelength in the Installed tab, then select Sign in.
- Gemini CLI: type `/mcp auth wavelength`.

## Make the first flow

1. Tell the user in one or two sentences that Wavelength turns calls, notes, and code into editable process flow diagrams.
2. Ask the user for one process to map. Offer an example, such as "Map our invoice approval process."
3. Call create_flow_from_text with the user's words.
4. Give the link that the tool returns.
5. Offer one next step: change a step, find the gaps, share the flow, or export it as Mermaid.

## Plan questions

Call get_account for the user's plan and usage. Do not state plan limits from memory. The current plans are at https://wavelengthflow.com/pricing.html.
