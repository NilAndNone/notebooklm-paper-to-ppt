# Sources and Notes

These notes record the public surfaces used when this workflow was assembled and then repackaged as a Codex plugin.

## Codex plugin shape

- The plugin root contains `.codex-plugin/plugin.json`.
- Skills live under the plugin `skills/` directory.
- Plugin-local MCP servers are declared through `.mcp.json`.
- Repo-local plugin discovery is declared through `.agents/plugins/marketplace.json`.

## NotebookLM behavior

- NotebookLM can generate slide decks in the web product and download them as `.pptx`.
- Public NotebookLM Enterprise docs do not describe a public slide-deck generation API.
- This plugin therefore uses the community `notebooklm-mcp-cli` bridge instead of claiming official Google slide API support.

## Community bridge

The workflow depends on `notebooklm-mcp-cli`, which provides:

- `nlm`
- `notebooklm-mcp`
- slide-deck download support through `nlm download slide-deck ... --format pptx`
- MCP integration for NotebookLM automation

The scripts keep a minimum `nlm` version gate because slide-deck download behavior is version-sensitive.
